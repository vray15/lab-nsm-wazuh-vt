# 🚀 Labtainers – Bài Lab Giám Sát & Phát Hiện Với Wazuh

Chào mừng bạn đến với bài lab về Wazuh SIEM! Trong môi trường thực tế của một SOC (Security Operations Center), bạn sẽ học cách giám sát và phát hiện mối đe dọa như một chuyên gia an ninh mạng.

## 🎯 1. Mục Tiêu Bài Lab
Bài lab này được thiết kế để giúp bạn:
- **Làm quen**: Với mô hình giám sát an ninh sử dụng **Wazuh SIEM** – công cụ mạnh mẽ cho bảo mật.
- **Triển khai**: Hiểu cách cài đặt và kết nối **Wazuh Manager** với **Wazuh Agent**.
- **Thực hành**: Sinh log và quan sát cảnh báo bảo mật trong thời gian thực.
- **Liên hệ**: Kiến thức SOC Tier 1 vào môi trường thực tế, chuẩn bị cho công việc chuyên nghiệp.

---

## 🖥️ 2. Yêu Cầu Môi Trường
Để bắt đầu, đảm bảo bạn có:
- **Hệ điều hành**: Linux (khuyến nghị Ubuntu 20.04 trở lên).
- **Công cụ**: Đã cài đặt **Labtainers** và Docker hoạt động ổn định.

Nếu chưa có, hãy cài đặt trước để tránh gián đoạn!

---

## ▶️ 3. Hướng dẫn thực hành
Trong file: ``nsm-wazuh-vt/student_guide.md``

## 🌐 4. Môi Trường Lab
Sau khi khởi động thành công, bạn sẽ thấy 2 terminal ảo xuất hiện:

- **monitor**: Đây là Wazuh Manager.
- **agent**: Đại diện cho Endpoint (Wazuh Agent).

**Mô hình tổng quát**:
```
[ Wazuh Agent ]  --->  [ Wazuh Manager ]
        |                     |
     Sinh log             Phân tích & cảnh báo
```

Hãy tưởng tượng agent như "mắt xích" trên endpoint, gửi thông tin về manager để xử lý!

## 📋 5. Nội Dung Thực Hành
Bạn sẽ hoàn thành các nhiệm vụ sau một cách thú vị:

- **Task 1: Cấu hình máy chủ giám sát file **

- **Task 2: Cấu hình tích hợp irusTotal vào wazuh-manager**

- **Task 3: Phát hiện và loại bỏ phầm mềm độc hại bằng cách sử dụng virustotal**

## ✅ 6. Kết Quả Mong Đợi
Sau bài lab, bạn sẽ tự tin:
- Trình bày luồng log từ endpoint đến SIEM một cách rõ ràng.
- Hiểu cách SIEM phát hiện hành vi bất thường.
- Liên hệ quy trình xử lý sự cố trong SOC thực tế – nền tảng cho sự nghiệp!

## 📜 7. Quy Định
Để đảm bảo an toàn và hiệu quả:
- Không chỉnh sửa cấu hình hệ thống ngoài phạm vi bài lab.
- Không sử dụng payload hoặc công cụ tấn công bên ngoài.

## 📚 8. Tài Liệu Tham Khảo
Đừng quên khám phá thêm:
- [Wazuh Documentation](https://documentation.wazuh.com/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [Labtainers Official Guide](https://nps.edu/web/c3o/labtainers)

Chúc bạn hoàn thành bài lab một cách xuất sắc và học hỏi nhiều điều thú vị!🚀
