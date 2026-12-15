# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md).

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Có thể sai. Vì vậy phạm vi bị giới hạn: trợ lý chỉ trả lời học phí, lịch và chính sách theo bảng trung tâm đã duyệt. Câu nào không có trong bảng, có yêu cầu giảm giá, hoàn phí hay khiếu nại thì chuyển tư vấn viên. Trong eval và chạy thử, 70% cuộc tự xong và 30% chuyển người; con số này **không** có nghĩa là 70% câu trả lời đều đúng, tỷ lệ báo sai học phí hiện chưa đo riêng.

Khi nói sai:

- Chúng tôi đọc lại 5% hội thoại (khoảng 150 cuộc/tháng). Trung tâm báo sai thì chúng tôi sửa trong ngày làm việc và cuộc đó không tính tiền.
- Nếu trợ lý báo sai học phí hoặc lịch dù bảng đã đúng, chúng tôi chịu trách nhiệm liên hệ đính chính cùng trung tâm. Nếu bảng của trung tâm cũ, trung tâm chịu.
- Chủ trung tâm có quyền tắt trợ lý bất cứ lúc nào; tin nhắn khi đó về lại hộp thư của tư vấn viên.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Dữ liệu ở đây là tin nhắn của phụ huynh, tên và số điện thoại phụ huynh, tên, tuổi và trình độ của con. Chúng tôi không dùng các dữ liệu này để huấn luyện mô hình, và không dùng hội thoại của trung tâm này để trả lời cho trung tâm khác.

Tin nhắn có đi qua một nhà cung cấp mô hình bên ngoài để tạo câu trả lời. Điều khoản "không dùng dữ liệu API để huấn luyện" của nhà cung cấp **chưa** được đính kèm vào hồ sơ. Chúng tôi sẽ gửi bản điều khoản đó trước khi bật trợ lý với dữ liệu thật (hạn 29/12/2026); chưa có thì chỉ demo bằng dữ liệu giả. Số điện thoại và tên trẻ được che trước khi đưa vào tập đọc lại QA.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Tin nhắn gốc luôn nằm trong Zalo OA và fanpage do chính trung tâm sở hữu, nên chúng tôi ngừng thì trung tâm không mất lịch sử trò chuyện. Phần chúng tôi giữ là log xử lý, bảng câu trả lời đã duyệt và danh sách lịch học thử.

Hợp đồng sẽ ghi ba điều: báo trước 60 ngày; xuất toàn bộ phần này ra file Excel hoặc CSV trong 7 ngày kể từ khi yêu cầu; xóa bản của chúng tôi trong 30 ngày sau khi bàn giao và gửi xác nhận bằng văn bản. Trung tâm tự gỡ quyền của chúng tôi trong phần quản trị OA và fanpage. Quy trình xuất này chưa chạy thử lần nào, sẽ chạy thử ở trung tâm đầu tiên.

## Bộ bằng chứng

Các bài Day 21–27 tôi làm cho sản phẩm khác (trợ lý đặt vé nhà xe, trợ lý kiểm chứng tin, app biên bản họp Keeply). Phương pháp và khung dùng lại được, số thì không, nên những dòng đó ghi "Chưa có" cho sản phẩm này.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Mới có một con số containment 70% của đề. Đào Hồng Thắng dựng bộ ca tư vấn và đo tỷ lệ báo sai học phí, dùng lại khung rubric và luật ship của bài trợ lý đặt vé · 29/12/2026 |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Đã có nguyên tắc ở câu 1 phía trên, chưa thành văn bản ký được. Đào Hồng Thắng viết một trang theo khung phân tích rủi ro Day 22, kèm điều khoản nhà cung cấp mô hình · 29/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Đã có một luật dừng (containment < 65% trong 2 tuần, xem 4-channel.md). Còn thiếu cổng bật từng mức tự động. Đào Hồng Thắng viết theo khung 4 mức Day 23 · 31/12/2026 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | File 3-cost-price.xlsx: chi phí 1.821đ mỗi cuộc xong, bán 5.500đ, biên lãi gộp 66,9%, hoàn vốn bán hàng 3,2 tháng |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Đào Hồng Thắng dựng 3 đèn theo tuần (containment, chi phí API mỗi cuộc, ca chuyển chưa ai gọi lại), theo khung dashboard Keeply Day 27 · 15/01/2027 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Bản mẫu 4 con số ở mục dưới, dùng số của đề; bản có số thật đầu tiên gửi sau tháng 1 |

## Báo cáo tháng gửi người giữ tiền

Người nhận: chủ trung tâm. Giá trị là số mẫu từ đề bài A, chưa phải số thật.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số cuộc tư vấn không cần nhân viên | 2.100 trên 3.000 cuộc | Phần việc họ không phải trả lương để làm |
| Tổng tiền cho việc trực tin nhắn | 16.950.000đ (hóa đơn 11.550.000đ + 90 giờ công xử lý ca chuyển 5.400.000đ), so với 18.000.000đ tiền lương trước đây | So được ngay với bảng lương, không giấu phần công còn lại |
| Lịch học thử đặt qua trợ lý | 180 lịch, khoảng 54 lượt đăng ký, 324.000.000đ học phí | Tiền vào. Ghi rõ đây là lịch đi qua trợ lý, không nhận hết là công của trợ lý |
| Ca chuyển quá 12 giờ chưa ai gọi lại | 0 trên 900 ca (mục tiêu) | Mỗi ca bỏ quên có thể mất 6.000.000đ học phí, và phần này do nhân viên của họ xử lý |
