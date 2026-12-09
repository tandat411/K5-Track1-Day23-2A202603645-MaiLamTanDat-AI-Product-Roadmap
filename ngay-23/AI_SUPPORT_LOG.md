# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn hoặc nhóm làm, và đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-va-nop-bai.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Gom đầu vào và rà soát repo cũ (NV0) | Đọc lại các repo Ngày 17, Ngày 19 và tóm tắt các đầu vào nhóm đã có để điền bảng đầu vào | Cung cấp ngữ cảnh môn học, xác nhận tiếp tục dùng sản phẩm StickySync và xác nhận lớp hiện tại | Kiểm tra lại link hai repo Ngày 17 và Ngày 19 ở chế độ công khai, rà lại 4 đầu vào chưa có để gắn việc bổ sung tương ứng |
| Viết giả thuyết và chấm điểm ưu tiên (NV1–NV2) | Đề xuất 8 việc theo mẫu giả thuyết và gợi ý các việc dễ bị mô hình nền làm thay (OCR, thoại, hỏi đáp chung) | Rà từng giả thuyết theo kết quả test Ngày 19, chỉnh lại mức Tự tin, Sẵn sàng đánh giá và Chọn giải pháp | Giữ Tự tin tối đa 0,8 vì chưa đo quy mô lớn; giữ Sẵn sàng đánh giá từ 0,3 trở xuống cho khớp NV0; chạy script tính điểm tự động |
| Thiết kế 4 mức tự động và lộ trình 3 tầng (NV3–NV4) | Gợi ý phân tách 4 mức theo vai trò người duyệt, ước lượng chi phí mỗi việc và dựng bảng 3 tầng, lịch rà soát | Xem lại từng cổng đánh giá, đối chiếu số liệu chi phí ở bảng C và kiểm tra độ thực tế của điều kiện dừng ở quy mô 50 sinh viên | Sửa cách ghi cỡ mẫu cổng Mức 1 thành "500 ca ghi chú thử" cho đúng quy tắc ba; đảm bảo tầng Sau này không chứa ngày giao cụ thể |
| Viết slide lãnh đạo và kiểm tra nộp bài (NV5) | Rút gọn nội dung 5 ô theo nguyên tắc kết luận trước (tối đa 60 chữ mỗi ô) và xuất slide PDF một trang | Kiểm tra lại số liệu trên slide khớp hoàn toàn với bảng 3 tầng và tập trả lời hai câu hỏi của lãnh đạo | Chạy script tự kiểm `kiem_nop_bai.py` để xác nhận không còn lỗi hay cảnh báo và mở xem lại file PDF slide |
