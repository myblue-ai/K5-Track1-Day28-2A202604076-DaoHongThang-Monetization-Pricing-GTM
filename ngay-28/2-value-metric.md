# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md).

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Cao | Ở mức hội thoại: log cho thấy không tư vấn viên nào nhắn vào, nên cuộc xong là do trợ lý; 2.100/3.000 cuộc theo eval và chạy thử của đề. Ở mức đăng ký khóa thì **Thấp**: 180 lịch học thử × 30% = 54 lượt đăng ký, nhưng phụ huynh có thể đến vì người quen giới thiệu, nên không tính tiền theo đăng ký |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | 70% cuộc tự xong từ đầu tới cuối, 30% (900 cuộc/tháng) phải chuyển tư vấn viên |

## Hai sản phẩm thật để so

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin | AI trả lời khách, không xong thì chuyển người | Một outcome, tối đa một outcome mỗi hội thoại. Một resolution được tính khi khách không hỏi thêm sau câu trả lời cuối của AI | 0,99 USD/outcome (25.740đ), tối thiểu 49 USD/tháng gồm 50 outcome | https://fin.ai/pricing (định nghĩa: https://www.intercom.com/help/en/articles/8205718-fin-ai-agent-outcomes) | 15/12/2026 |
| Salesforce Agentforce | Agent AI trò chuyện với khách hàng của doanh nghiệp | Một hội thoại, không xét xong hay chưa (usage); có lựa chọn khác là Flex Credits theo hành động | 2 USD/hội thoại (52.000đ) | https://www.salesforce.com/agentforce/pricing/ | 15/12/2026 |

Hai giá trên cao gấp 4,7 và 9,5 lần giá 5.500đ của bài này. Không neo theo chúng, vì khách ở đây so với lương tư vấn viên Việt Nam: 18.000.000đ ÷ 3.000 cuộc = 6.000đ/cuộc.

## Decision Note (3 câu)

1. Đơn vị chọn: Outcome, đếm mỗi hội thoại tư vấn trợ lý tự xử lý xong theo định nghĩa 24 giờ ở Trạm 1; cuộc phải chuyển người thì không tính tiền.
2. Attribution và autonomy, bằng chứng: attribution Cao ở mức hội thoại vì log chứng minh không có người nhắn vào, autonomy Trung bình vì eval cho 70% tự xong và 30% cần người.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: lệch một nửa, vì autonomy mới Trung bình thì ma trận nghiêng về hybrid; vẫn chọn outcome thuần vì chủ trung tâm so từng cuộc với lương, Intercom Fin đã quen bán theo cách này, và ta chịu được rủi ro cuộc hỏng khi containment còn trên ngưỡng 57,9%.

**Ai gánh phần khó đoán?** Trung tâm có nhiều tin nhắn hơn thì trả nhiều hơn, nên khách dùng nặng không làm ta lỗ. Rủi ro nằm ở hai chỗ khác:

- **Containment tụt:** ta vẫn tốn tiền mô hình cho cuộc hỏng mà không thu được. Đây là biến sống còn ở Trạm 3.
- **Trung tâm quá ít tin nhắn:** hạ tầng 1.200.000đ/tháng là cố định, nên dưới 1.804 cuộc/tháng thì biên rơi dưới 60% (tab `price`, G21). Không nhận trung tâm dưới 1.804 cuộc/tháng trong 90 ngày đầu.

**Khi tranh chấp:** hóa đơn kèm danh sách hội thoại đã tính; trung tâm gạch cuộc nào không đúng định nghĩa, trả lời sai hoặc phụ huynh bỏ dở vì chưa được giải đáp trong 7 ngày thì cuộc đó không tính tiền.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid. Xem lại khi muốn nhận trung tâm dưới 1.804 cuộc/tháng; khi đó phần nền phải mua được hạ tầng và kết nối Zalo OA, fanpage.
