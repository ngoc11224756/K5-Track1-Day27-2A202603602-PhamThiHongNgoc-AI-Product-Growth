# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

## Luật 1 · L1 ⏹
- NẾU: L1 (Thời gian đến giá trị đầu tiên - TTFV) > 30 ngày
- TRONG: 2 khách hàng mới go-live liên tiếp hoặc trung vị 2 tuần liên tiếp
- VÀ: Có ít nhất 3 doanh nghiệp đang trong hàng đợi triển khai
- THÌ: Tạm dừng ký nhận khách hàng mới có yêu cầu tùy biến tích hợp trong 2 tuần, chuyển 1 kỹ sư từ đội tính năng sang gỡ bước nghẽn onboarding và chuẩn hóa kịch bản tự thiết lập
- KHÔNG THÌ: Không giảm giá hợp đồng hay tặng thêm tháng miễn phí để xoa dịu khách đang chờ triển khai

## Luật 2 · L2
- NẾU: L2 (Tỷ lệ ghế hoạt động hằng tuần) < 45%
- TRONG: 3 tuần liên tiếp
- VÀ: Khách hàng đã go-live ít nhất 30 ngày và có từ 20 ghế trả tiền trở lên
- THÌ: Gọi trực tiếp cho trưởng nhóm nội bộ (champion) của các doanh nghiệp dưới 45% ngay thứ Hai tới, kiểm tra 3 cuộc họp gần nhất chưa dùng sản phẩm và tổ chức buổi tập huấn 30 phút cho nhóm nhân viên chưa kích hoạt
- KHÔNG THÌ: Không ép bán thêm ghế hay gửi email nhắc nhở tự động hàng loạt cho toàn công ty khi chưa biết lý do nhân viên bỏ dùng

## Luật 3 · O1 ⏹
- NẾU: O1 (Giờ kỹ sư triển khai mỗi khách) > 24 giờ
- TRONG: 2 tháng liên tiếp
- VÀ: Có ít nhất 2 khách hàng go-live trong giai đoạn đo
- THÌ: Đóng băng mọi yêu cầu tích hợp tùy biến riêng cho từng doanh nghiệp, tách gói triển khai chuẩn giới hạn 16 giờ và thu phí 500.000đ/giờ cho phần vượt mức
- KHÔNG THÌ: Không miễn phí công kỹ sư triển khai thêm chỉ để chốt nhanh hợp đồng và không tuyển thêm kỹ sư hỗ trợ trước khi chuẩn hóa quy trình

## Luật 4 · O2
- NẾU: O2 (Chi phí AI mỗi ghế đang dùng) > 35.000đ/ghế/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: Có ít nhất 30% số ghế hoạt động vượt mức 35.000đ/tháng hoặc top 10% ghế nặng nhất chiếm > 40% tổng hóa đơn API
- THÌ: Giới hạn độ dài phiên họp tự động xử lý cho nhóm dùng nặng, chuyển bước tóm tắt biên bản cơ bản sang mô hình nhỏ rẻ hơn và tách gói phụ trội cho nhóm họp > 40 giờ/tháng
- KHÔNG THÌ: Không chờ đến cuối quý đọc báo cáo lãi gộp mới xử lý và không hạ chất lượng nhận diện giọng nói lõi xuống mức làm sai nội dung biên bản

## Luật 5 · O3 ⏹
- NẾU: O3 (Chu kỳ bán hàng trung bình) > 16 tuần
- TRONG: 2 tháng liên tiếp
- VÀ: Có ít nhất 5 deal đang mở quá 12 tuần bị kẹt ở bước duyệt bảo mật hoặc mua sắm
- THÌ: Ngừng săn lead mới ở phân khúc doanh nghiệp lớn (> 100 ghế), rút toàn bộ lịch demo của đội bán hàng về phân khúc 30–60 ghế có người quyết định trực tiếp và áp dụng gói chạy thử trả phí 2 tuần
- KHÔNG THÌ: Không giảm giá 20%–30% để ép khách ký nhanh và không kéo dài thời gian chạy thử miễn phí quá 14 ngày

## Guardrail

- Khi tối ưu O2 (chi phí AI mỗi ghế đang dùng) xuống ≤ 22.000đ/ghế/tháng hoặc cắt giảm O1 (giờ kỹ sư triển khai) xuống ≤ 16 giờ, L2 (tỷ lệ ghế hoạt động hằng tuần) không được giảm quá 5 điểm phần trăm và không được rơi xuống dưới 65%; vượt ngưỡng này thì thay đổi tối ưu không tính là thắng và phải hoàn tác ngay.
