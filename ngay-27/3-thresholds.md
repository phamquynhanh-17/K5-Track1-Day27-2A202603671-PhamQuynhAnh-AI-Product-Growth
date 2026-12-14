# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Tỷ lệ giữ chân tuần 4 theo đợt (W4 Retention) | ≥ 30% | 21,1% đến < 30% | < 21,1% | NGÀNH: RevenueCat State of Subscription Apps (deck Day 27 · trung vị giữ chân tháng 1 là 21,1%) · kiểm tra 14/12/2026 | Trung vị ngành 21,1% là đáy tối thiểu của nhóm app đang chật vật; mức xanh ≥ 30% giúp đường giữ chân có dư địa đi ngang thay vì rơi xuống dưới ngưỡng hòa vốn. |
| L2 | Tỷ lệ kích hoạt ngày đầu (D1 Activation) | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Khối 1 và deck Day 27 không có benchmark riêng cho kích hoạt ghi biên bản họp ngày đầu nên cần đo 2 chu kỳ thực tế để chốt mốc thay vì đoán cảm tính. |
| O1 | Tỷ lệ chuyển đổi dùng thử → trả tiền (Trial-to-Paid) | ≥ 11,9% | 6,5% đến < 11,9% | < 6,5% | TỰ TÍNH: xem phép tính O1 | Dưới 6,5% thì mỗi người trả tiền phải gánh hơn 14,4 người miễn phí (2.500đ AI/người) đẩy hoàn vốn CAC quá 12 tháng; từ 11,9% trở lên giữ hoàn vốn trong 8 tháng. |
| O2 | Tổng chi phí AI quy đổi tháng trên mỗi người trả tiền | ≤ 29.000đ/tháng | > 29.000đ đến 46.500đ/tháng | > 46.500đ/tháng | TỰ TÍNH: xem phép tính O2 | Vượt 29.000đ/tháng thì lãi gộp ròng thấp hơn 70.000đ không đạt mục tiêu hoàn vốn CAC ≤ 6 tháng; vượt 46.500đ/tháng đẩy hoàn vốn quá 8 tháng. |
| O3 | Chi phí AI nhóm top 10% người trả tiền dùng nặng nhất | ≤ 69.300đ/tháng | > 69.300đ đến 85.000đ/tháng | > 85.000đ/tháng | TỰ TÍNH: xem phép tính O3 | Vượt 85.000đ/tháng (mức báo động Khối 1) khiến biên gộp nhóm dùng nặng tụt dưới 14,1% và chỉ cần tăng nhẹ lượng dùng là lỗ trực tiếp trên từng khách. |
| G1 | Tỷ lệ rời bỏ tháng khách trả tiền (Monthly Paid Churn) | ≤ 5,6% | > 5,6% đến 8,5% | > 8,5% | TỰ TÍNH: xem phép tính G1 | Vượt 5,6%/tháng thì LTV/CAC rơi dưới mục tiêu 3 lần của Khối 1; vượt 8,5%/tháng kéo LTV/CAC xuống dưới 2 lần khiến tăng trưởng quảng cáo mất bền vững. |
| G2 | Thời gian hoàn vốn CAC (CAC Payback) | ≤ 6,0 tháng | > 6,0 đến 8,0 tháng | > 8,0 tháng | TỰ TÍNH: xem phép tính G2 | Mục tiêu Khối 1 yêu cầu hoàn vốn CAC ≤ 6 tháng; vượt 8 tháng nghĩa là chậm hơn mục tiêu trên 33% và gây áp lực dòng tiền mạnh khi chạy quảng cáo. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### O1

- Khối 1: Giá gói = `99.000đ/tháng`; chi phí AI người trả tiền = `28.000đ/tháng`; chi phí AI người miễn phí = `2.500đ/tháng`; CAC = `420.000đ`.
- Lãi gộp trực tiếp mỗi người trả tiền = `99.000 − 28.000 = 71.000đ/tháng`.
- Ngưỡng Đỏ (tránh hoàn vốn CAC vượt 12 tháng): Lãi gộp ròng tối thiểu = `420.000 ÷ 12 = 35.000đ/tháng`.
- Ngân sách AI tối đa để gánh người miễn phí = `71.000 − 35.000 = 36.000đ/tháng`; số người miễn phí hoạt động tối đa mỗi người trả tiền gánh được = `36.000 ÷ 2.500 = 14,4 người`.
- Tỷ lệ chuyển đổi tối thiểu (ngưỡng Đỏ) = `1 ÷ (1 + 14,4) = 1 ÷ 15,4 ≈ 6,49%` (chốt Đỏ `< 6,5%`).
- Ngưỡng Xanh (giữ hoàn vốn CAC ≤ 8 tháng): Lãi gộp ròng tối thiểu = `420.000 ÷ 8 = 52.500đ/tháng`; ngân sách AI cho gói miễn phí = `71.000 − 52.500 = 18.500đ/tháng`; tối đa `18.500 ÷ 2.500 = 7,4 người` miễn phí/1 người trả tiền; tỷ lệ chuyển đổi tối thiểu = `1 ÷ (1 + 7,4) = 1 ÷ 8,4 ≈ 11,9%` (chốt Xanh `≥ 11,9%`).

### O2

- Khối 1: Giá gói = `99.000đ/tháng`; CAC = `420.000đ`; mục tiêu hoàn vốn CAC `≤ 6 tháng`.
- Lãi gộp ròng tối thiểu để hoàn vốn trong 6 tháng = `420.000 ÷ 6 = 70.000đ/tháng`.
- Tổng chi phí AI tối đa mỗi người trả tiền (ngưỡng Xanh) = `99.000 − 70.000 = 29.000đ/tháng`.
- Ngưỡng Đỏ (hoàn vốn vượt 8 tháng, lệch trên 33% mục tiêu): Lãi gộp ròng = `420.000 ÷ 8 = 52.500đ/tháng`; Tổng chi phí AI tối đa = `99.000 − 52.500 = 46.500đ/tháng`.

### O3

- Khối 1: Giá gói = `99.000đ/tháng`; chi phí AI top 10% người trả tiền dùng nặng nhất hiện tại = `85.000đ/tháng`.
- Lãi gộp trực tiếp hiện tại của nhóm top 10% = `99.000 − 85.000 = 14.000đ/tháng`; biên gộp = `14.000 ÷ 99.000 ≈ 14,1%`.
- Ngưỡng Xanh (giữ biên gộp nhóm dùng nặng ≥ 30%): Lãi gộp tối thiểu = `99.000 × 0,30 = 29.700đ/tháng`; Chi phí AI tối đa = `99.000 − 29.700 = 69.300đ/tháng`.
- Ngưỡng Đỏ (`> 85.000đ/tháng`): chỉ cần sản lượng dùng tăng thêm `14.000 ÷ 85.000 ≈ 16,5%` là chi phí AI vượt `99.000đ` và lỗ gộp âm trực tiếp trên từng khách.

### G1

- Khối 1: Giá gói = `99.000đ/tháng`; chi phí AI trung bình người trả tiền = `28.000đ/tháng`; CAC = `420.000đ`; mục tiêu `LTV/CAC ≥ 3`.
- Lãi gộp trực tiếp mỗi người trả tiền = `99.000 − 28.000 = 71.000đ/tháng`.
- Để đạt `LTV/CAC ≥ 3`: `LTV tối thiểu = 3 × 420.000 = 1.260.000đ`.
- Số tháng ở lại trung bình tối thiểu = `1.260.000 ÷ 71.000 ≈ 17,75 tháng`; Tỷ lệ rời bỏ tháng tối đa (ngưỡng Xanh) = `1 ÷ 17,75 ≈ 5,63%` (chốt `≤ 5,6%`).
- Ngưỡng Đỏ (`LTV/CAC < 2`): `LTV = 2 × 420.000 = 840.000đ`; số tháng trung bình = `840.000 ÷ 71.000 ≈ 11,83 tháng`; Tỷ lệ rời bỏ tháng = `1 ÷ 11,83 ≈ 8,45%` (chốt `> 8,5%`).

### G2

- Khối 1: CAC = `420.000đ`; giá gói = `99.000đ/tháng`; chi phí AI trung bình trực tiếp = `28.000đ/tháng`; mục tiêu hoàn vốn CAC `≤ 6 tháng`.
- Mức nền khi chưa tính phần gánh gói miễn phí = `420.000 ÷ (99.000 − 28.000) = 420.000 ÷ 71.000 ≈ 5,92 tháng` (chốt ngưỡng Xanh `≤ 6,0 tháng`).
- Ngưỡng Đỏ (vượt mục tiêu trên 33%): `6,0 × 1,33 ≈ 8,0 tháng` (tương ứng lãi gộp ròng tụt xuống dưới `420.000 ÷ 8 = 52.500đ/tháng`).
