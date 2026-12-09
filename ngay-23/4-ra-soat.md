# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Tỷ lệ đặt nhắc < 15 giây (ngưỡng >= 85%); tiến độ bộ đề 200 ca (khớp >= 90%); tỷ lệ người dùng thử quay lại | Giữ hướng nếu đạt ngưỡng; sửa ngay giao diện chọn giờ nếu tỷ lệ bấm nhầm >= 10% | Trưởng nhóm sản phẩm |
| Ngày 60 | Tỷ lệ người dùng sửa gợi ý (ngưỡng < 15% trên >= 500 ca); tìm đúng ghi chú cũ (>= 90%); lỗi lộ mật khẩu (= 0) | Cho lên Mức 1 nếu qua đủ cổng; dừng mở rộng và lùi về Mức 0 nếu sửa >= 25% hoặc có ca lộ mật khẩu | Trưởng nhóm sản phẩm và kỹ sư trưởng |
| Ngày 90 | Tỷ lệ giữ lịch nhắc gợi ý và biên lợi nhuận thực tế (ngưỡng biên >= 60%); tiến độ chuẩn bị đồng bộ đa nguồn | Đi tiếp tầng Tiếp theo (lên Mức 2) nếu đạt; đổi hướng thu hẹp tính năng AI nếu chi phí vượt ngưỡng hoặc giữ mức 1 | Quản lý sản phẩm và cả nhóm |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề 200–500 ca (ngưỡng đúng >= 97% cho Mức 2); tính lại chi phí mô hình mỗi việc (ngưỡng giữ biên >= 60%); theo dõi khiếu nại 14 ngày (< 1%) | Chuyển sang mô hình mới nếu đạt bộ đề và giữ biên >= 60%; giữ mô hình dự phòng hoặc hạ mức nếu độ chính xác giảm | Kỹ sư trưởng và quản lý sản phẩm |
| Giá mô hình thay đổi | Chi phí mỗi việc và biên lợi nhuận ở bảng C (ngưỡng biên >= 60% ở Mức 1 và >= 75% ở Mức 2) | Đổi sang mô hình nhỏ hơn cho tác vụ phân loại nếu chi phí tăng làm biên < 60%; hoặc đẩy lên Mức 2 sớm hơn nếu giá giảm mạnh | Quản lý sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Tỷ lệ người dùng vẫn giữ đồng bộ đa nguồn (>= 80%) và số việc sử dụng Trợ lý AI hỏi đáp | Bỏ tính năng bị trùng (như hỏi đáp hoặc OCR riêng), chuyển sang dùng API nền tảng và tập trung vào đồng bộ Obsidian PC, Zalo | Cả nhóm và quản lý sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Số đầu mục tuân thủ xử lý dữ liệu cá nhân đạt 100%; 0 ca gửi mật khẩu ra mô hình ngoài trên bộ kiểm thử 100 ca | Bổ sung màn hình đồng ý xử lý dữ liệu và đặt hạn tuân thủ làm mốc cứng trước mọi đợt mở rộng mới; tạm dừng nếu chưa đạt | Trưởng kỹ thuật và phụ trách tuân thủ |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Người dùng thấy giao diện rối mắt khi ghép thêm đồng bộ và AI, hoặc AI đoán sai hạn chót khiến họ tốn công sửa nhiều hơn làm tay | Điều kiện dừng | Dòng 8, tầng Bây giờ và tầng Tiếp theo trong 3-lo-trinh-ba-tang.md |
| 2 | Lộ mật khẩu email hoặc thông tin nhạy cảm trong ghi chú khi gửi ra mô hình bên ngoài, khiến người dùng mất niềm tin và bỏ ứng dụng | Việc tầng Bây giờ | Việc 4 trong 1-danh-sach-viec.md và dòng 6, tầng Bây giờ trong 3-lo-trinh-ba-tang.md |
| 3 | Ứng dụng ghi chú mặc định trên điện thoại hoặc nền tảng lớn bổ sung miễn phí tính năng gom việc và hiểu viết tắt tương tự | Rủi ro theo dõi | Dòng 6 (Đối thủ hoặc nền tảng lớn ra tính năng tương tự) trong bảng A của 4-ra-soat.md |
