# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Sản phẩm: trợ lý tư vấn buổi tối cho trung tâm tiếng Anh (bài A, tình huống giả định).

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI cho trung tâm tiếng Anh, cài trên Zalo OA và fanpage | Phần mềm | Người phụ trách marketing hoặc vận hành đề xuất, chủ trung tâm ký | Các phần mềm chatbot trả phí theo tháng và ChatGPT khoảng 20 USD/tháng |
| Câu B · nhận một phần việc đang có người làm | Người trực tin nhắn tư vấn của trung tâm: trả lời học phí, lịch khai giảng và đặt lịch học thử lúc 21h30, ca khó thì chuyển tư vấn viên | Nhân sự | Chủ trung tâm, người đang duyệt lương ca tối | 2 tư vấn viên ca tối và cuối tuần, 18.000.000đ/tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Túi nhân sự đã chi sẵn 18.000.000đ/tháng cho đúng việc này và chủ trung tâm tự ký, nên không phải xin một dòng ngân sách mới. Vào túi phần mềm thì bị so với công cụ khoảng 20 USD (520.000đ/tháng), thấp hơn cả chi phí 3.823.392đ/tháng để phục vụ một trung tâm.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn trên Zalo OA và fanpage: học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử. 3.000 cuộc/tháng, 45% (1.350 cuộc) rơi vào 18h–23h và cuối tuần |
| 2. Hôm nay ai làm | 2 tư vấn viên ca tối và cuối tuần; giờ hành chính là tư vấn viên ban ngày |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Tiền: 2 × 9.000.000 = 18.000.000đ/tháng. Giờ công: nếu mỗi cuộc mất 6 phút như một ca chuyển người (giả định) thì 3.000 cuộc là 300 giờ/tháng. Khách mất: đề không cho số phụ huynh bỏ đi vì chờ lâu, sẽ đo ở tháng 1; mỗi lượt đăng ký mất là 6.000.000đ học phí |
| 4. Ai duyệt khoản đó | Chủ trung tâm (kiêm giám đốc), người ký bảng lương hằng tháng |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời học phí, lịch khai giảng, chính sách theo bảng trung tâm đã duyệt | Sản phẩm nhận | Chỉ trả lời từ bảng đã duyệt, không có trong bảng thì chuyển người |
| Hướng dẫn phụ huynh làm bài kiểm tra trình độ | Sản phẩm nhận | Gửi link, nhắc bước; không tự kết luận trình độ |
| Đặt lịch học thử vào khung giờ còn trống | Sản phẩm nhận | Khoảng 180 lịch/tháng qua trợ lý |
| Ca khó, phụ huynh muốn gặp người | Vẫn để người | 900 cuộc/tháng, 6 phút mỗi cuộc = 90 giờ công của trung tâm |
| Chốt đăng ký, thu học phí, thương lượng giảm giá | Vẫn để người | Trợ lý không hứa giảm giá |
| Khiếu nại, hoàn học phí | Vẫn để người | Chuyển ngay, không trả lời thay |

Điều phải nói trước với khách: trợ lý **không** thay trọn 2 người. Trung tâm vẫn phải bố trí 90 giờ/tháng cho 900 ca chuyển. Tính cả phần công này (5.400.000đ), trung tâm chỉ rẻ hơn hiện tại 1.050.000đ/tháng (tab `price`, vùng nháp G16–G17). Lợi ích còn lại là có người trả lời ngay lúc 21h30.

## Định nghĩa một job

- Một job là: một hội thoại mà trợ lý đã trả lời ít nhất một câu hỏi tư vấn, và trong 24 giờ sau câu trả lời cuối, phụ huynh không hỏi lại việc đó, không đòi gặp người và không tư vấn viên nào phải nhắn vào.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Đó là một cuộc tư vấn mà tư vấn viên của trung tâm không phải đụng tay, đúng việc họ đang trả lương |
| Đếm tự động được không? Đếm bằng gì? | Được. Log hội thoại trên Zalo OA và fanpage: thời điểm tin cuối của trợ lý, có tin mới của phụ huynh trong 24 giờ không, có cờ chuyển người hoặc tin của tư vấn viên không. Một hội thoại chỉ đếm một lần |
| Viết thành câu chặt được không? | Được, câu trên. Kẽ hở: phụ huynh im lặng vì bực cũng bị đếm là xong, nên QA đọc lại 5% (150 cuộc/tháng); cuộc nào trả lời sai hoặc phụ huynh bỏ dở vì chưa được giải đáp thì gạch khỏi hóa đơn, và trung tâm cũng được tự gạch trong 7 ngày |
