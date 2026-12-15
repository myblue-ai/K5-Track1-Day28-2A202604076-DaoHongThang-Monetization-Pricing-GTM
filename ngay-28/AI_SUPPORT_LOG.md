# Nhật ký hỗ trợ AI

**Khai báo:** Claude (Claude Code, trong VS Code) đọc toàn bộ repo, chọn bài A, điền file Excel, soạn bản nháp cả 6 file `.md` và nhật ký này. Bảng dưới ghi các phương án AI đã đưa ra và phương án nào được đưa vào bài. Cột "Quyết định" là quyết định trong bản nháp; người nộp đọc lại, đổi nếu không đồng ý, rồi chịu trách nhiệm phần nộp.

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Value metric (docs/04) | Bán theo từng lượt đăng ký khóa, vì giá trị tạo ra tới 324 triệu/tháng | Từ chối | Chưa đo được attribution: phụ huynh có thể đăng ký vì người quen giới thiệu. Giữ đơn vị là hội thoại tự xử lý xong, kiểm được bằng log |
| Value metric (docs/04) | So với Intercom Fin 0,99 USD/outcome và Salesforce Agentforce 2 USD/hội thoại | Chấp nhận | AI mở trang giá ngày 15/12/2026 và lấy số từ trang, không lấy từ trí nhớ. Zendesk cũng được tra nhưng không dùng vì đề chỉ cần 2 |
| CFO stress test (docs/05) | Chọn biến thể B, nhận luôn phần chuyển người để dễ bán trọn gói | Từ chối | Nháp tab price G11–G13: giá sàn lên 13.176đ, vượt giá trần 6.000đ; biên ở giá 5.500đ còn 20,1% |
| CFO stress test (docs/05) | Bán 5.800đ, khoảng giữa hành lang giá, để có thêm đệm | Từ chối | Cộng 5,4 triệu công xử lý ca chuyển, khách tốn 17,58 triệu, chỉ rẻ hơn lương 0,42 triệu. Giữ 5.500đ, khách rẻ hơn 1,05 triệu |
| CFO stress test (docs/05) | Containment 70% của đề có thể cao hơn số đo theo định nghĩa 24 giờ | Chấp nhận | Định nghĩa job chặt hơn nên phải đo lại. Ghi thành việc của tháng 1 và giữ ngưỡng dừng ký ở 65%, trên ngưỡng sống còn 57,9% |
| Chọn kênh (docs/06) | Partner-led qua EduManager, vì 444 USD/tháng nằm trong vùng chết và họ có 1.200 trung tâm | Từ chối | Nháp tab channel G8–G11: hoa hồng 12 tháng 41,58 triệu, gấp 1,7 lần chi phí tự bán; ngưỡng containment lên 82,8% trong khi mới có 70% |
| Chọn kênh (docs/06) | Vùng chết nghĩa là sales-led không khả thi | Một phần | Mốc 50–1.000 USD là kinh nghiệm, phép tính riêng ra hoàn vốn 3,2 tháng. Nhận phần cảnh báo: thêm hợp đồng tối thiểu 6 tháng |
| Bộ bằng chứng (docs/07) | Dùng kết quả eval Day 21 (24/24 ca) và dashboard Day 27 làm bằng chứng "Đã có" | Từ chối | Hai bài đó đo sản phẩm khác (đặt vé nhà xe, Keeply). Ghi "Chưa có" kèm người làm và deadline |
| Sửa sau test người lạ (docs/08) | Từ 2 câu bạn cùng lớp hỏi lại, AI soạn câu sửa trên ONE-PAGER và điền README mục 2 | Chấp nhận | Câu hỏi là của người đọc, AI chỉ soạn phần sửa. Các số thêm vào (16,95; 1,05; 41,58 triệu) lấy từ tab price, cost và channel |
| Công thức Excel | Ghi công thức vào ô xanh dương qua Excel | Chấp nhận | Lần ghi đầu bị lỗi nên bỏ, làm lại từ file gốc. Sau đó mọi ô tự kiểm báo Đạt; tính tay lại chi phí AI 0,0258 USD và ngưỡng 57,9% đều khớp |
