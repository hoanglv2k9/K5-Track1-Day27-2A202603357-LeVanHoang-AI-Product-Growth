# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

## Ba câu hỏi

- Ai trả tiền: Cá nhân tự trả 99.000đ/tháng bằng tiền của mình, không có công ty nào ký hợp đồng.
- Ai dùng: Chính người trả tiền, dùng để ghi biên bản các cuộc họp của họ; người dùng miễn phí cũng tự cài.
- Chạm người dùng cuối: Không có trung gian. Keeply chạm người dùng trực tiếp qua app, thông báo và dữ liệu từng cuộc họp.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến từ cá nhân tự bấm mua gói 99.000đ, người dùng thật cũng chính là người đó, và chúng tôi chạm họ trực tiếp qua app mà không qua doanh nghiệp hay đối tác nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Đóng vai người vận hành Keeply. Nơi lưu số là giả định theo tình huống của đề.

<!-- CẦN HOÀNG LÀM: đối chiếu với slide "Bộ chỉ số B2C" trong deck Day 27 rồi thêm chỉ số còn thiếu. Bảng này lập khi chưa có deck. -->

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Đường giữ chân theo đợt (W0–W7) | Đo được hôm nay | Bảng sự kiện của app: sự kiện "ghi xong biên bản" theo tuần |
| Kích hoạt ngày đầu | Đo được hôm nay | Bảng sự kiện của app, nối với bảng đăng ký |
| Đăng ký → trả tiền | Đo được hôm nay | Bảng đăng ký nối với cổng thanh toán |
| CAC quảng cáo | Đo được hôm nay | Khối 1: 420.000đ; báo cáo tài khoản quảng cáo |
| Chi phí AI mỗi người trả tiền, mỗi người miễn phí | Đo được hôm nay | Khối 1: 28.000đ và 2.500đ; hoá đơn nhà cung cấp mô hình |
| Chi phí AI của nhóm 10% dùng nặng nhất, theo tuần | Chưa đo được, làm được trong 2 tuần | Khối 1 có mức 85.000đ/tháng; cần gắn mã người dùng vào log gọi AI để ra số hằng tuần |
| Giữ chân tách theo nguồn khách | Chưa đo được, làm được trong 2 tuần | Cần lưu nguồn (quảng cáo / tự nhiên) vào hồ sơ lúc đăng ký |
| Rời bỏ hằng tháng của người trả tiền | Chưa đo được, làm được trong 2 tuần | Xuất danh sách gói hiệu lực đầu và cuối tháng từ cổng thanh toán; phải chờ đủ một chu kỳ tháng mới có số đầu tiên |
| LTV và LTV/CAC | Chưa đo được, làm được trong 2 tuần | Dựng được công thức, nhưng phải có rời bỏ hằng tháng trước; từ giờ tới đó chỉ là ước tính |
| Tỷ lệ người mới đến từ giới thiệu | Chưa biết cách đo | Người ta nhắn miệng hoặc gửi biên bản qua chat, app chưa có link giới thiệu nên không truy được nguồn |
