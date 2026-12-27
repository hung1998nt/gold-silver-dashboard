# Kế hoạch triển khai (docs/plan.md)

## Đã hoàn thành
- [x] Phân tích cấu trúc frame Figma `qBeLjMCNHLvJ9suWH6mPLu` (node `2:75`) và ghi nhận fallback design tokens do API variables trả về HTTP 403.
- [x] Dựng hệ thống CSS variables hỗ trợ Light/Dark mode, font tiếng Việt `Be Vietnam Pro` + `tabular-nums`, bố cục Mobile-first 390px và responsive Desktop.
- [x] Xây dựng `HeaderBar` với tiêu đề *Vàng & Bạc — Bảng Tổng Hợp*, `UtilityActions` (Làm mới + Đổi theme), trạng thái cập nhật và `SessionSelector` 4 khung giờ GMT+7.
- [x] Xây dựng `DASHBOARD_DATA` JSON gọn gàng ở đầu `<script>` với số liệu mẫu nhất quán theo tỷ giá thực tế cho cả 4 khung giờ.
- [x] Dựng 4 thẻ KPI tổng quan (XAU/USD, XAG/USD + Gold/Silver Ratio, SJC mua/bán & chênh lệch, Nhẫn 9999 mua/bán & % ngày) kèm sparkline SVG.
- [x] Dựng biểu đồ xu hướng SVG tương tác thuần (không phụ thuộc CDN): chuyển `Vàng / Bạc / So sánh`, `Ngày / Tuần / Tháng`, tooltip/crosshair mượt trên cả chuột và cảm ứng.
- [x] Dựng bảng giá trong nước đủ 5 dòng (SJC, Nhẫn 9999, Bạc Phú Quý, Bạc Ancarat, Bạc DOJI) kèm ô lọc nhanh, chip lọc danh mục và sắp xếp cột.
- [x] Dựng cột `EvaluationPanel`: 3 ý tóm tắt nhanh, xu hướng Ngắn hạn & Trung hạn kèm badge tín hiệu và thang hỗ trợ/kháng cự, 3 thẻ yếu tố tác động kèm chip link nguồn tham khảo.
- [x] Dựng `DataDisclaimer` và modal xem nhanh cấu trúc JSON `DASHBOARD_DATA` kèm nút sao chép để hỗ trợ tích hợp API.

## Bước kiểm thử & hoàn thiện tiếp theo
- [ ] Kiểm thử giao diện thực tế trên viewport 390×844 (iPhone), 768×1024 (tablet) và 1440×900 (desktop) để xác nhận không tràn ngang.
- [ ] Kiểm tra tương tác cảm ứng của biểu đồ SVG trên Safari iOS và Chrome Android.
- [ ] So khớp pixel trực tiếp với bản render Figma nếu được cấp quyền đọc Variables/Styles.
- [ ] Kiểm tra độ tương phản màu WCAG AA ở cả hai chế độ Sáng và Tối.
- [ ] Kết nối nguồn dữ liệu API thực tế (Kitco / GoldAPI / giá SJC & bạc nội địa) thay cho `DASHBOARD_DATA` mẫu và bổ sung xử lý lỗi/fallback cache.
