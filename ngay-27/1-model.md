# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Khách hàng cá nhân tự cài đặt ứng dụng Keeply trên kho ứng dụng và tự thanh toán gói tháng 99.000đ/tháng bằng tài khoản cá nhân (sau khi dùng gói miễn phí 3 cuộc họp/tháng).
- Ai dùng: Chính cá nhân đã cài đặt và trả tiền trực tiếp mở ứng dụng hằng tuần để ghi âm cuộc họp và tạo biên bản; người trả tiền và người dùng cuối là cùng một người.
- Chạm người dùng cuối: Không có trung gian phân phối hay đối tác chia doanh thu; Keeply sở hữu trực tiếp ứng dụng, tài khoản, sự kiện hành vi, dữ liệu sử dụng và thương hiệu trước mặt người dùng cá nhân.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ từng khách hàng cá nhân tự trả 99.000đ/tháng, người dùng thật hằng tuần chính là cá nhân trả tiền đó, và chúng tôi chạm trực tiếp người dùng cuối qua ứng dụng Keeply mà không qua bên trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Số đăng ký mới theo đợt tuần | Đo được hôm nay | Bảng sự kiện tạo tài khoản của ứng dụng và báo cáo chiến dịch quảng cáo |
| Tỷ lệ kích hoạt ngày đầu (D1 Activation) | Đo được hôm nay | Bảng sự kiện ứng dụng (ghép sự kiện đăng ký và sự kiện hoàn thành biên bản đầu tiên trong 24 giờ) |
| Đường giữ chân theo đợt tuần (W1–W7 Retention) | Đo được hôm nay | Bảng sự kiện ứng dụng gom nhóm theo tuần đăng ký và sự kiện ghi xong biên bản thật |
| Tỷ lệ chuyển đổi dùng thử → trả tiền (Trial-to-Paid) | Đo được hôm nay | Đối chiếu bảng tài khoản đăng ký mới trên ứng dụng với cổng thanh toán (App Store / Google Play / Stripe) |
| CAC quảng cáo mỗi người trả tiền | Đo được hôm nay | Khối 1 (420.000đ/người trả tiền) và báo cáo chi tiêu quảng cáo chia số khách trả tiền mới |
| Tổng chi phí AI quy đổi tháng trên mỗi người trả tiền (gồm gánh gói miễn phí) | Đo được hôm nay | Hóa đơn nhà cung cấp mô hình AI (STT + LLM) cộng dữ liệu Khối 1 chia tổng người trả tiền cuối kỳ |
| Chi phí AI nhóm top 10% người trả tiền dùng nặng nhất | Chưa đo được, làm được trong 2 tuần | Cần gắn user_id vào log gọi API STT/LLM để cộng dồn chi phí theo từng tài khoản trả tiền và tách phân vị p90 hằng tuần |
| Tỷ lệ rời bỏ tháng khách trả tiền (Monthly Paid Churn) | Chưa đo được, làm được trong 2 tuần | Cần xuất sự kiện hủy gói và gia hạn từ cổng thanh toán sau khi hoàn thành đủ chu kỳ gia hạn 30 ngày đầu |
| Tỷ lệ biên bản AI bị người dùng chỉnh sửa tay quá 50% vì sai ý | Chưa biết cách đo | Chưa có cơ chế lưu bản nháp gốc so với bản xuất cuối mà vẫn đảm bảo quyền riêng tư nội dung cuộc họp |
| Hệ số lan truyền tự nhiên (K-factor) từ chia sẻ biên bản | Chưa biết cách đo | Người dùng thường sao chép văn bản gửi qua Zalo/email ngoài ứng dụng nên chưa gán được lượt cài mới về người chia sẻ |
