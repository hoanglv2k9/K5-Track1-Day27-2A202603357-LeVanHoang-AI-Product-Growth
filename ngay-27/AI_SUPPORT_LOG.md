# Nhật ký hỗ trợ AI

Công cụ: Claude Code, ngày 14/12/2026. Claude Opus 5.5 soạn bản nháp, Claude Sonnet 5.5 rà lại lần hai. Mức dùng AI ở bài này cao: tôi chọn bài và giao AI soạn nháp cả 5 trạm, sau đó tự kiểm và yêu cầu rà lại.

## Ai làm gì

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A (Keeply) | Tôi quyết, sau khi AI nêu hai phương án A và D | A suy được ngưỡng từ Khối 1; D phải tự đặt số tháng đầu |
| Nháp mô hình, 7 chỉ số, thẻ đèn, ngưỡng, luật, cổng, tô màu | AI, theo yêu cầu "làm luôn" của tôi | AI chạy `scripts/kiem_nop_bai.py` (chỉ kiểm hình thức) |
| Phép tính TỰ TÍNH (G1, L1, O2, O3, G2) | AI tính, tôi kiểm | Tôi bấm máy lại; AI tính lại bằng Python |
| Bộ chỉ số B2C và benchmark | AI soạn khi chưa có deck, tôi đối chiếu | Tôi so với deck Day 27 |
| Số ngành cho O1 | AI tìm | AI mở trang RevenueCat: app freemium trung vị 2,1%, nhóm 25% đầu 4,5% |
| Đọc lại bài | Tôi | Đọc lại nội dung AI soạn trước khi nộp |
| Rà lại lần hai | Tôi yêu cầu, AI làm | AI tính lại số, so ngưỡng giữa 3 file, tải lại trang RevenueCat |

## Lỗi tìm thấy khi rà lại lần hai, đã sửa

AI vừa soạn vừa rà nên đợt này không phải phản biện độc lập.

| Lỗi | AI hay bạn phát hiện? | Sửa thế nào |
|---|---|---|
| Cổng ngày 30 đo L1 của đợt tự nhiên, không thể có số trước ngày 30 (cần đủ W6 và phải lưu nguồn khách) | AI | Đổi sang O2, có hai lần đo trước 13/01/2027 |
| Ngày có số của O2 và của L1 theo nguồn ghi sớm hơn thực tế | AI | Sửa thành 04/01/2027 và 08/02/2027 |
| Cổng ngày 90 ghi KILL cho việc tắt quảng cáo, lệch với KILL CRITERIA (dừng bán gói) | AI | Đổi thành PIVOT, giữ KILL cho mức trên 16,9% |
| Luật 1 không có cỡ mẫu dù đề không cho cỡ Đợt 3 | AI | Thêm VÀ đợt có ít nhất 300 người, xác nhận số thật trước khi bấm dừng |
| Ngưỡng G1 và L1 chưa tính chi phí người miễn phí nên có thể lỏng | AI | Giữ số đã commit, ghi mục "Giới hạn đã biết" ở `3-thresholds.md` |

## Gợi ý bị từ chối hoặc phương án bị loại

- Tôi không làm theo gợi ý commit ngay sau đợt rà lại: để xem `git diff` trước.
- AI tự loại khi soạn: đặt sẵn mốc cho L2 (không suy được từ Khối 1, không có số ngành cùng định nghĩa).
- AI tự loại khi soạn: dùng 85.000đ của Khối 1 để tô màu O2 (đó là bình quân tháng, O2 đo theo tuần).
- AI tự loại khi soạn: cho Luật 3 chạy ngay (mới có một lần đo, chưa đủ 4 tuần).

## Điều cần khai

- AI đã đọc nhầm Khối 2 khi đọc gộp thư mục `docs/`, **trước** khi đặt ngưỡng. Thứ tự commit vẫn đúng, nhưng ngưỡng không hoàn toàn "mù" với số tháng đầu. Các mức TỰ TÍNH suy từ Khối 1 và mức của O1 lấy từ RevenueCat, ai cũng tính hoặc tra lại được.
- Mức của cổng ngày 60 (47.000đ) đặt sau khi thấy Khối 2, vì tính từ số hiện tại.
- Đợt rà lại lần hai sửa cổng, ngày đo, Luật 1 và thêm phần giới hạn **sau** khi tô màu. Không đổi số ngưỡng nào.
