# Landing Page — Gà Nướng Lu 🔥🐔

Một trang giới thiệu món **gà nướng lu** với mục tiêu **đặt món / giao hàng**.
Trang được viết bằng **1 file HTML + Tailwind CSS (qua CDN)** — không cần cài đặt gì.

---

## 1. Cách xem trang

Chỉ cần **nhấp đúp vào file `index.html`** → trang sẽ mở trong trình duyệt (Chrome/Edge).

> Lưu ý: trang dùng Tailwind và font chữ tải từ Internet, nên lần đầu mở cần có mạng.

Xem thử trên điện thoại: trong trình duyệt nhấn `F12` → bấm biểu tượng điện thoại
(Toggle device toolbar) → chọn iPhone/Android để xem bố cục mobile và **thanh "Gọi ngay / Đặt món"** ở dưới đáy.

---

## 2. Cách chỉnh sửa nội dung

Mở `index.html` bằng bất kỳ trình soạn thảo nào (Notepad, VS Code...).
Tất cả những chỗ cần thay đều được đánh dấu bằng comment **`THAY ĐỔI Ở ĐÂY`** — chỉ cần
tìm (Ctrl+F) cụm đó là thấy hết.

| Muốn đổi gì | Tìm chữ | Làm gì |
|---|---|---|
| **Số điện thoại / hotline** | `0704895349` và `0704 895 349` | Hiện đã đặt là 0704 895 349. Đổi tất cả bằng Ctrl+H nếu cần. |
| **Tên món, mô tả, giá** | phần `4. THỰC ĐƠN & GIÁ` | Sửa tên, đoạn mô tả và số tiền (vd `220.000đ`). |
| **Hình ảnh** | các thẻ `<img src="https://...">` | Xem mục 3 bên dưới. |
| **Link giao hàng** (Grab/Shopee/Messenger/Zalo) | phần `8. KHỐI ĐẶT HÀNG` | Thay `href="#"` bằng link cửa hàng của bạn. |
| **Địa chỉ, giờ mở cửa** | phần `9. ĐỊA CHỈ` | Sửa địa chỉ và giờ. |
| **Bản đồ** | `google.com/maps?q=` | Xem mục 4 bên dưới. |
| **Mạng xã hội** | phần `10. FOOTER` | Thay `href="#"` bằng link Facebook/Instagram/TikTok/Zalo. |
| **Đánh giá khách hàng** | phần `7. ĐÁNH GIÁ` | Sửa tên và nội dung lời khen. |

---

## 3. Cách thay hình ảnh

Hiện trang đang dùng **ảnh mẫu** (link từ Unsplash). Để dùng ảnh thật:

1. Bỏ ảnh của bạn vào cùng thư mục với `index.html` (vd: đặt tên `ga-nuong.jpg`).
2. Tìm thẻ ảnh cần đổi, vd:
   ```html
   <img src="https://images.unsplash.com/..." alt="..." />
   ```
3. Thay phần trong `src="..."` bằng tên file của bạn:
   ```html
   <img src="ga-nuong.jpg" alt="Gà nướng lu" />
   ```

> Mẹo: ảnh nên dưới ~500KB để trang tải nhanh. Có thể nén tại tinypng.com.

**Đổi logo:** ở phần `1. HEADER`, thay icon `🔥🐔` bằng `<img src="logo.png" class="h-9">` nếu bạn có logo.

---

## 4. Cách nhúng bản đồ Google Maps thật

1. Mở Google Maps, tìm địa chỉ quán.
2. Bấm **Share (Chia sẻ)** → tab **Embed a map (Nhúng bản đồ)** → **Copy HTML**.
3. Trong `index.html`, tìm thẻ `<iframe ... google.com/maps ...>` ở phần `9. ĐỊA CHỈ`
   và thay bằng đoạn vừa copy (hoặc chỉ thay phần trong `src="..."`).

---

## 5. Cấu trúc trang (theo thứ tự từ trên xuống)

1. Header (logo + hotline + nút Đặt ngay, dính trên cùng)
2. Hero (ảnh lớn + tiêu đề + 2 nút Đặt/Gọi)
3. Vì sao chọn chúng tôi (4 điểm mạnh)
4. Thực đơn & giá
5. Quy trình nướng lu (3 bước)
6. Khuyến mãi
7. Đánh giá khách hàng
8. Khối đặt hàng (hotline + Grab/Shopee/Messenger/Zalo)
9. Địa chỉ + bản đồ
10. Footer (mạng xã hội)
11. Thanh "Gọi ngay / Đặt món" cố định dưới đáy (chỉ trên điện thoại)

---

Chúc bạn bán đắt hàng! 🍗
