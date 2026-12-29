# Nhật ký giữ - sửa - loại bỏ: trang Mũ Xinh Đi Học

Họ tên: Nguyễn Đình Nguyên 

Lớp: CNTT1

# Nhật ký phản biện mã AI — Mũ Xinh Đi Học (S12-B06)

## 1. Nhật ký giữ - sửa - loại bỏ

| STT | Tệp và dòng | Quyết định | Lý do | Bằng chứng (công cụ / số đo kèm bề rộng) |
|---|---|---|---|---|
| 1 | `css/style.css` dòng 4 (`- {`) | Sửa | Sai cú pháp bộ chọn reset, phải là `*` để áp dụng `box-sizing: border-box` cho toàn bộ phần tử; nếu để `-` trình duyệt bỏ qua, dễ gây tràn ngang ở màn hình hẹp. | W3C CSS Validator báo lỗi cú pháp tại dòng 4 (`-`); DevTools Styles ở 390 px không thấy `box-sizing: border-box` được áp dụng. Sau khi sửa thành `*`, W3C CSS báo 0 lỗi. |
| 2 | `index.html` dòng 15 (`<button class="menu-button">Menu</button>`) và `css/style.css` dòng 44–52, 176–178 | Loại bỏ | Nút Menu không có JavaScript để hoạt động, không nằm trong bản thiết kế và vi phạm yêu cầu "Không có nút nào cần JavaScript mới chạy". | Đối chiếu `yeu_cau_gui_ai.md` (phần đầu trang không có nút Menu); DevTools ở 390 px bấm nút không mở được menu. Đã xóa khỏi HTML và CSS. |
| 3 | `css/style.css` dòng 54–56 và 172–174 (`.main-nav`) | Sửa | Quy tắc gốc đặt `display: none` làm ẩn toàn bộ 4 liên kết điều hướng trên điện thoại, trái yêu cầu "menu bốn liên kết xếp dọc luôn hiện". | DevTools Computed ở 390 px báo `.main-nav` có `display: none`. Sau khi bỏ `display: none` ở gốc và `display: block` thừa ở `min-width: 768px`, cả 4 liên kết hiện dọc ở 390 px. |
| 4 | `css/style.css` dòng 129–139 (`.add-link`) | Sửa | Vùng chạm nút "Thêm vào giỏ" quá nhỏ do `padding: 4px 10px` và `font-size: 0.875rem` (cao dưới 44 px), gây khó bấm trên điện thoại. | DevTools Computed / Box Model ở 390 px: trước sửa cao ~30,4 px (`14 × 1.6 + 8`). Sau khi thêm `min-width: 44px; min-height: 44px; padding: 11px 12px;`, chiều cao đạt ≥ 44 px ở 390, 768, 1024, 1280 px. |
| 5 | `css/style.css` dòng 180–182 (`.filter-panel`) | Sửa | Đặt `display: block` nhầm trong `@media (min-width: 768px)` làm khung lọc hiện sớm ở máy tính bảng thay vì chỉ hiện từ 1024 px. | DevTools ở 768 px báo `.filter-panel` có `display: block` (trái yêu cầu "khung lọc vẫn ẩn"). Sau khi chuyển `display: block` vào `@media (min-width: 1024px)`, khung lọc ẩn ở 390–1023 px và hiện rộng 220 px ở 1024, 1280 px. |
| 6 | `index.html` dòng 5 (`meta viewport`) và `css/style.css` dòng 27–30 (`img`) | Giữ | Đã có thẻ `meta name="viewport"` chuẩn và ảnh đặt `max-width: 100%; height: auto;` nên không vượt khung và giữ đúng tỷ lệ. | Kéo DevTools từ 320 px đến 1400 px không xuất hiện thanh cuộn ngang; các ảnh sản phẩm (480 × 360) co giãn đúng tỷ lệ. |
| 7 | `css/style.css` (bảng màu, Google Fonts `Nunito Sans`, lưới Flexbox và chân trang) | Giữ | Đúng mã màu thiết kế (`#fbf8f4`, `#2b2118`, `#2e6b3f`, `#eaf3ec`, `#f2c14e`, `#a23b14`, `#ffffff`, `#f1e9df`), phông 400/700, lưới `100%` / `40%` / `30%`, chân trang `flex: 1 1 200px`, đạt vùng chạm `.main-nav a` và `.cart-link` (~45,6 px). | Đối chiếu `yeu_cau_gui_ai.md` ở 390, 768, 1024, 1280 px; DevTools Computed xác nhận `font-family: 'Nunito Sans', Arial, sans-serif`, `.main-nav a` và `.cart-link` cao ≥ 44 px. |

## 2. Công cụ nào thấy vấn đề nào

| Vấn đề | `kiem_tra.py` | W3C HTML / CSS | DevTools (Styles, Computed, đo kích thước) | So với `yeu_cau_gui_ai.md` |
|---|---|---|---|---|
| 1. Sai bộ chọn reset `-` thay vì `*` (`css/style.css` dòng 4) | Có thể báo / kiểm quy tắc chung | **Có** (W3C CSS báo lỗi cú pháp) | **Có** (không thấy `box-sizing: border-box`) | Không |
| 2. Thừa nút `<button class="menu-button">` cần JS | Không | Không (HTML vẫn hợp lệ) | **Có** (bấm ở 390 px không phản hồi) | **Có** (vi phạm không nút cần JS & không có trong thiết kế) |
| 3. Ẩn `.main-nav` ở điện thoại (`display: none`) | Không | Không | **Có** (Computed ở 390 px: `display: none`) | **Có** (trái yêu cầu menu luôn hiện) |
| 4. Nút `.add-link` thấp hơn 44 px | Không (script không đo chiều cao thật) | Không | **Có** (đo ở 390 px cao ~30,4 px) | **Có** (trái yêu cầu vùng chạm ≥ 44 px) |
| 5. `.filter-panel` hiện nhầm ở 768 px | Không | Không | **Có** (Computed ở 768 px: `display: block`) | **Có** (trái yêu cầu ẩn ở 768 px, hiện ở 1024 px) |

## 3. Nhật ký nhờ AI (mức AI-2)

- **Đã hỏi AI:**
  1. Gửi `yeu_cau_gui_ai.md`, `index.html`, `css/style.css` để nhờ soát lỗi theo 4 nguồn bằng chứng, chỉ rõ dòng lỗi, hậu quả theo bề rộng và cách sửa tối giản.
  2. Hỏi lại lý do phải xóa nút `<button class="menu-button">Menu</button>`.
- **Đề xuất giữ (đã tự kiểm chứng lại bằng công cụ):**
  - Đổi `- {` thành `* {` ở `css/style.css` dòng 4 (kiểm chứng bằng W3C CSS Validator).
  - Xóa `<button class="menu-button">` và các rule `.menu-button` (kiểm chứng bằng `yeu_cau_gui_ai.md` và DevTools ở 390 px).
  - Bỏ `display: none` của `.main-nav` ở quy tắc gốc và `display: block` thừa ở 768 px (kiểm chứng ở 390 px).
  - Tăng kích thước vùng chạm `.add-link` bằng `min-width: 44px; min-height: 44px; padding: 11px 12px;` (kiểm chứng bằng DevTools Computed).
  - Chuyển `.filter-panel { display: block; }` từ `@media (min-width: 768px)` sang `@media (min-width: 1024px)` (kiểm chứng ở 768 px và 1024 px).
- **Đề xuất loại:** Không có (tất cả đề xuất trên đều không thêm JavaScript, giữ đúng mobile-first và khớp từng dòng `yeu_cau_gui_ai.md`).