# Hướng Dẫn Thực Hành: Wazuh - Giám Sát Tính Toàn Vẹn File, Tích Hợp VirusTotal & Phản Ứng Chủ Động

Chào mừng bạn đến với bài lab thú vị về Wazuh! Trong bài này, chúng ta sẽ khám phá cách sử dụng Wazuh để bảo vệ hệ thống như một chuyên gia an ninh mạng thực thụ. Bạn sẽ học cách giám sát file, tích hợp với VirusTotal để phát hiện malware, và thậm chí tự động xóa các mối đe dọa. Hãy bắt đầu nào!

## 🎯 Mục Tiêu Chính
- **Cài đặt và kết nối**: Thiết lập Wazuh Manager và Agent một cách mượt mà.
- **Giám sát file**: Sử dụng File Integrity Monitoring (FIM) để theo dõi mọi thay đổi.
- **Tích hợp VirusTotal**: Kết nối với VirusTotal để phân tích file nghi ngờ.
- **Phản ứng tự động**: Tạo script để xóa file độc hại ngay khi phát hiện.

## 🖥️ Môi Trường Lab
- **Hình ảnh Labtainer**: `nsm-wazuh-vt`
- **Hai máy ảo chính**:
  - `monitor`: Chạy Wazuh Manager và Dashboard (trung tâm điều khiển).
  - `agent`: Máy endpoint nơi cài đặt Agent (đây là "nạn nhân" của chúng ta).

## 🚀 Bước 1: Khởi Động Lab
Mở terminal và gõ lệnh sau để bắt đầu cuộc phiêu lưu:

```bash
labtainer -r nsm-wazuh-vt
```

Khi hệ thống hỏi email, hãy nhập mã sinh viên của bạn (điều này giúp chấm điểm chính xác). Sau khi khởi động, bạn sẽ thấy hai terminal xuất hiện:
- **monitor**: Máy chủ Wazuh của bạn.
- **agent**: Máy endpoint để giám sát.

## 🔧 Bước 2: Cài Đặt Wazuh Manager (Trên Terminal Monitor)
Hãy cài đặt Wazuh Manager với một lệnh đơn giản:

```bash
curl -sO https://packages.wazuh.com/4.13/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -p 8080
```

Script này sẽ tự động cài đặt indexer, server và dashboard. Cuối cùng, bạn sẽ nhận được username và password – hãy ghi nhớ kỹ! Truy cập dashboard tại:
- **URL**: https://localhost:8080
- Đăng nhập và khám phá giao diện đẹp mắt này.

## 📦 Bước 3: Triển Khai Agent (Từ Dashboard và Terminal Agent)
Trên Wazuh Dashboard, vào **Overview** > **Deploy new agent**. Chọn:
- **Package**: DEB amd64
- **Server address**: IP của máy monitor (kiểm tra bằng `ip a` trên terminal monitor, thường là 192.168.x.x)

Sao chép lệnh cài đặt được tạo và dán vào terminal agent. Thực hiện theo hướng dẫn, và voilà – agent sẽ xuất hiện trong danh sách trên dashboard!

## 🛡️ Nhiệm Vụ 1: Cấu Hình File Integrity Monitoring (FIM)
Hãy biến agent thành một "người gác cửa" cho thư mục `/tmp/malware`.

Trên terminal agent:
```bash
sudo su
mkdir /tmp/malware
chmod 777 /tmp/malware
```

Chỉnh sửa file cấu hình:
```bash
sudo nano /var/ossec/etc/shared/agent.conf
```

Thêm đoạn XML sau (thêm vào cuối file):
```xml
<agent_config os="Linux">
  <syscheck>
    <directories check_all="yes" realtime="yes">/tmp/malware</directories>
  </syscheck>
</agent_config>
```

Lưu và khởi động lại agent:
```bash
sudo systemctl restart wazuh-agent
```

**Kiểm tra**: Tạo file thử:
```bash
echo "hello world" >> /tmp/malware/check.txt
```

Vào dashboard > **Modules** > **Integrity Monitoring** hoặc **Security events** để xem alert về thay đổi!

## 🔍 Nhiệm Vụ 2: Tích Hợp VirusTotal
Cần API key từ VirusTotal (đăng ký miễn phí tại [virustotal.com](https://www.virustotal.com/gui/my-apikey)).

Trên terminal monitor, chỉnh sửa:
```bash
sudo nano /var/ossec/etc/ossec.conf
```

Thêm vào phần `<ossec_config>`:
```xml
<integration>
  <name>virustotal</name>
  <api_key>THAY_BANG_API_KEY_CUA_BAN</api_key>
  <group>syscheck</group>
  <alert_format>json</alert_format>
</integration>
```

Khởi động lại manager:
```bash
sudo systemctl restart wazuh-manager
```

**Thử nghiệm**: Tải file test trên agent:
```bash
curl https://secure.eicar.org/eicar.com -o /tmp/malware/eicar
```

Xem alert trên dashboard > **Security events** (tìm rule ID ~871xx).

**Câu hỏi**:
- Hash SHA256 của file là gì?
- VirusTotal báo cáo bao nhiêu vendor phát hiện file độc hại? (detection / tổng số engine)

## ⚡ Nhiệm Vụ 3: Active Response – Tự Động Xóa Mối Đe Dọa
Tạo script phản ứng trên agent:
```bash
cd /var/ossec/active-response/bin/
sudo nano remove-threat.sh
```

Dán script sau:
```bash
#!/bin/bash
LOCAL=`dirname $0`
cd $LOCAL
cd ../
PWD=`pwd`

read INPUT_JSON

FILENAME=$(echo $INPUT_JSON | jq -r .parameters.alert.data.virustotal.source.file)
COMMAND=$(echo $INPUT_JSON | jq -r .command)

LOG_FILE="${PWD}/../logs/active-responses.log"

#------------------------ Analyze command -------------------------#
if [ "${COMMAND}" = "add" ]; then
  # Send control message to execd
  printf '{"version":1,"origin":{"name":"remove-threat","module":"active-response"},"command":"check_keys", "parameters":{"keys":[]}}\n'
  read RESPONSE
  COMMAND2=$(echo $RESPONSE | jq -r .command)
  if [ "${COMMAND2}" != "continue" ]; then
    echo "`date '+%Y/%m/%d %H:%M:%S'` $0: $INPUT_JSON Remove threat active response aborted" >> ${LOG_FILE}
    exit 0;
  fi
fi

# Removing file
rm -f "$FILENAME"

if [ $? -eq 0 ]; then
  echo "`date '+%Y/%m/%d %H:%M:%S'` $0: $INPUT_JSON Successfully removed threat" >> ${LOG_FILE}
else
  echo "`date '+%Y/%m/%d %H:%M:%S'` $0: $INPUT_JSON Error removing threat" >> ${LOG_FILE}
fi

exit 0;
```

Cấp quyền:
```bash
sudo chmod 750 remove-threat.sh
sudo chown root:wazuh remove-threat.sh
```

Cấu hình trên monitor:
```bash
sudo nano /var/ossec/etc/ossec.conf
```

Thêm:
```xml
<command>
  <name>remove-threat</name>
  <executable>remove-threat.sh</executable>
  <timeout_allowed>no</timeout_allowed>
</command>

<active-response>
  <disabled>no</disabled>
  <command>remove-threat</command>
  <location>local</location>
  <rules_id>87105</rules_id>
</active-response>
```

Khởi động lại:
```bash
sudo systemctl restart wazuh-manager
```

**Kiểm tra**: Tải file test:
```bash
curl https://secure.eicar.org/eicar.com -o /tmp/malware/eicar-test
```

Quan sát:
- Alert trên dashboard?
- File còn tồn tại không?
- Kiểm tra log: `sudo cat /var/ossec/logs/active-responses.log`

## 🎉 Kết Thúc Lab
Trên terminal gốc:
```bash
stoplab nsm-wazuh-vt
```

Lab sẽ tạo file zip kết quả – ghi nhớ đường dẫn để nộp bài. Nếu cần làm lại:
```bash
labtainer -r nsm-wazuh-vt
```

Chúc bạn thành công và học hỏi nhiều điều thú vị từ bài lab này! 🚀
