# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Thử nghiệm nâng cấp StickySync từ Mức 0 lên Mức 1 cho 50 sinh viên trong 60 ngày, mục tiêu giảm tỷ lệ sửa gợi ý xuống dưới 15%, đạt biên lợi nhuận 67% và chốt quyết định mở rộng lên Mức 2 vào ngày 90. |
| 2. Ba việc chính | Bây giờ (0–3 tháng): Sửa luồng hẹn giờ, tìm viết tắt, xây bộ đề 200 ca và bảo vệ mật khẩu (lên Mức 1).<br>Tiếp theo (3–6 tháng): Đồng bộ đa nguồn, gom việc 20:00 và Trợ lý AI một chạm (Mức 2).<br>Sau này (6–12 tháng): OCR slide, thoại và nhắc theo thói quen (Mức 3). |
| 3. Cần gì | Nhân sự: nhóm 3 người hoàn thiện giao diện, bộ đề 200 ca và duyệt mẫu 20%.<br>Chi phí: ước lượng 500 đ mỗi việc ở Mức 1 (45 đ mô hình, 80 đ hạ tầng, 375 đ duyệt).<br>Dữ liệu: 500 ca ghi chú từ 50 sinh viên thử nghiệm. |
| 4. Rủi ro lớn nhất | Rủi ro lớn nhất là rối giao diện hoặc lộ mật khẩu ghi chú. Kiểm chứng sớm bằng khóa gửi mật khẩu ra ngoài trước ngày 45; dừng lên Mức 2 vào ngày 60 nếu tỷ lệ sửa gợi ý >= 25% hoặc lộ >= 1 ca mật khẩu. |
| 5. Khi nào xem lại | Rà soát định kỳ vào Ngày 30 (tốc độ đặt nhắc và bộ đề), Ngày 60 (đánh giá cổng lên Mức 1) và Ngày 90 (chốt mở rộng lên Mức 2). Rà soát đột xuất khi có mô hình mới, đổi giá API, đối thủ lớn ra tính năng tương tự hoặc có quy định mới. |

## B · Slide

- Link hoặc file slide: [ngay-23/slide-lanh-dao.pdf](slide-lanh-dao.pdf)

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Tầng Bây giờ giao vào ngày 60 (hoàn thành 4 việc nền và đánh giá cổng lên Mức 1 với tỷ lệ sửa dưới 15%, 0 lỗi nghiêm trọng trên 500 ca). Tầng Tiếp theo có ngày ra quyết định vào ngày 90 để chốt lên Mức 2 hay giữ Mức 1. Tầng Sau này chỉ triển khai khi Mức 2 ổn định, đủ dữ liệu thói quen và giữ biên lợi nhuận từ 60% trở lên. |
| Nếu sai thì sao? | Có điều kiện dừng rõ ràng: nếu vào ngày 60 tỷ lệ người dùng sửa gợi ý >= 25% hoặc có >= 1 ca lộ mật khẩu, nhóm sẽ dừng mở rộng và lùi về Mức 0. Giai đoạn đầu chỉ thử giới hạn 50 sinh viên (chi phí ước lượng 500 đ mỗi việc ở Mức 1, tối đa khoảng 250.000 đ cho 500 ca thử) và báo trước rủi ro ngay tại mốc ngày 30. |
