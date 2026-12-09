# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Chỉ hiển thị gợi ý mở rộng viết tắt và mốc giờ bên dưới bản ghi chú gốc, không tự sửa chữ và không tự đặt nhắc | Đọc từng ghi chú, tự chọn dùng gợi ý hoặc tự sửa chữ và tự bấm đặt lịch nhắc cho mọi việc | Không cần: điểm xuất phát | Dữ liệu: bộ ghi chú mẫu từ Ngày 19. Hạ tầng: lưu riêng bản gốc và ghi nhật ký mọi gợi ý. Tuân thủ: thông báo rõ cho người dùng biết gợi ý do AI tạo. | 100% | Người dùng cuối trực tiếp duyệt từng ghi chú |
| Mức 1 · Hỗ trợ có duyệt | Tự chuẩn hóa viết tắt phổ biến và gắn sẵn 1 mốc nhắc mặc định kèm bản gốc, đánh dấu ca không chắc để người dùng kiểm tra | Duyệt toàn bộ ca AI đánh dấu không chắc và rà ngẫu nhiên 20% ghi chú trong ngày, tự chỉnh lịch nếu sai | Tỷ lệ người dùng phải sửa < 15% và sai hạn chót nghiêm trọng = 0 trên >= 500 ca ghi chú thử (lỗi thật < 0,6%), trưởng nhóm sản phẩm xác nhận | Dữ liệu: hoàn thành bộ đề chuẩn 200 ca có độ khớp >= 90%. Hạ tầng: có danh sách cặp từ đã đổi và hàng chờ ca không chắc. Con người: hướng dẫn người dùng đối chiếu bản gốc. | 25% | Người dùng cuối duyệt ca không chắc; kiểm thử viên duyệt mẫu |
| Mức 2 · Tự động một phần | Tự động gom ghi chú từ Điện thoại, Obsidian PC, Zalo và đặt nhiều lần nhắc; tự đẩy ca mơ hồ hoặc chứa mật khẩu sang hàng chờ | Chỉ xử lý các ghi chú mơ hồ bị đẩy lên và kiểm tra ngẫu nhiên 5% ghi chú đã tự động đặt nhắc | Đúng viết tắt và hạn chót >= 97% trên >= 500 ca bộ đề; 0 ca lộ mật khẩu trên >= 1.000 ca (lỗi thật < 0,3%), kỹ sư trưởng và trưởng nhóm sản phẩm xác nhận | Dữ liệu: bộ đề 500 ca và tập kiểm thử bảo mật. Tuân thủ: hoàn thành phân loại rủi ro và khóa gửi mật khẩu ra ngoài trước Mức 2. Con người: cài sẵn ca sai mẫu để kiểm tra người duyệt. | 10% | Người dùng cuối xử lý ca mơ hồ; kiểm thử viên rà ngẫu nhiên |
| Mức 3 · Tự động có giám sát | Tự động gom việc lúc 20:00 mỗi tối, đồng bộ đa nguồn và quản lý lịch nhắc trọn gói cho ghi chú thông thường | Không duyệt từng ghi chú; theo dõi bảng chỉ số hàng tuần, xử lý khiếu nại và ngoại lệ khi có cảnh báo | Hoàn thành việc đúng hạn tăng >= 25% so với nhóm không dùng trên >= 1.000 ca tuần; khiếu nại < 1% và 0 lỗi nghiêm trọng trên >= 1.000 ca (lỗi thật < 0,3%), quản lý sản phẩm và trưởng kỹ thuật xác nhận | Hạ tầng: bảng giám sát theo ngày, hoàn tác một chạm và nút lùi khẩn cấp về Mức 1. Tuân thủ: người dùng bật đồng ý rõ ràng và có nút tắt thông báo. Con người: trực vận hành theo dõi ngưỡng dừng mỗi tuần. | 5% | Vận hành sản phẩm theo dõi bảng chỉ số và ca ngoại lệ |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 45
- Chi phí hạ tầng, công cụ khác mỗi việc: 80
- Số phút mỗi lần duyệt: 1,5
- Chi phí một giờ của người duyệt: 60.000
- Doanh thu hoặc giá trị mỗi việc: 1.500
- Nguồn các số trên: Ước lượng của nhóm (chưa có file CS9): 45 đ chi phí mô hình và 80 đ hạ tầng cho 1 lần xử lý ghi chú; chi phí giờ người duyệt 60.000 đ/giờ ước lượng theo công sinh viên hoặc nhân sự trẻ; mỗi lần duyệt mất 1,5 phút; giá trị mỗi việc tính theo 1,5 phút tiết kiệm ÷ 60 × 60.000 đ = 1.500 đ.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.625 | -8% |
| Mức 1 | 25% | 500 | 67% |
| Mức 2 | 10% | 275 | 82% |
| Mức 3 | 5% | 200 | 87% |

- Kết luận từ bảng C: Mức 0 lỗ biên (-8%) do phải duyệt 100%, nên chỉ dùng làm bước thử ngắn ban đầu; biên đạt trên 60% bắt đầu từ Mức 1 (67%) và đạt mức ổn định cao từ Mức 2 (82%), do đó Mức 2 là đích chính trong 6 tháng tới.
