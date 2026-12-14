# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 (Tỷ lệ giữ chân tuần 4 theo đợt) < 21,1%
- TRONG: 2 đợt tuần liên tiếp
- VÀ: mỗi đợt có ≥ 500 tài khoản đăng ký mới
- THÌ: Tạm dừng toàn bộ chiến dịch quảng cáo trả phí mang về nhóm đợt đó từ sáng thứ Hai và phỏng vấn trực tiếp 15 người rời bỏ trong 5 ngày để khoanh vùng kênh kéo sai khách hay lỗi chất lượng biên bản.
- KHÔNG THÌ: Không đổ thêm ngân sách quảng cáo để bù tăng trưởng và không xây thêm tính năng mới trước khi xác định rõ nguyên nhân tụt giữ chân.

## Luật 2 · O2 ⏹
- NẾU: O2 (Tổng chi phí AI quy đổi tháng trên mỗi người trả tiền) > 46.500đ/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: có ≥ 300 người trả tiền đang hoạt động
- THÌ: Cắt hạn mức gói miễn phí từ 3 cuộc họp/tháng xuống tối đa 3 cuộc họp trọn đời (giới hạn 15 phút/cuộc) và chuyển gói miễn phí sang mô hình AI chi phí thấp hơn ngay tuần tới.
- KHÔNG THÌ: Không đổ thêm ngân sách quảng cáo kéo đăng ký miễn phí mới và không mở rộng hạn mức miễn phí cho đến khi O2 giảm xuống ≤ 46.500đ/tháng.

## Luật 3 · O1 ⏹
- NẾU: O1 (Tỷ lệ chuyển đổi dùng thử → trả tiền) < 6,5%
- TRONG: 4 tuần liên tiếp
- VÀ: có ≥ 2.000 tài khoản đăng ký mới trong kỳ
- THÌ: Đóng băng mở rộng ngân sách quảng cáo mới, đặt tường trả phí ngay sau biên bản thứ 2 hoàn chỉnh và chạy thử nghiệm A/B gói năm giảm 20% trong 2 tuần tới.
- KHÔNG THÌ: Không giảm giá gói tháng xuống dưới 99.000đ và không kéo dài thời gian dùng thử miễn phí vì sẽ làm xấu thêm biên gộp AI.

## Luật 4 · O3
- NẾU: O3 (Chi phí AI nhóm top 10% người trả tiền dùng nặng nhất) > 85.000đ/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: nhóm top 10% có ≥ 50 tài khoản trả tiền
- THÌ: Tách gói Pro 99.000đ/tháng giới hạn 30 giờ ghi âm/tháng và ra gói Power 249.000đ/tháng (hoặc mua thêm gói giờ) cho khách vượt trần ngay chu kỳ gia hạn kế tiếp.
- KHÔNG THÌ: Không duy trì gói không giới hạn giờ họp ở mức 99.000đ và không âm thầm giảm chất lượng mô hình AI của toàn bộ người dùng để bù chi phí cho nhóm dùng nặng.

## Luật 5 · G1
- NẾU: G1 (Tỷ lệ rời bỏ tháng khách trả tiền) > 8,5%
- TRONG: 2 chu kỳ gia hạn tháng liên tiếp
- VÀ: có ≥ 300 người trả tiền đến kỳ gia hạn mỗi tháng
- THÌ: Gọi điện trực tiếp cho 20 khách vừa hủy gói trong 7 ngày, gắn khảo sát 1 câu bắt buộc tại màn hình hủy và sửa 2 lỗi lớn nhất trong tuần kế tiếp.
- KHÔNG THÌ: Không ẩn nút hủy gói để làm đẹp số liệu và không tung mã giảm giá đại trà cho khách chưa phản hồi lý do rời đi.

## Guardrail

- Khi đẩy O1 (chuyển đổi dùng thử → trả tiền) hoặc cắt hạn mức gói miễn phí theo Luật 2 và Luật 3 để kéo O2 xuống, L1 (W4 Retention) của nhóm trả tiền không được tụt dưới 25% và tỷ lệ khiếu nại lỗi biên bản không được vượt 3% tổng số biên bản; vượt mức này thì thay đổi đó không tính là thắng và phải hoàn tác.
