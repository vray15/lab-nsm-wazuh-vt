# Lab: Wazuh - File Integrity Monitoring, VirusTotal Integration & Active Response

**Mục tiêu**  
- Cài đặt và kết nối Wazuh Manager + Agent  
- Thiết lập giám sát tính toàn vẹn file (FIM – File Integrity Monitoring)  
- Tích hợp VirusTotal để phân tích file nghi ngờ  
- Tạo Active Response tự động xóa file độc hại khi VirusTotal phát hiện  

**Môi trường**  
- Labtainer image: `nsm-wazuh-vt`  
- Hai máy ảo:  
  - `monitor` → Wazuh Manager + Dashboard  
  - `agent` → Wazuh Agent (máy endpoint/máy nạn nhân)  

## 1. Khởi động Lab

Mở terminal và chạy lệnh:

```bash
labtainer -r nsm-wazuh-vt

Khi được hỏi email → nhập mã sinh viên của bạn (dùng để chấm điểm).
Sau khi khởi động xong, sẽ xuất hiện 2 terminal:
monitor (máy chủ Wazuh)
agent (máy endpoint)


2. Cài đặt Wazuh Manager (trên terminal monitor)
Chạy lệnh sau:
Bashcurl -sO https://packages.wazuh.com/4.13/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -p 8080

Script sẽ cài đặt toàn bộ (indexer, server, dashboard).
Cuối quá trình sẽ hiển thị username và password → ghi lại cẩn thận.
Truy cập dashboard:
https://localhost:8080
Đăng nhập bằng tài khoản vừa nhận.

3. Triển khai Agent (trên dashboard và terminal agent)

Trên Wazuh Dashboard → Overview → Deploy new agent
Chọn:
Package: DEB amd64
Server address: điền IP của máy monitor (xem bằng lệnh ip a trên terminal monitor, thường là 192.168.x.x)

Copy lệnh cài đặt mà trang web sinh ra → paste vào terminal agent và thực hiện theo hướng dẫn.

→ Sau khi kết nối thành công, agent sẽ xuất hiện trong danh sách trên dashboard.
Task 1: Cấu hình File Integrity Monitoring (FIM)
Trên terminal agent:
Bashsudo su
mkdir /tmp/malware
chmod 777 /tmp/malware
Thêm cấu hình FIM
Chỉnh sửa file (trên agent):
Bashsudo nano /var/ossec/etc/shared/agent.conf
Thêm đoạn sau (thường thêm vào cuối file hoặc trong phần phù hợp):
XML<agent_config os="Linux">
  <syscheck>
    <directories check_all="yes" realtime="yes">/tmp/malware</directories>
  </syscheck>
</agent_config>
Lưu file → khởi động lại agent:
Bashsudo systemctl restart wazuh-agent
Kiểm tra FIM
Tạo file thử:
Bashecho "hello world" >> /tmp/malware/check.txt
→ Truy cập dashboard → Modules → Integrity Monitoring hoặc Security events → tìm alert về thay đổi trong /tmp/malware.
Task 2: Tích hợp VirusTotal
Yêu cầu: Bạn cần VirusTotal Public API Key (đăng ký miễn phí tại https://www.virustotal.com/gui/my-apikey)
Trên terminal monitor:
Bashsudo nano /var/ossec/etc/ossec.conf
Thêm đoạn sau vào phần <ossec_config>:
XML<integration>
  <name>virustotal</name>
  <api_key>THAY_BANG_API_KEY_CUA_BAN</api_key>
  <group>syscheck</group>
  <alert_format>json</alert_format>
</integration>
Lưu → khởi động lại manager:
Bashsudo systemctl restart wazuh-manager
Thử nghiệm tích hợp
Trên terminal agent:
Bashcurl https://secure.eicar.org/eicar.com -o /tmp/malware/eicar
→ Truy cập dashboard → Security events → lọc rule liên quan VirusTotal (thường rule ID ~871xx).
Câu hỏi trả lời:

Hash SHA256 của file là gì?
VirusTotal báo cáo bao nhiêu vendor phát hiện file độc hại? (detection / tổng số engine)

Task 3: Active Response – Tự động xóa file độc hại
Tạo script Active Response (trên máy agent)
Bashcd /var/ossec/active-response/bin/
sudo nano remove-threat.sh
Dán toàn bộ nội dung script:
Bash#!/bin/bash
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
Cấp quyền:
Bashsudo chmod 750 remove-threat.sh
sudo chown root:wazuh remove-threat.sh
Cấu hình Active Response (trên máy monitor)
Bashsudo nano /var/ossec/etc/ossec.conf
Thêm hai khối:
XML<command>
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
Lưu → khởi động lại:
Bashsudo systemctl restart wazuh-manager
Kiểm tra Active Response
Trên agent:
Bashcurl https://secure.eicar.org/eicar.com -o /tmp/malware/eicar-test
Quan sát:

Có alert VirusTotal trên dashboard không?
File /tmp/malware/eicar-testcòn tồn tại hay đã bị xóa tự động?
Kiểm tra log:

Bashsudo cat /var/ossec/logs/active-responses.log
Kết thúc Lab
Trên terminal đầu tiên (terminal chạy labtainer):
Bashstoplab nsm-wazuh-vt
→ Lab sẽ tạo file zip kết quả → ghi nhớ đường dẫn được in ra để nộp bài.
Khởi động lại lab (nếu cần làm lại)
Bashlabtainer -r nsm-wazuh-vt
Chúc bạn hoàn thành bài lab thành công!

Phiên bản Wazuh tham chiếu: 4.13.x
