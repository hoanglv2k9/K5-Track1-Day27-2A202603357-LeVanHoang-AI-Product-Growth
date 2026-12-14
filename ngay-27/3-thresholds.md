# Trạm 3 · Ngưỡng

Số đầu vào lấy từ Khối 1, bài A: giá 99.000đ/tháng · chi phí AI 28.000đ mỗi người trả tiền, 85.000đ ở nhóm 10% nặng nhất, 2.500đ mỗi người miễn phí · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3 và hoàn vốn ≤ 6 tháng.

Quy ước chung cho ngưỡng TỰ TÍNH: **XANH** là đạt mục tiêu công ty. **ĐỎ** là mỗi khách mang về đang lỗ. **VÀNG** là chưa lỗ nhưng trượt mục tiêu, nên luật vẫn có thể chạy từ mức vàng khi việc cần làm nhỏ và đảo ngược được.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Độ rơi mỗi tuần sau W4 | ≤ 1,3%/tuần | trên 1,3% đến 4,2%/tuần | > 4,2%/tuần | TỰ TÍNH: xem phép tính L1 | Đây là G1 quy ra tuần: rơi nhanh hơn 4,2% mà kéo dài thì khách đi trước khi trả lại CAC. |
| L2 | Kích hoạt ngày đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ 4 tuần từ 15/12/2026, dự kiến có mốc ngày 09/02/2027 | Khối 1 không cho phép suy ra mức này và chưa tìm được số ngành cùng định nghĩa, nên đo trước thay vì đoán. |
| O1 | Đăng ký → trả tiền (35 ngày) | ≥ 4,5% | từ 2,1% đến dưới 4,5% | < 2,1% | NGÀNH: RevenueCat State of Subscription Apps 2026, tải app → trả tiền ngày 35, app freemium · kiểm tra 14/12/2026 | Keeply có gói miễn phí nên so với freemium: 2,1% là trung vị, dưới đó là kém nửa thị trường; 4,5% là mốc nhóm 25% đầu. |
| O2 | Chi phí AI nhóm 10% nặng nhất | ≤ 95.000đ/người/tháng | trên 95.000đ đến 99.000đ/người/tháng | > 99.000đ/người/tháng | TỰ TÍNH: xem phép tính O2 | Quá 95.000đ thì chi phí bình quân phá mục tiêu hoàn vốn; quá 99.000đ thì chi phí AI cao hơn giá bán. |
| O3 | Tổng chi phí AI trên mỗi người trả tiền | ≤ 29.000đ/người/tháng | trên 29.000đ đến 75.333đ/người/tháng | > 75.333đ/người/tháng | TỰ TÍNH: xem phép tính O3 | 29.000đ là mức cao nhất còn hoàn vốn trong 6 tháng; trên 75.333đ thì khách ở lâu đúng mục tiêu cũng không trả lại nổi CAC. |
| G1 | Rời bỏ hằng tháng của người trả tiền | ≤ 5,6%/tháng | trên 5,6% đến 16,9%/tháng | > 16,9%/tháng | TỰ TÍNH: xem phép tính G1 | 5,6% tương ứng LTV/CAC = 3; trên 16,9% thì LTV/CAC dưới 1, mỗi khách mua bằng quảng cáo đều lỗ. |
| G2 | Thời gian hoàn vốn CAC | ≤ 6 tháng | trên 6 đến 17,7 tháng | > 17,7 tháng | TỰ TÍNH: xem phép tính G2 | 6 tháng là mục tiêu công ty; 17,7 tháng là thời gian khách ở lại khi đạt mục tiêu, lâu hơn thì khách đi trước khi hoàn vốn. |

Nguồn số ngành của O1: https://www.revenuecat.com/state-of-subscription-apps-2026/ (mục "Day 35 download-to-paid freemium vs. hard paywall"). Báo cáo tính từ lượt tải, Keeply tính từ lượt đăng ký. Đăng ký ít hơn lượt tải nên tỷ lệ của Keeply trông đẹp hơn một chút khi so với mốc này.

## Phép tính TỰ TÍNH

### G1

- Lãi gộp mỗi người trả tiền = 99.000 − 28.000 = 71.000đ/tháng
- LTV/CAC ≥ 3 cần LTV = 3 × 420.000 = 1.260.000đ
- Thời gian ở lại tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75 tháng
- Xanh: rời bỏ tối đa = 1 ÷ 17,75 ≈ 5,6%/tháng
- Đỏ: LTV/CAC = 1 khi khách ở lại 420.000 ÷ 71.000 ≈ 5,92 tháng, rời bỏ = 1 ÷ 5,92 ≈ 16,9%/tháng

### L1

- Đổi rời bỏ tháng của G1 ra tuần, một tháng = 52 ÷ 12 ≈ 4,33 tuần
- Xanh: 1 − (1 − 0,0563)^(1 ÷ 4,33) ≈ 1,3%/tuần
- Đỏ: 1 − (1 − 0,169)^(1 ÷ 4,33) ≈ 4,2%/tuần
- Giới hạn: L1 đo mọi người dùng, G1 chỉ đo người trả tiền. Người miễn phí thường rời nhanh hơn, nên L1 là tín hiệu thay thế; sau 2 chu kỳ có số G1 phải kiểm lại L1 có đi trước G1 thật không

### O2

- Phần chi phí của 90% người còn lại trong mức bình quân = 28.000 − 10% × 85.000 = 19.500đ
- Trần chi phí bình quân để hoàn vốn 6 tháng = 99.000 − 420.000 ÷ 6 = 29.000đ
- Xanh: nhóm nặng tối đa = (29.000 − 19.500) ÷ 10% = 95.000đ/người/tháng
- Đỏ: chi phí AI vượt giá bán, 99.000 − 99.000 = 0đ lãi gộp
- Kiểm nhanh: nhóm này dùng gấp ba thì chi phí = 85.000 × 3 = 255.000đ, đèn đỏ ngay trong tuần
- Ngưỡng này xét riêng người trả tiền; phần người miễn phí do O3 bắt

### O3

- Xanh: 99.000 − 420.000 ÷ 6 = 99.000 − 70.000 = 29.000đ/người/tháng
- Đỏ: khách ở lại đúng 17,75 tháng thì cần lãi gộp 420.000 ÷ 17,75 ≈ 23.667đ/tháng, vậy chi phí AI tối đa = 99.000 − 23.667 = 75.333đ/người/tháng
- Biên an toàn rất mỏng: 29.000 − 28.000 = 1.000đ, chưa đủ nuôi một người miễn phí (2.500đ)

### G2

- Xanh: mục tiêu công ty trong Khối 1, 420.000 ÷ 70.000 = 6 tháng
- Đỏ: thời gian khách ở lại khi đạt mục tiêu = 1.260.000 ÷ 71.000 ≈ 17,7 tháng

## Giới hạn đã biết

Thêm sau khi tô màu. Không đổi số nào ở bảng trên.

- **G1 và L1 có thể lỏng.** Hai ngưỡng này dùng chi phí AI 28.000đ của người trả tiền. Nếu tính cả người miễn phí như O3 (≈ 64.885đ), lãi gộp mỗi người trả tiền còn 34.115đ: G1 xanh ≤ 2,7%, đỏ > 8,1%/tháng; L1 xanh ≤ 0,6%, đỏ > 1,9%/tuần. Theo mức này Đợt 1 (2,7%) và Đợt 2 (3,0%) cũng đỏ. Giữ số đã commit để không sửa ngưỡng sau khi thấy số; đưa ra họp cổng ngày 30.
- **L1 là chỉ số thay thế.** L1 đo mọi người dùng của một đợt, còn G1 chỉ đo người trả tiền.
- **Độ trễ ở cột `predicts` là giả thuyết.** Chưa có dữ liệu chứng minh; kiểm lại khi có hai số G1 (01/03/2027).
- **Đối chiếu ngành, không dùng làm ngưỡng.** RevenueCat State of Subscription Apps 2026 (kiểm tra 14/12/2026): app AI gói tháng còn 6,1% người đăng ký sau 12 tháng, xấp xỉ rời bỏ 20,8%/tháng nếu coi là đều, tệ hơn mức đỏ của G1. Ngưỡng G1 là mục tiêu suy từ CAC 420.000đ, không phải mức điển hình của ngành.
- **O1 nhạy với nhóm so sánh.** Riêng nhóm Business (gộp cả app bắt trả tiền trước) có nhóm 25% đầu từ 5,0%; so với mốc đó thì 5,1% chỉ vừa qua.
