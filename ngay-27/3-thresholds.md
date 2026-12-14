# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Thời gian đến giá trị đầu tiên (TTFV) | ≤ 14 ngày | 15–30 ngày | > 30 ngày | NGÀNH: Bộ chỉ số B2B (deck Day 27) · kiểm tra 14/12/2026 | Khách ký hợp đồng năm cần thấy giá trị trong 2 tuần đầu; trễ quá 30 ngày sẽ đội giờ kỹ sư triển khai và làm nhân viên bỏ cuộc trước khi tạo thói quen họp. |
| L2 | Tỷ lệ ghế hoạt động hằng tuần | ≥ 65% | 45%–64% | < 45% | NGÀNH: ICONIQ B2B SaaS & Bộ chỉ số B2B (deck Day 27) · kiểm tra 14/12/2026 | Dưới 45% ghế hoạt động nghĩa là hơn nửa ngân sách bản quyền bị bỏ phí, gần như chắc chắn khiến doanh nghiệp cắt ghế hoặc hủy hợp đồng ở kỳ gia hạn năm 2. |
| O1 | Giờ kỹ sư triển khai mỗi khách | ≤ 16 giờ | 17–24 giờ | > 24 giờ | TỰ TÍNH: xem phép tính O1 | Ở đơn giá 500.000đ/giờ kỹ sư và CAC 35 triệu, chỉ khi triển khai ≤ 16 giờ thì tổng chi phí mới ≤ 43,2 triệu để hoàn vốn kịp 12 tháng trên khách 40 ghế. |
| O2 | Chi phí AI mỗi ghế đang dùng | ≤ 22.000đ/ghế/tháng | 22.001–35.000đ/ghế/tháng | > 35.000đ/ghế/tháng | TỰ TÍNH: xem phép tính O2 | Chi phí AI ≤ 22.000đ/ghế giúp hoàn vốn 47 triệu trong ≤ 12 tháng ở 40 ghế; vượt 35.000đ/ghế sẽ kéo biên lãi gộp xuống dưới 71% và đẩy hoàn vốn quá 14 tháng. |
| O3 | Chu kỳ bán hàng trung bình | ≤ 12 tuần | 13–16 tuần | > 16 tuần | TỰ TÍNH: xem phép tính O3 | Với runway 9 tháng (≈ 39 tuần), chu kỳ bán ≤ 12 tuần mới đủ quay ≥ 3 vòng chốt đơn; vượt 16 tuần chỉ còn dưới 2,4 vòng, không kịp xoay dòng tiền trước khi cạn quỹ. |
| G1 | Thời gian hoàn vốn CAC và triển khai | ≤ 12 tháng | 12,1–15 tháng | > 15 tháng | TỰ TÍNH: xem phép tính G1 | Mục tiêu công ty là hoàn vốn ≤ 12 tháng ngay trong năm hợp đồng đầu; vượt 15 tháng nghĩa là dòng tiền âm kéo dài quá chu kỳ hợp đồng năm trong khi runway chỉ còn 9 tháng. |
| G2 | Tỷ lệ gia hạn hợp đồng năm (GRR) | ≥ 90% | 80%–89% | < 80% | NGÀNH: ICONIQ B2B SaaS & Bộ chỉ số B2B (deck Day 27) · kiểm tra 14/12/2026 | Do thời gian hoàn vốn sát 12–13 tháng, lợi nhuận thật đến từ năm thứ 2; GRR dưới 80% làm hụt hơn 1/5 doanh thu nền mỗi năm và phá vỡ hiệu quả CAC 35 triệu/khách. |

## Phép tính TỰ TÍNH

Nguồn số liệu đầu vào từ **Khối 1 · Bài B (Harbor Docs)**: giá 120.000đ/ghế/tháng (hợp đồng năm), trung bình 40 ghế/khách, chi phí AI 30.000đ/ghế đang dùng/tháng, công triển khai 12.000.000đ (24 giờ kỹ sư), CAC 35.000.000đ/khách, chu kỳ bán 14 tuần, runway 9 tháng, mục tiêu hoàn vốn (CAC + triển khai) ≤ 12 tháng.

### O1

- Đơn giá giờ kỹ sư triển khai = 12.000.000đ ÷ 24 giờ = 500.000đ/giờ.
- Lãi gộp mỗi ghế đang dùng mỗi tháng = 120.000đ − 30.000đ = 90.000đ/ghế/tháng.
- Lãi gộp mỗi khách trung bình (40 ghế) mỗi tháng = 40 × 90.000đ = 3.600.000đ/tháng.
- Tổng lãi gộp trong 12 tháng (mục tiêu hoàn vốn ≤ 12 tháng) = 3.600.000đ × 12 = 43.200.000đ.
- Chi phí triển khai tối đa để (CAC + triển khai) ≤ 43.200.000đ = 43.200.000đ − 35.000.000đ = 8.200.000đ.
- Số giờ kỹ sư tối đa cho mức Xanh = 8.200.000đ ÷ 500.000đ/giờ = 16,4 giờ ≈ 16 giờ (chọn Xanh ≤ 16 giờ).
- Ở mức hiện tại 24 giờ (12 triệu), tổng chi phí = 35.000.000đ + 12.000.000đ = 47.000.000đ → hoàn vốn = 47.000.000đ ÷ 3.600.000đ ≈ 13,06 tháng (Vàng: 17–24 giờ; Đỏ: > 24 giờ vì hoàn vốn vượt xa 13 tháng).

### O2

- Tổng chi phí cần hoàn vốn mỗi khách (CAC + triển khai theo Khối 1) = 35.000.000đ + 12.000.000đ = 47.000.000đ.
- Lãi gộp tối thiểu mỗi khách mỗi tháng để hoàn vốn ≤ 12 tháng = 47.000.000đ ÷ 12 tháng ≈ 3.916.667đ/tháng.
- Lãi gộp tối thiểu trên mỗi ghế (40 ghế/khách) = 3.916.667đ ÷ 40 ghế ≈ 97.917đ/ghế/tháng.
- Chi phí AI tối đa mỗi ghế cho mức Xanh = 120.000đ − 97.917đ = 22.083đ/ghế/tháng ≈ 22.000đ/ghế/tháng (biên lãi gộp ≈ 81,7%).
- Kiểm tra mức Vàng tối đa tại 35.000đ/ghế/tháng: lãi gộp = 40 × (120.000đ − 35.000đ) = 3.400.000đ/tháng → hoàn vốn = 47.000.000đ ÷ 3.400.000đ ≈ 13,82 tháng (gần 14 tháng, biên lãi gộp 70,8%).
- Chọn Xanh ≤ 22.000đ/ghế/tháng, Vàng 22.001–35.000đ/ghế/tháng, Đỏ > 35.000đ/ghế/tháng (khi chi phí AI vượt 35.000đ/ghế thì hoàn vốn vượt 14 tháng).

### O3

- Thời gian tiền còn đủ chạy (runway) theo Khối 1 = 9 tháng × 4,33 tuần/tháng ≈ 39 tuần.
- Để đội bán hàng quay được ít nhất 3 chu kỳ bán trọn vẹn trước khi cạn runway = 39 tuần ÷ 3 = 13 tuần (chọn Xanh ≤ 12 tuần để quay được 39 ÷ 12 = 3,25 chu kỳ).
- Với chu kỳ hiện tại 14 tuần (Khối 1), số vòng quay trong runway = 39 ÷ 14 ≈ 2,79 chu kỳ (nằm ở mức Vàng: 13–16 tuần).
- Khi chu kỳ bán > 16 tuần (Đỏ), số vòng quay trong 9 tháng runway = 39 ÷ 16 ≈ 2,44 chu kỳ (< 2,5 vòng), không đủ thời gian chứng minh tốc độ tăng trưởng để gọi vốn hoặc hòa vốn.

### G1

- Doanh thu mỗi khách trung bình (40 ghế) = 40 × 120.000đ = 4.800.000đ/tháng.
- Chi phí AI mỗi khách (40 ghế đang dùng) = 40 × 30.000đ = 1.200.000đ/tháng.
- Lãi gộp mỗi khách mỗi tháng = 4.800.000đ − 1.200.000đ = 3.600.000đ/tháng.
- Thời gian hoàn vốn nền theo Khối 1 = (35.000.000đ + 12.000.000đ) ÷ 3.600.000đ = 47.000.000đ ÷ 3.600.000đ ≈ 13,06 tháng.
- Mục tiêu công ty là ≤ 12 tháng (Xanh ≤ 12 tháng); mức 12,1–15 tháng (Vàng) nghĩa là chưa thu hồi vốn trong năm hợp đồng đầu; > 15 tháng (Đỏ) vượt quá 1,25 lần thời hạn hợp đồng năm và gây rủi ro dòng tiền nghiêm trọng với runway 9 tháng.
