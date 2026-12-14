# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

- Sản phẩm: Harbor Docs
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Thời gian đến giá trị đầu tiên (TTFV) · hiện 41 ngày · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Thời gian đến giá trị đầu tiên (TTFV) | 41 ngày (trung vị P1–P5: 18, 25, 41, 52, 67; P6 đã 46 ngày chưa đạt) | ≤ 14 ngày / 15–30 ngày / > 30 ngày | NGÀNH | O1, G2 | ĐỎ |
| BÁO SỚM | L2 | Tỷ lệ ghế hoạt động hằng tuần | 44,2% (TB P1–P6: (71+64+55+38+22+15) ÷ 6) | ≥ 65% / 45%–64% / < 45% | NGÀNH | G2 | ĐỎ |
| VẬN HÀNH | O1 | Giờ kỹ sư triển khai mỗi khách | Chưa có trong Khối 2 | ≤ 16 giờ / 17–24 giờ / > 24 giờ | TỰ TÍNH | G1 | XÁM |
| VẬN HÀNH | O2 | Chi phí AI mỗi ghế đang dùng | Chưa có trong Khối 2 | ≤ 22.000đ / 22.001–35.000đ / > 35.000đ | TỰ TÍNH | G1 | XÁM |
| VẬN HÀNH | O3 | Chu kỳ bán hàng trung bình | Chưa có trong Khối 2 | ≤ 12 tuần / 13–16 tuần / > 16 tuần | TỰ TÍNH | G1 | XÁM |
| KẾT QUẢ | G1 | Thời gian hoàn vốn CAC và triển khai | ≈ 6,5 tháng (47tr ÷ [80 ghế TB từ K1 120 + K2 40 × 90k]; tạm dùng chi phí Khối 1) | ≤ 12 tháng / 12,1–15 tháng / > 15 tháng | TỰ TÍNH | — | XANH |
| KẾT QUẢ | G2 | Tỷ lệ gia hạn hợp đồng năm (GRR) | Chưa đến kỳ gia hạn 12 tháng | ≥ 90% / 80%–89% / < 80% | NGÀNH | — | XÁM |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 (TTFV) > 30 ngày TRONG 2 khách mới go-live liên tiếp VÀ có ≥ 3 doanh nghiệp đang chờ triển khai THÌ tạm dừng ký nhận khách tùy biến tích hợp trong 2 tuần và chuyển 1 kỹ sư sang gỡ nghẽn onboarding KHÔNG THÌ không giảm giá hợp đồng hay tặng thêm tháng miễn phí.
2. NẾU L2 (tỷ lệ ghế hoạt động hằng tuần) < 45% TRONG 3 tuần liên tiếp VÀ khách đã go-live ≥ 30 ngày với ≥ 20 ghế THÌ gọi trực tiếp cho champion khách hàng để kiểm tra 3 cuộc họp gần nhất và tập huấn lại 30 phút KHÔNG THÌ không ép bán thêm ghế hay gửi email nhắc tự động hàng loạt.
3. ⏹ NẾU O1 (giờ kỹ sư triển khai) > 24 giờ TRONG 2 tháng liên tiếp VÀ có ≥ 2 khách go-live THÌ đóng băng mọi yêu cầu tích hợp tùy biến riêng và thu phí 500.000đ/giờ cho phần vượt 16 giờ KHÔNG THÌ không miễn phí công kỹ sư triển khai để chốt đơn hay tuyển thêm kỹ sư hỗ trợ.
4. NẾU O2 (chi phí AI mỗi ghế đang dùng) > 35.000đ/ghế/tháng TRONG 2 tuần liên tiếp VÀ ≥ 30% ghế hoạt động vượt 35.000đ hoặc top 10% ghế chiếm > 40% hóa đơn API THÌ giới hạn phiên họp tự động, chuyển tóm tắt cơ bản sang mô hình nhỏ hơn và tách gói phụ trội KHÔNG THÌ không chờ báo cáo lãi gộp cuối quý mới xử lý và không hạ chất lượng nhận diện giọng nói lõi.
5. ⏹ NẾU O3 (chu kỳ bán hàng trung bình) > 16 tuần TRONG 2 tháng liên tiếp VÀ có ≥ 5 deal mở quá 12 tuần bị kẹt duyệt bảo mật/mua sắm THÌ ngừng săn lead phân khúc > 100 ghế, dồn lịch demo về khách 30–60 ghế và dùng gói chạy thử trả phí 2 tuần KHÔNG THÌ không giảm giá 20%–30% để ép ký nhanh và không kéo dài dùng thử miễn phí quá 14 ngày.

- GUARDRAIL: Khi tối ưu O2 xuống ≤ 22.000đ/ghế/tháng hoặc cắt giảm O1 xuống ≤ 16 giờ, L2 (tỷ lệ ghế hoạt động hằng tuần) không được giảm quá 5 điểm phần trăm và không rơi dưới 65%; vi phạm thì hoàn tác ngay.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹, vì trong Khối 2 có 3 khách liên tiếp P3 (41 ngày), P4 (52 ngày), P5 (67 ngày) vượt ngưỡng đỏ L1 > 30 ngày và P6 đã 46 ngày chưa đạt giá trị (trong khi L2 = 44,2% cũng đỏ nhưng mới có số 1 tuần nên chưa đủ cửa sổ 3 tuần liên tiếp của Luật 2).

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Thời gian đến giá trị đầu tiên (TTFV) | ≤ 21 ngày trên 100% khách mới triển khai trong 30 ngày tới | Báo cáo đối chiếu ngày ký trên CRM và log ngày đạt ≥ 50% ghế tạo biên bản thật trên app | FIX: đóng băng phát triển tính năng mới 4 tuần để chuẩn hóa quy trình onboarding tự phục vụ |
| Ngày 60 | L2 · Tỷ lệ ghế hoạt động hằng tuần | ≥ 65% ghế trả tiền tạo ≥ 1 biên bản thật mỗi tuần ở các khách đã go-live | File CSV xuất từ log sự kiện sản phẩm theo từng ghế trong 4 tuần liên tiếp trước ngày 60 | PIVOT: chuyển từ gói năm theo ghế toàn công ty sang gói theo phòng ban nhỏ (10–20 ghế) có mật độ họp cao |
| Ngày 90 | G1 · Thời gian hoàn vốn CAC và triển khai | ≤ 12 tháng tính theo CAC, giờ kỹ sư và hóa đơn AI thực tế quý 1 | Báo cáo kinh tế đơn vị quý 1 kèm bảng chấm công kỹ sư và hóa đơn API STT/LLM | KILL: dừng mô hình bán B2B triển khai thủ công, đóng gói lại sản phẩm tự phục vụ hoặc dừng dự án để giữ runway |

- KILL CRITERIA: Đến ngày 14/03/2027 (ngày 90), nếu L1 (TTFV) vẫn > 30 ngày hoặc L2 (tỷ lệ ghế hoạt động hằng tuần) < 45% trên nhóm khách mới và thời gian hoàn vốn thực tế vẫn > 15 tháng khi runway còn dưới 6 tháng thì dừng mô hình bán B2B triển khai thủ công hiện tại.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| O1 · Giờ kỹ sư triển khai mỗi khách | Xuất bảng chấm công giờ kỹ sư triển khai tách riêng cho từng khách P1–P6 và K1–K2 (loại bỏ giờ demo và sửa lỗi sản phẩm lõi) | 21/12/2026 |
| O2 · Chi phí AI mỗi ghế đang dùng | Đối soát hóa đơn API STT và LLM tháng đầu theo tenant khách trả tiền (K1, K2), chia cho số ghế tạo ≥ 1 biên bản thật | 21/12/2026 |
| O3 · Chu kỳ bán hàng trung bình | Xuất mốc ngày từ buổi demo SQL đầu tiên đến ngày ký hợp đồng của K1, K2 và 9 cơ hội đang mở trên CRM | 28/12/2026 |
| G2 · Tỷ lệ gia hạn hợp đồng năm (GRR) | Chờ nhóm hợp đồng năm đầu tiên (K1, K2) hoàn thành đủ 12 tháng sử dụng và bước vào kỳ tái ký | 14/12/2027 |
