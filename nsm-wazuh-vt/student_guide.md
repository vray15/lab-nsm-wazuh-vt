# NSM Lab – Wazuh & VirusTotal
## Student Lab Guide

---

## 1. Mục tiêu bài lab

Trong bài lab này, sinh viên sẽ thực hành:
- Triển khai hệ thống giám sát an ninh mạng (NSM) sử dụng **Wazuh**
- Cấu hình **File Integrity Monitoring (FIM)**
- Tích hợp **VirusTotal** để phát hiện mã độc
- Xây dựng cơ chế **Active Response** nhằm tự động loại bỏ mã độc khỏi hệ thống

---

## 2. Khởi động bài lab

Mở terminal và khởi động bài lab bằng lệnh: 
```bash
imodule https://github.com/Lab-SOC-Analysis/lab-nsm-wazuh-vt/raw/refs/heads/master/imodule.tar
```
Vào terminal, gõ: 
```bash
labtainer -r nsm-wazuh-vt
```
Lưu ý: Khi được yêu cầu nhập email, sinh viên bắt buộc sử dụng mã sinh viên để phục vụ cho việc chấm điểm.

Sau khi khởi động xong 2 terminal ảo sẽ xuất hiện, một cái là đại diện cho máy chủ wazuh: monitor, một máy đại diện cho máy agent: agent. Đầu tiên ta cần khởi động máy chủ wazuh

```bash
curl -sO https://packages.wazuh.com/4.13/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -p 8080
```
Lấy tài khoản và mật khẩu, sau đó truy cập https://localhost:8080, đăng nhập vào wazuh-dashboard
Tiếp theo thiết lập cấu hình kết nối với agent, tại giao diện Overview chọn Deploy new agent 🡪 tại trường Select the package to download and install on your system: chọn DEB amd64 🡪 tại trường Server address: ghi địa chỉ của máy wazuh manager.
Thực hiện như hướng dẫn tiếp theo của trang web
Hoàn thành setup cài đặt wazuh-manager, wazuh-agent.


#Task 1 – Cấu hình File Integrity Monitoring (FIM)
Đầu tiên sinh viện tạo 1 thư mục để theo dõi bất kỳ thay đổi nào bên trong thư mục này sẽ được đẩy trở lại wazuh manager của chúng tôi dưới dạng alert. Sau đó, chúng ta có thể sử dụng cảnh báo đó để chạy active-respone.

Thiết lập một thư mục trên máy endpoint
```bash
sudo su
mkdir /tmp/malware
chmod 777 /tmp/malware
```

4.2 Cấu hình FIM
Cấu hình FIM để giám sát tính toàn vẹn của tệp trên máy chủ này, truy cập vào Group, chỉnh sửa tác nhân trong agent.conf 
(hoặc truy cập vào file /var/ossec/etc/shared/agent.conf)
Thêm đoạn mã sau để giám sát file cần giám sát vừa tạo
```bash
<agent_config os="Linux">
  <syscheck>
    <directories check_all="yes" realtime="yes">/tmp/malware</directories>
  </syscheck>
</agent_config>
```

Khởi động lại wazuh-agent:

sudo systemctl restart wazuh-agent
4.3 Kiểm tra FIM
Tạo một file bất kỳ trong thư mục giám sát:

echo "hello" >> /tmp/malware/check.txt
👉 Sinh viên kiểm tra log và alert trên Wazuh Dashboard để xác nhận hệ thống đã phát hiện thay đổi file.

5. Task 2 – Tích hợp VirusTotal vào Wazuh
5.1 Cấu hình VirusTotal
Trên máy monitor, mở file cấu hình:

sudo nano /var/ossec/etc/ossec.conf
Thêm đoạn cấu hình sau:

<integration>
  <name>virustotal</name>
  <api_key>API_KEY</api_key>
  <group>syscheck</group>
  <alert_format>json</alert_format>
</integration>
Thay API_KEY bằng VirusTotal API key của bạn.

Khởi động lại wazuh-manager:

systemctl restart wazuh-manager
5.2 Thử nghiệm VirusTotal
Tải file kiểm thử mã độc EICAR vào thư mục giám sát:

curl https://secure.eicar.org/eicar.com -o /tmp/malware/eicar
👉 Sinh viên kiểm tra trên Wazuh Dashboard và trả lời:

Hash của file

Số lượng vendor trên VirusTotal phát hiện file là mã độc

6. Task 3 – Active Response loại bỏ mã độc
6.1 Tạo script Active Response
Trên máy agent:

cd /var/ossec/active-response/bin/
nano remove-threat.sh
Nội dung script:

#!/bin/bash

LOCAL=`dirname $0`;
cd $LOCAL
cd ../

PWD=`pwd`

read INPUT_JSON
FILENAME=$(echo $INPUT_JSON | jq -r .parameters.alert.data.virustotal.source.file)
COMMAND=$(echo $INPUT_JSON | jq -r .command)
LOG_FILE="${PWD}/../logs/active-responses.log"

if [ ${COMMAND} = "add" ]; then
  printf '{"version":1,"origin":{"name":"remove-threat","module":"active-response"},"command":"check_keys","parameters":{"keys":[]}}\n'
  read RESPONSE
  COMMAND2=$(echo $RESPONSE | jq -r .command)
  if [ ${COMMAND2} != "continue" ]; then
    echo "`date` Remove threat aborted" >> ${LOG_FILE}
    exit 0
  fi
fi

rm -f $FILENAME
Cấp quyền cho script:

sudo chmod 750 /var/ossec/active-response/bin/remove-threat.sh
sudo chown root:wazuh /var/ossec/active-response/bin/remove-threat.sh
6.2 Kích hoạt Active Response
Mở file ossec.conf và thêm:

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
6.3 Kiểm tra kết quả
Tải lại file mã độc vào /tmp/malware

Quan sát:

Alert xóa file

File mã độc đã bị loại bỏ khỏi hệ thống

7. Kết thúc bài lab
Kết thúc lab bằng lệnh:

stoplab nsm-wazuh-vt
Sau khi kết thúc, hệ thống sẽ tạo một file .zip chứa kết quả và hiển thị vị trí lưu.

8. Khởi động lại bài lab (nếu cần)
labtainer -r nsm-wazuh-vt
