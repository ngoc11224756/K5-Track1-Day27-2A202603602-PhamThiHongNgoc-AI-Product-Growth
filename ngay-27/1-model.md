# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Doanh nghiệp (khách hàng tổ chức) ký hợp đồng năm theo số ghế (trung bình 40 ghế/khách, 120.000đ/ghế/tháng) và thanh toán qua hóa đơn công ty.
- Ai dùng: Nhân viên bên trong doanh nghiệp mở Harbor Docs hằng tuần để ghi và chia sẻ biên bản họp — người dùng hằng ngày (nhân viên) không phải người ký séc (lãnh đạo/bộ phận mua sắm).
- Chạm người dùng cuối: Không có trung gian phân phối; Harbor Docs bán trực tiếp cho doanh nghiệp và nhân viên của chính doanh nghiệp đó dùng trực tiếp sản phẩm, nhưng quyết định mua và gia hạn vẫn thuộc về tổ chức trả tiền.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Chúng tôi là B2B vì tiền đến trực tiếp từ doanh nghiệp ký hợp đồng năm theo số ghế, người dùng hằng ngày là nhân viên nội bộ của doanh nghiệp đó chứ không phải người tiêu dùng bên ngoài qua trung gian, và chu kỳ bán hàng kéo dài nhiều tuần qua demo, chạy thử và triển khai kỹ sư.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Time-to-First-Value (TTFV) | Đo được hôm nay | Log sự kiện sản phẩm (ngày đạt mốc ≥ 50% ghế tạo biên bản thật) trừ ngày ký hợp đồng trên CRM |
| Tỷ lệ ghế hoạt động hằng tuần (Seat Utilization) | Đo được hôm nay | Bảng sự kiện sử dụng của app (số ghế tạo biên bản thật trong 7 ngày) chia cho tổng ghế đã ký trên CRM |
| Giờ kỹ sư triển khai mỗi khách (Onboarding Hours) | Đo được hôm nay | Bảng chấm công dự án triển khai (Khối 1: trung bình 24 giờ kỹ sư / 12 triệu đồng mỗi khách) |
| Chi phí AI mỗi ghế đang dùng (AI Cost per Active Seat) | Đo được hôm nay | Hóa đơn API nhà cung cấp STT + LLM chia cho số ghế có tạo biên bản trong tháng (Khối 1: 30.000đ/ghế/tháng) |
| Chu kỳ bán hàng trung bình (Sales Cycle) | Đo được hôm nay | CRM bán hàng: khoảng thời gian từ buổi demo SQL đầu tiên đến ngày ký hợp đồng (Khối 1: 14 tuần) |
| Tỷ lệ chuyển đổi từ demo/chạy thử sang ký hợp đồng | Chưa đo được, làm được trong 2 tuần | Cần chuẩn hóa giai đoạn phễu (SQL → Demo → Pilot → Closed-Won) trên CRM và gắn ngày chuyển bước |
| Thời gian hoàn vốn CAC + triển khai (CAC Payback) | Đo được hôm nay | Tính từ báo cáo tài chính & Khối 1: (CAC 35 triệu + triển khai 12 triệu) chia lãi gộp trung bình/khách/tháng |
| Tỷ lệ gia hạn hợp đồng năm (GRR / Logo Retention) | Chưa biết cách đo | Sản phẩm bán hợp đồng năm và mới vận hành giai đoạn đầu nên chưa có nhóm khách nào đến kỳ gia hạn 12 tháng; chỉ có số thật sau tháng 12 |
| Tỷ lệ duy trì doanh thu thuần (NRR — gồm mở rộng ghế) | Chưa biết cách đo | Chưa đủ chu kỳ 12 tháng để ghi nhận cả gia hạn lẫn mua thêm ghế; cần chờ ít nhất 1 năm hợp đồng hoàn chỉnh |
| Điểm hài lòng nội bộ của người họp (End-user NPS) | Chưa đo được, làm được trong 2 tuần | Cần gắn khảo sát 1 câu ngắn trong app sau khi nhân viên xuất biên bản họp lần thứ 5 |
