# Trạm 5 · Operating Dashboard

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Độ rơi mỗi tuần của đường giữ chân sau W4 · hiện 19,4%/tuần ở Đợt 3 · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Độ rơi mỗi tuần sau W4 | Đợt 3: 1 − (13 ÷ 20)^(1/2) ≈ 19,4%. Để so: Đợt 1 ≈ 2,7%, Đợt 2 ≈ 3,0% | ≤ 1,3% / đến 4,2% / > 4,2% | TỰ TÍNH | G1 · 4–8 tuần | ĐỎ |
| BÁO SỚM | L2 | Kích hoạt ngày đầu | 4.080 ÷ 12.000 = 34%, chưa có mốc để tô | chưa có mốc | TỰ ĐO | O1 · 2–5 tuần | XÁM |
| VẬN HÀNH | O1 | Đăng ký → trả tiền | 5,1% | ≥ 4,5% / từ 2,1% / < 2,1% | NGÀNH | O3 · 2–4 tuần | XANH |
| VẬN HÀNH | O2 | Chi phí AI nhóm 10% nặng nhất | chưa có số tháng đầu | ≤ 95.000đ / đến 99.000đ / > 99.000đ | TỰ TÍNH | O3 · 1–3 tuần; G2 · 4 tuần | XÁM |
| VẬN HÀNH | O3 | Tổng chi phí AI trên mỗi người trả tiền | 28.000 (Khối 1) + 9.000 × 2.500 ÷ 610 ≈ 64.885đ | ≤ 29.000đ / đến 75.333đ / > 75.333đ | TỰ TÍNH | G2 · 4 tuần | VÀNG |
| KẾT QUẢ | G1 | Rời bỏ hằng tháng của người trả tiền | chưa có số | ≤ 5,6% / đến 16,9% / > 16,9% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC | 420.000 ÷ (99.000 − 64.885) ≈ 12,3 tháng | ≤ 6 / đến 17,7 / > 17,7 tháng | TỰ TÍNH | — | VÀNG |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 > 4,2%/tuần TRONG 2 tuần liên tiếp của cùng một đợt THÌ đóng băng ngân sách nguồn quảng cáo mang đợt đó về, gọi 10 người đã bỏ KHÔNG THÌ không đổ thêm quảng cáo để bù người đã mất.
2. NẾU O2 > 99.000đ TRONG 2 tuần liên tiếp VÀ nhóm ≥ 30 người THÌ giới hạn số phút dùng mô hình đắt của nhóm này KHÔNG THÌ không tăng giá cho tất cả.
3. ⏹ NẾU O3 > 29.000đ TRONG 4 tuần liên tiếp THÌ dừng cấp 3 cuộc họp miễn phí mỗi tháng cho tài khoản mới, đổi thành 3 cuộc dùng một lần KHÔNG THÌ không chạy quảng cáo kéo thêm người miễn phí.
4. ⏹ NẾU G1 > 16,9% TRONG 2 tháng liên tiếp VÀ có ≥ 300 người trả tiền THÌ dừng toàn bộ quảng cáo trả tiền, gọi 20 người vừa huỷ KHÔNG THÌ không tặng tháng miễn phí để giữ số.
5. NẾU O1 < 2,1% TRONG 2 đợt tháng liên tiếp VÀ mỗi đợt ≥ 1.000 đăng ký THÌ chuyển màn hình mời trả tiền lên sau biên bản đầu tiên cho 50% tài khoản mới KHÔNG THÌ không giảm giá dưới 99.000đ.

- GUARDRAIL: Khi cắt chi phí người miễn phí để kéo O3 xuống, O1 không được xuống dưới 4,5%. Khi tăng quảng cáo, L1 của đợt mới không được vượt 4,2%/tuần.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1, vì Đợt 3 (sau chiến dịch quảng cáo lớn) rơi 20% ở W4→W5 (20 xuống 16) và 18,8% ở W5→W6 (16 xuống 13), vượt 4,2% đủ 2 tuần liên tiếp. Luật 3 chưa chạy: O3 đã vượt 29.000đ nhưng mới có một số cuối tháng, chưa đủ 4 tuần.

## Cổng 90 ngày

Ngày 0 là 14/12/2026.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) · học: người đến tự nhiên có ở lại không? | L1 của các đợt đến tự nhiên | ≤ 4,2%/tuần | File giữ chân theo đợt, tách quảng cáo và tự nhiên | FIX: sửa một nguyên nhân bỏ dùng được nhắc nhiều nhất trong 10 cuộc gọi của Luật 1 |
| Ngày 60 (12/02/2027) | O3 | ≤ 47.000đ/người/tháng, tức đi được nửa đường từ 64.885đ về 29.000đ | Hoá đơn nhà cung cấp mô hình và bảng chi phí AI theo loại tài khoản | PIVOT: bỏ gói miễn phí vĩnh viễn, chuyển sang dùng thử 14 ngày |
| Ngày 90 (14/03/2027) | G1 | ≤ 5,6%/tháng | Danh sách gói hiệu lực đầu và cuối tháng từ cổng thanh toán | KILL: đóng hẳn kênh quảng cáo trả tiền, chỉ giữ tăng trưởng tự nhiên |

- KILL CRITERIA: Nếu đến 14/03/2027 G1 vẫn trên 16,9%/tháng trong 2 tháng liên tiếp thì dừng bán gói cá nhân 99.000đ.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Kích hoạt ngày đầu (đã có số, chưa có mốc) | Đo tiếp 2 chu kỳ 4 tuần cùng định nghĩa rồi chốt xanh / vàng / đỏ | 09/02/2027 |
| O2 · Chi phí AI nhóm 10% nặng nhất | Gắn mã người dùng vào log gọi AI, gom theo 7 ngày. Mức 85.000đ ở Khối 1 là giả định đầu vào, không phải số tháng đầu | 28/12/2026 |
| G1 · Rời bỏ hằng tháng của người trả tiền | Danh sách gói hiệu lực đầu và cuối tháng, chờ đủ tháng 1 | 01/02/2027 |
| L1 tách theo nguồn và cỡ từng đợt | Lưu nguồn khách lúc đăng ký. Đề chỉ cho %, nên chưa biết Đợt 3 có bao nhiêu người và bao nhiêu phần đến từ quảng cáo | 28/12/2026 |
