# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chốt mô hình B2C và kiểm kê bộ chỉ số (Trạm 1) | Bạn chốt mô hình, AI phản biện bảng đo được / chưa đo được | Đối chiếu lại theo thực tế hôm nay của Keeply; giữ nguyên 2 chỉ số chưa biết cách đo (chỉnh sửa biên bản > 50%, K-factor) thay vì giả định đo được. |
| Chọn 7 chỉ số và viết định nghĩa thẻ đèn (Trạm 2) | Bạn chọn khung, AI soi định nghĩa lỏng và gợi ý thêm chỉ số | Từ chối gợi ý thêm NPS và DAU của AI vì NPS không viết được cột predicts trễ bao lâu còn DAU lệch nhịp họp hằng tuần; giữ lại gợi ý bổ sung cột loại trừ bản ghi < 5 phút. |
| Suy ngưỡng TỰ TÍNH từ Khối 1 cho G1, O1, O2, O3, G2 (Trạm 3) | Bạn lập công thức, AI kiểm chéo số học | Tự bấm máy tính lại toàn bộ: loại bỏ phương án tính LTV theo doanh thu 99.000đ (ra churn 7,9%) và chốt đúng lãi gộp 71.000đ (ra churn ≤ 5,6%); kiểm lại O2 = 99.000 − 420.000÷6 = 29.000đ; từ chối gợi ý bịa benchmark D1 Activation và chuyển L2 sang TỰ ĐO. |
| Red-team 5 luật xử lý và viết Guardrail (Trạm 4) | Bạn viết 5 luật, AI red-team false positive và tính khả thi | Nhận góp ý bổ sung cỡ mẫu tối thiểu (≥ 500 đăng ký/đợt cho Luật 1, ≥ 300 người trả tiền cho Luật 2) để tránh báo động giả; từ chối gợi ý pivot ngay khi L1 đỏ 1 đợt vì hành động quá lớn và chưa đủ xu hướng 2 đợt. |
| Tô màu dashboard theo Khối 2 và rà soát cổng 90 ngày (Trạm 5) | Bạn tính số Khối 2 và tô màu, AI rà soát nhất quán giữa các file | Tự bấm máy lại chi phí AI phân bổ (610×28.000 + 9.000×2.500)÷610 ≈ 64.885đ và payback 420.000÷(99.000−64.885) ≈ 12,3 tháng; giữ nguyên ngưỡng đã commit ở Trạm 3 và chỉ ra Luật 2 chạy trước Luật 1. |
