# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Chưa có | Ước lượng chi phí mô hình, hạ tầng, thời gian duyệt và giá trị mỗi việc ở Nhiệm vụ 3 mục B; dùng làm căn cứ kinh tế và điều kiện dừng ở tầng Bây giờ. |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | [K5-Track1-Day17-NTD](https://github.com/tandat411/K5-Track1-Day17-NTD) (3 cuộc phỏng vấn, giả thuyết vấn đề); [Three-Option Design Sheet](https://github.com/tandat411/K5-Track1-Day19-NTD/blob/main/three-option-design-sheet.md) | Dùng làm căn cứ viết danh sách việc và giả thuyết ở Nhiệm vụ 1. |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | [Tổng hợp chạy thử Ngày 19](https://github.com/tandat411/K5-Track1-Day19-NTD/blob/main/group-feedback-synthesis.md) (3 phiên test người dùng thật, 2/3 chọn Option B StickySync, ghi nhận lỗi tìm "mk" và chọn giờ nhắc) | Dùng làm bằng chứng cho các việc sửa luồng hẹn giờ, tìm kiếm viết tắt ở Nhiệm vụ 1 và cổng đánh giá ở Nhiệm vụ 3. |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | Chưa có | Thêm việc xây bộ đề chuẩn 200 ca ghi chú thực tế (viết tắt, không dấu, ảnh slide, giọng nói) và cổng phát hành vào tầng Bây giờ ở Nhiệm vụ 1 và Nhiệm vụ 4. |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Chưa có | Thêm việc phân loại rủi ro và quy tắc ẩn, bảo vệ thông tin nhạy cảm (như mật khẩu trong ghi chú) vào tầng Bây giờ, hoàn thành trước khi lên Mức 2. |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Chưa có | Dùng lịch rà soát ngày 30, 60, 90 ở Nhiệm vụ 4 để theo dõi chỉ số và quyết định đi tiếp hay dừng. |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số đầu việc từ ghi chú được người dùng hoàn thành đúng hạn nhờ nhắc việc của ứng dụng mỗi tuần (việc/tuần)
- Chỉ số đầu vào 1: Tỷ lệ ghi chú viết tắt hoặc ghi nhanh được AI nhận diện đúng việc cần làm và hạn chót trên bộ đề kiểm thử (%)
- Chỉ số đầu vào 2: Tỷ lệ người dùng tìm lại đúng ghi chú cũ (gồm viết tắt, ảnh slide, email) trong dưới 10 giây (%)
- Chỉ số đầu vào 3: Tỷ lệ người dùng giữ nguyên lịch nhắc do AI đề xuất mà không cần sửa lại (%)
