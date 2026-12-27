# Đặc tả Dashboard Vàng & Bạc (docs/spec.md)

## 1. Mục tiêu
Dựng Web Dashboard tiếng Việt theo dõi và đánh giá giá vàng, bạc trong nước và thế giới, bám sát cấu trúc frame từ Figma (`qBeLjMCNHLvJ9suWH6mPLu`, node `2:75` — *Vàng & Bạc · Mobile 390*) và mở rộng responsive cho tablet/desktop.

## 2. Lưu ý về Design Tokens
- API Figma trả về `HTTP 403` cho `variables` và mảng `styles` rỗng.
- Giải pháp: Giữ nguyên thứ bậc, tỷ lệ khối và nhịp khoảng cách của từng frame Figma, đồng thời định nghĩa hệ thống CSS custom properties chuẩn tài chính kim loại quý (vàng hổ phách `#B45309` / `#D97706`, bạc thép `#475569` / `#64748B`, nền sáng sạch `#F6F7F9` và hỗ trợ chế độ Tối `#0B0F17`), bật `tabular-nums` cho mọi chỉ số.

## 3. Ánh xạ cấu trúc Figma → DOM
| Figma Frame | Mobile 390 | Desktop >= 1024px | Thành phần |
| --- | --- | --- | --- |
| `HeaderBar` | Sticky top, ~132px | Gọn 1 hàng/2 tầng | `Brand`, `UtilityActions` (Làm mới + Đổi giao diện), `UpdateStatus`, `SessionSelector` (08:00–20:00) |
| `MarketOverview` | Xếp dọc | Hàng ngang `space-between` | `PageTitleGroup`, `SampleDataPill` |
| `KpiSummaryGrid` | 2 hàng × 2 cột | 1 hàng × 4 cột | XAU/USD, XAG/USD (kèm Gold/Silver Ratio), SJC, Nhẫn 9999 |
| `MarketDetail` | Xếp dọc | 2 cột (`1.55fr` / `1fr`) | `MarketDataColumn` (Biểu đồ + Bảng giá 5 dòng) & `EvaluationPanel` (Tóm tắt + Xu hướng + 3 yếu tố) |
| `DataDisclaimer` | 1px divider + meta | Căn ngang | Ghi chú dữ liệu mẫu, nguồn tham chiếu Figma, nút xem JSON schema |

## 4. Yêu cầu chức năng
1. **Header**: Tiêu đề *Vàng & Bạc — Bảng Tổng Hợp*, 4 nút khung giờ `08:00`, `12:00`, `16:00`, `20:00` GMT+7, nút làm mới có trạng thái xoay và toast xác nhận.
2. **4 thẻ KPI**: Vàng thế giới (XAU/USD), Bạc thế giới (XAG/USD kèm Gold/Silver Ratio tự động tính), Vàng miếng SJC (mua/bán & chênh lệch), Vàng nhẫn 9999 (mua/bán & % biến động ngày), kèm mini sparkline.
3. **Biểu đồ xu hướng tương tác (SVG thuần responsive)**: Chuyển đổi `Vàng` / `Bạc` / `So sánh` (chuẩn hóa % biến động từ đầu kỳ) và `Ngày` / `Tuần` / `Tháng`; tooltip & crosshair khi rê chuột hoặc chạm trên mobile; ResizeObserver tự vẽ lại sắc nét.
4. **Bảng giá trong nước (5 dòng)**: Vàng miếng SJC, Vàng nhẫn 9999, Bạc Phú Quý, Bạc Ancarat, Bạc DOJI với các cột Thương hiệu/Loại, Mua vào, Bán ra, Chênh lệch, Biến động 24h; ô tìm kiếm nhanh, chip lọc loại (Tất cả / Vàng / Bạc) và sắp xếp theo cột (quy đổi chuẩn VND/lượng khi sắp xếp giá).
5. **Đánh giá & Phân tích**: 3 ý tóm tắt nhanh; 2 thẻ xu hướng Ngắn hạn (1–7 ngày) và Trung hạn (1–3 tháng) kèm badge tín hiệu (`Tăng` / `Trung lập` / `Giảm`), mốc hỗ trợ/kháng cự và thanh vị trí giá; 3 thẻ yếu tố tác động (Kinh tế vĩ mô, Địa chính trị, Cung cầu công nghiệp) có chip link nguồn tham khảo.

## 5. Cấu trúc dữ liệu API-ready (`DASHBOARD_DATA`)
- `meta`: ngày, múi giờ, tỷ giá `usdVnd`, cờ `isSample`.
- `defaultSession`: khung giờ mặc định (`12:00`).
- `sessions`: map 4 khung giờ (`08:00`, `12:00`, `16:00`, `20:00`), mỗi khung gồm `updatedAt`, `spot`, `domestic` (5 bản ghi), `summary` (3 ý), `outlook` (short/medium), `factors` (3 thẻ kèm `sources`).
- `history`: chuỗi thời gian `day`, `week`, `month` cho `gold` và `silver`.
