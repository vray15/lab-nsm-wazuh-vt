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

### 2.1 Chạy iModule

Mở terminal và khởi động bài lab bằng lệnh:

```bash
labtainer -r nsm-wazuh-vt
```


#Lưu ý:
Khi được yêu cầu nhập email, sinh viên bắt buộc sử dụng mã sinh viên để phục vụ cho việc chấm điểm.

2.2 Môi trường lab
Sau khi lab khởi động thành công, hệ thống sẽ xuất hiện 2 terminal ảo:

monitor: Đại diện cho Wazuh Manager

agent: Đại diện cho máy endpoint (Wazuh Agent)

3. Cài đặt Wazuh Manager và Agent
3.1 Cài đặt Wazuh Manager (trên monitor)
Thực hiện lệnh sau trên terminal monitor:

curl -sO https://packages.wazuh.com/4.13/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -p 8080
Sau khi cài đặt hoàn tất:

Ghi lại username và password

Truy cập trình duyệt tại:
👉 https://localhost:8080

Đăng nhập vào Wazuh Dashboard

3.2 Kết nối Wazuh Agent
Tại giao diện Wazuh Dashboard:

Chọn Overview

Chọn Deploy new agent

Tại Select the package to download and install:
→ chọn DEB amd64

Tại Server address:
→ nhập địa chỉ của Wazuh Manager

Thực hiện các bước tiếp theo theo hướng dẫn trên giao diện để hoàn tất cài đặt wazuh-agent.

4. Task 1 – Cấu hình File Integrity Monitoring (FIM)
4.1 Tạo thư mục giám sát trên máy agent
Trên terminal agent, thực hiện:

sudo su
mkdir /tmp/malware
chmod 777 /tmp/malware
4.2 Cấu hình FIM
Truy cập cấu hình agent bằng một trong hai cách:

Qua Group trên Wazuh Dashboard
hoặc

Trực tiếp chỉnh sửa file:

/var/ossec/etc/shared/agent.conf
Thêm nội dung sau:

<agent_config os="Linux">
  <syscheck>
    <directories check_all="yes" realtime="yes">/tmp/malware</directories>
  </syscheck>
</agent_config>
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
