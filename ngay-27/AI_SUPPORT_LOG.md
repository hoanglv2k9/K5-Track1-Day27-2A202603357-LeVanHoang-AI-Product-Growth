# Nhật ký hỗ trợ AI

Công cụ: Claude Code. Tôi chọn bài A và giao AI làm bản nháp của cả 5 trạm, nên mức dùng AI ở bài này rất cao.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài | AI đề xuất A, tôi quyết | Chọn A vì ngưỡng suy được từ Khối 1 |
| Chốt mô hình, chọn 7 chỉ số, viết thẻ đèn | AI viết nháp | AI chạy `kiem_nop_bai.py` để soát hình thức |
| Ngưỡng TỰ TÍNH (L1, O2, O3, G1, G2) | AI suy từ Khối 1 | AI tính lại các mức chính bằng Python |
| Ngưỡng NGÀNH của O1 | AI tìm | AI mở trang gốc của RevenueCat, thấy đúng 2,1% (trung vị) và 4,5% (nhóm 25% đầu). Chưa đối chiếu với deck |
| Luật, guardrail, cổng, tô màu | AI viết nháp | AI so từng số Khối 2 với ngưỡng đã commit, ngưỡng không đổi sau khi tô |

## Phương án bị loại

Do AI tự loại khi soạn nháp:

- Đặt sẵn mốc cho L2: loại vì không suy được từ Khối 1 và không có số ngành cùng định nghĩa, để TỰ ĐO.
- Dùng 85.000đ của Khối 1 để tô màu O2: loại vì đó là giả định đầu vào, không phải số đo tháng đầu, để XÁM.
- Cho Luật 3 chạy ngay vì O3 đã vượt 29.000đ: loại vì mới có một lần đo, chưa đủ 4 tuần.

## Điều cần khai

- AI đã đọc nhầm Khối 2 khi đọc gộp thư mục `docs/`, **trước** khi đặt ngưỡng. Vì vậy thứ tự commit là đúng, nhưng ngưỡng không hoàn toàn "mù" với số tháng đầu. Các mức TỰ TÍNH suy từ Khối 1 và mức của O1 lấy từ RevenueCat, ai cũng tính hoặc tra lại được.
- Mức của cổng ngày 60 (47.000đ) đặt sau khi thấy Khối 2, vì nó tính từ số hiện tại.
