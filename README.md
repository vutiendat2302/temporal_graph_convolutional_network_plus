# Báo cáo Nghiên cứu
## Improved T-GCN: Mạng Nơ-ron Đồ thị Không gian - Thời gian tích hợp Cơ chế Chú ý cho Dự báo Giao thông tại Hà Nội

Tắc nghẽn giao thông đang là vấn đề cấp bách tại các đô thị phát triển nhanh như Hà Nội. Các phương pháp dự báo truyền thống thường gặp khó khăn trong việc nắm bắt các phụ thuộc không gian phi tuyến phức tạp và các quy luật thời gian động trên mạng lưới đường xá bất quy tắc. Để giải quyết thách thức này, chúng tôi đề xuất mô hình **T-GCN Cải tiến (Improved Temporal Graph Convolutional Network)**. Mô hình này được phát triển dựa trên kiến trúc T-GCN gốc (GCN + GRU), tích hợp thêm **Cơ chế Chú ý Không gian - Thời gian (Spatial-Temporal Attention)** và các **Yếu tố ngoại sinh** (thời tiết, tai nạn, mã hóa thời gian).

Cụ thể, các cải tiến bao gồm:
1.  **Tăng cường dữ liệu đầu vào:** Tích hợp mã hóa thời gian theo chu kỳ (Sin/Cos) và các yếu tố ngoại cảnh (lượng mưa, nhiệt độ, tai nạn) để nắm bắt các biến động theo ngữ cảnh.
2.  **Cơ chế Chú ý Không gian (Spatial Attention):** Thay thế ma trận kề tĩnh bằng cơ chế chú ý động, cho phép mô hình tự học các tương tác thay đổi theo thời gian giữa các nút giao thông.
3.  **Cơ chế Chú ý Thời gian (Temporal Attention):** Áp dụng trọng số chú ý lên các bước thời gian lịch sử để nhận diện các thông tin quá khứ quan trọng (ví dụ: giờ cao điểm).

Thực nghiệm trên bộ dữ liệu thực tế thu thập tại **khu vực Thanh Xuân Trung, Hà Nội** (thông qua Google Maps API) cho thấy mô hình T-GCN Cải tiến đạt hiệu suất vượt trội so với mô hình cơ sở, với **Độ chính xác (Accuracy) đạt 93%** và **hệ số R² đạt 0.91**.

Nếu tài liệu này hữu ích cho nghiên cứu của bạn, vui lòng trích dẫn công trình của chúng tôi như sau:
Bibtex @techreport{group15_2025_improved_tgcn, title={Khảo sát và Cải tiến Mạng Nơ-ron Đồ thị cho Dự báo Giao thông tại Hà Nội}, author={Vũ Tiến Đạt and Trần Đức Kiên and Tạ Văn Nghĩa}, institution={Trường Đại học Khoa học Tự nhiên - ĐHQGHN, Khoa Toán - Cơ - Tin học}, year={2025}, month={December}, type={Báo cáo Nghiên cứu Khoa học}, note={Giảng viên hướng dẫn: TS. Lê Huy Hoàng} }
### Kiến trúc Mô hình & Quy trình Thực hiện

**Quy trình Tổng thể (Data Pipeline):**
Quy trình bao gồm thu thập dữ liệu từ Google Maps API, làm sạch, trích xuất đặc trưng (Thời tiết, Mã hóa thời gian) và đưa vào huấn luyện mô hình.

**Kiến trúc Mô hình (Improved T-GCN):**
Mô hình kết hợp GCN (đặc trưng không gian), GRU (đặc trưng thời gian) và cơ chế Attention để gán trọng số động.

*Lưu ý: Vui lòng tham khảo báo cáo chi tiết để xem công thức toán học của các lớp Spatial và Temporal Attention.*

**Kết quả Dự báo:**
Mô hình bám sát xu hướng giao thông thực tế, khắc phục hiện tượng "làm mượt quá mức" (over-smoothing) thường gặp ở các mô hình GNN truyền thống.

---
**Nhóm sinh viên thực hiện (Nhóm 15):**
* Vũ Tiến Đạt (23000111)
* Trần Đức Kiên (23000131)
* Tạ Văn Nghĩa (23000145)

**Giảng viên hướng dẫn:**
* TS. Lê Huy Hoàng