# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Tỷ lệ giữ chân tuần 4 theo đợt (W4 Retention) · hiện 20% (Đợt 3) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Tỷ lệ giữ chân tuần 4 theo đợt (W4 Retention) | 20% (Đợt 3; Đợt 1: 37%, Đợt 2: 34%; W6 Đợt 3: 13%) | ≥ 30% / 21,1%–<30% / < 21,1% | NGÀNH | G1 | ĐỎ |
| BÁO SỚM | L2 | Tỷ lệ kích hoạt ngày đầu (D1 Activation) | 34% (4.080 ÷ 12.000 · chu kỳ 1, chưa đủ 2 chu kỳ) | chưa có mốc | TỰ ĐO | O1, L1 | XÁM |
| VẬN HÀNH | O1 | Tỷ lệ chuyển đổi dùng thử → trả tiền | 5,1% (Khối 2; 610 ÷ 12.000 ≈ 5,08%) | ≥ 11,9% / 6,5%–<11,9% / < 6,5% | TỰ TÍNH | G2 | ĐỎ |
| VẬN HÀNH | O2 | Tổng chi phí AI quy đổi tháng / người trả tiền | 64.885đ ((610×28.000 + 9.000×2.500) ÷ 610) | ≤ 29.000đ / 29.000đ–46.500đ / > 46.500đ | TỰ TÍNH | G2 | ĐỎ |
| VẬN HÀNH | O3 | Chi phí AI top 10% người trả tiền dùng nặng | Chưa tách tháng 1 ở Khối 2 (nền Khối 1: 85.000đ) | ≤ 69.300đ / 69.300đ–85.000đ / > 85.000đ | TỰ TÍNH | O2, G2 | XÁM |
| KẾT QUẢ | G1 | Tỷ lệ rời bỏ tháng khách trả tiền | Chưa có số (Khối 2 chưa tách log hủy gói tháng) | ≤ 5,6% / 5,6%–8,5% / > 8,5% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC (CAC Payback) | 12,3 tháng (420.000 ÷ (99.000 − 64.885)) | ≤ 6,0 / 6,0–8,0 / > 8,0 tháng | TỰ TÍNH | — | ĐỎ |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 < 21,1% TRONG 2 đợt tuần liên tiếp VÀ mỗi đợt ≥ 500 đăng ký mới THÌ tạm dừng quảng cáo kênh đợt đỏ và phỏng vấn 15 người rời bỏ trong 5 ngày KHÔNG THÌ không đổ thêm quảng cáo và không thêm tính năng mới.
2. ⏹ NẾU O2 > 46.500đ/tháng TRONG 2 tuần liên tiếp VÀ có ≥ 300 người trả tiền THÌ cắt gói miễn phí xuống 3 cuộc họp trọn đời (15 phút/cuộc) và chuyển sang mô hình AI rẻ hơn KHÔNG THÌ không đổ thêm quảng cáo kéo người miễn phí và không mở rộng hạn mức miễn phí.
3. ⏹ NẾU O1 < 6,5% TRONG 4 tuần liên tiếp VÀ có ≥ 2.000 đăng ký mới THÌ đóng băng mở rộng quảng cáo mới, đặt tường trả phí sau biên bản thứ 2 và thử gói năm giảm 20% KHÔNG THÌ không giảm giá gói tháng dưới 99.000đ và không kéo dài dùng thử miễn phí.
4. NẾU O3 > 85.000đ/tháng TRONG 2 tuần liên tiếp VÀ nhóm top 10% có ≥ 50 người trả tiền THÌ tách gói Pro 99.000đ trần 30 giờ/tháng và mở gói Power 249.000đ/tháng KHÔNG THÌ không giữ gói không giới hạn ở mức 99.000đ và không giảm chất lượng AI toàn bộ người dùng.
5. NẾU G1 > 8,5% TRONG 2 chu kỳ tháng liên tiếp VÀ có ≥ 300 người đến kỳ gia hạn THÌ gọi 20 khách vừa hủy trong 7 ngày, gắn khảo sát 1 câu khi hủy và sửa 2 lỗi lớn nhất KHÔNG THÌ không ẩn nút hủy gói và không tặng mã giảm giá đại trà.

- GUARDRAIL: Khi đẩy O1 hoặc cắt hạn mức miễn phí theo Luật 2–3 để kéo O2 xuống, L1 của nhóm trả tiền không được tụt dưới 25% và tỷ lệ khiếu nại lỗi biên bản không được vượt 3% tổng số biên bản; vượt thì hoàn tác.
- LUẬT CHẠY ĐẦU TIÊN: Luật 2, vì trong Khối 2 tổng chi phí AI phân bổ mỗi người trả tiền là 64.885đ/tháng trên 610 người trả tiền (≥ 300), vượt ngưỡng đỏ 46.500đ/tháng ngay từ 2 tuần đầu; trong khi Luật 1 của L1 mới đỏ 1 đợt (Đợt 3 = 20%, Đợt 2 vẫn 34%) nên chưa đủ khung 2 đợt liên tiếp, còn Luật 3 cần đủ 4 tuần.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Giữ chân tuần 4 theo đợt (W4 Retention · Đợt 4) | ≥ 30% (và hoàn tất ≥ 15 phỏng vấn người rời bỏ Đợt 3) | File CSV báo cáo cohort W4 xuất từ hệ thống sự kiện app và bảng tổng hợp 15 bản ghi phỏng vấn | FIX: dừng hẳn kênh quảng cáo kéo Đợt 3 và sửa luồng onboarding theo 2 nguyên nhân rời bỏ lớn nhất trong 14 ngày |
| Ngày 60 | O2 · Tổng chi phí AI quy đổi tháng / người trả tiền | ≤ 46.500đ/tháng | Hóa đơn nhà cung cấp AI (STT + LLM) tháng 2 đối chiếu báo cáo số người trả tiền từ cổng thanh toán | PIVOT: bỏ hẳn gói miễn phí định kỳ, chuyển sang dùng thử 7 ngày yêu cầu thẻ và áp trần giờ cho gói Pro |
| Ngày 90 | G2 · Thời gian hoàn vốn CAC (CAC Payback) | ≤ 6,0 tháng (trên ≥ 1.000 người trả tiền) | Báo cáo tài chính quản trị quý 1 (P&L) gồm chi phí quảng cáo thực chi, doanh thu thuần và hóa đơn AI có đối soát | KILL: dừng tăng trưởng B2C tự phục vụ bằng quảng cáo trả phí và chuyển đội ngũ sang bán B2B theo doanh nghiệp |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 (Ngày 90) thời gian hoàn vốn CAC (G2) vẫn > 8,0 tháng hoặc tỷ lệ giữ chân tuần 4 (L1) của 2 đợt liên tiếp vẫn < 21,1%, dừng toàn bộ ngân sách tăng trưởng B2C và đóng gói tự phục vụ cá nhân để chuyển sang B2B.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Tỷ lệ kích hoạt ngày đầu (D1 Activation) | Đã ghi nhận chu kỳ 1 là 34%; cần đo thêm 1 chu kỳ nữa (2 tuần) với bộ lọc loại trừ file mẫu để đủ 2 chu kỳ chốt mốc TỰ ĐO | 28/12/2026 |
| O3 · Chi phí AI nhóm top 10% người trả tiền dùng nặng | Gắn user_id vào log gọi API STT/LLM để cộng dồn chi phí phút ghi âm và token theo từng tài khoản trả tiền, tách p90 hằng tuần | 28/12/2026 |
| G1 · Tỷ lệ rời bỏ tháng khách trả tiền (Monthly Paid Churn) | Xuất bảng sự kiện gia hạn và hủy gói từ cổng thanh toán sau khi nhóm khách trả tiền tháng đầu hoàn thành đủ chu kỳ 30 ngày | 14/01/2027 |
