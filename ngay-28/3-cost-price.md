# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821đ | cost, B40 |
| Giá sàn (3 ×) | 5.462đ | price, B23 (mỗi job), bằng B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 12.600.000đ/tháng, tức 6.000đ mỗi job | price, B29 (một tháng) và B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.500đ | price, B6 |
| Biên lãi gộp | 66,9% | price, B21 |
| Ngưỡng sống còn | 57,9% | price, B34 |
| Eval hiện tại | 70% | price, B33 |

**Vì sao 5.500đ?** Hành lang giá chỉ rộng 538đ (5.462–6.000đ). 5.500đ là mức tròn trăm đầu tiên trên sàn. Chọn sát sàn vì khách còn phải bỏ 5.400.000đ công cho ca chuyển: ở 5.500đ họ tốn tổng 16.950.000đ, rẻ hơn 18.000.000đ; ở 6.000đ thì tổng đúng bằng 18.000.000đ, không còn lý do đổi.

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274đ | cost, B39 |

Bốn lớp một tháng: API 2.012.400đ, retry 160.992đ, hạ tầng 1.200.000đ, HITL (QA nội bộ) 450.000đ. Chia nhầm cho job thử thì chi phí trông thấp hơn thật 30%.

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Tư vấn viên của trung tâm xử lý 900 ca chuyển vì họ nắm lớp và là người chốt đăng ký, nên chi phí của ta chỉ có QA nội bộ 450.000đ/tháng.

Nếu chọn B, ta gánh thêm 5.400.000đ/tháng: tổng chi phí lên 9.223.392đ, giá sàn lên 13.176đ, gấp đôi giá trần 6.000đ, còn biên ở giá 5.500đ chỉ còn 20,1%. Tức là ở giá neo theo lương, dịch vụ trọn gói không có mức giá nào vừa sàn vừa trần.

## Giá trần: chọn cách nào

- Lý do chọn: Theo nhân công ra 9,0–12,6 triệu/tháng, theo giá trị ra 32,4–81,0 triệu/tháng, hai mức cao chênh 6,4 lần. Chọn nhân công vì chủ trung tâm tự kiểm bằng bảng lương trong một phút, còn 324 triệu học phí từ lịch học thử thì chưa chứng minh được là nhờ trợ lý.

## Ngưỡng sống còn

- Một câu: Containment phải ≥ 57,9% để biên lãi gộp đạt 60% ở giá 5.500đ; eval hiện tại 70%, dư 12,1 điểm, nên chưa phải đổi giá hay biến thể, nhưng dừng ký khách mới nếu containment xuống dưới 65%.

Phép giải (biến thể A, chi phí không đổi theo containment `c`):

```
(5.500 × 3.000 × c − 3.823.392) ÷ (5.500 × 3.000 × c) = 60%
c = 3.823.392 ÷ (5.500 × 3.000 × 40%) = 57,9%
```

| Containment | 50% | 60% | 70% | 80% | 90% |
|---|---|---|---|---|---|
| Biên lãi gộp | 53,7% | 61,4% | 66,9% | 71,0% | 74,3% |

**Hai số cần canh khác:**

- Giá mô hình hoặc số token gấp đôi thì biên còn 48,1%, dưới mức nguy hiểm 50%. Vì vậy mỗi tháng đối chiếu hóa đơn API với số hội thoại.
- 70% là số đo chung của đề, chưa đo theo định nghĩa "24 giờ không hỏi lại". Định nghĩa này chặt hơn nên số thật có thể thấp hơn; phải đo lại trước khi ký khách đầu tiên.
