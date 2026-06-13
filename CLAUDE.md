# CLAUDE.md

Tài liệu hướng dẫn cho Claude Code (và lập trình viên) khi làm việc trên dự án này.

## Tổng quan dự án

Landing page giới thiệu món **gà nướng lu**, mục tiêu chính là **đặt món / giao hàng**
(khách gọi hotline hoặc đặt qua GrabFood/ShopeeFood/Messenger/Zalo).

- **Ngôn ngữ giao diện:** Tiếng Việt
- **Đối tượng:** Khách đặt món, đa số dùng điện thoại → **mobile-first**

## Công nghệ (Tech stack)

- **HTML thuần, 1 file duy nhất:** `index.html` (không có bước build).
- **Tailwind CSS qua CDN:** `<script src="https://cdn.tailwindcss.com"></script>`.
  - **Phong cách thiết kế: mô phỏng KFC Việt Nam** (kfcvietnam.com.vn) — đỏ/trắng/đen, chữ in đậm IN HOA.
  - Màu thương hiệu định nghĩa trong `tailwind.config` ngay trong `<head>`:
    `kfcred` #e4002b (đỏ KFC), `kfcdark` #1a1a1a (đen), `kfcgold` #ffc72c (vàng nhấn), `kfcgray` #f4f4f4 (xám nền).
  - Font: `Be Vietnam Pro` (400–900) từ Google Fonts.
- **Không có framework, không có Node.js, không có package.json.**

## Chạy / xem trang

Mở trực tiếp `index.html` bằng trình duyệt (nhấp đúp). Không cần server, không cần cài đặt.
Cần Internet ở lần đầu để tải Tailwind + font. Xem mobile: F12 → Toggle device toolbar.

## Cấu trúc `index.html`

File được chia thành các khối đánh số bằng comment `<!-- N. TÊN -->`, theo thứ tự:

0. DẢI KHUYẾN MÃI trên cùng · 1. HEADER (logo + nav + giỏ hàng, dính) ·
2. HERO (banner khuyến mãi: giá khổng lồ + nền caro + ảnh gà) ·
3. DANH MỤC MÓN (lưới 8 ô vuông nền đỏ sẫm, kiểu "Browse Categories") ·
4. THỰC ĐƠN & GIÁ (thẻ combo + nút Đặt) · 5. KHUYẾN MÃI · 6. QUY TRÌNH NƯỚNG LU ·
7. ĐÁNH GIÁ · 8. KHỐI ĐẶT HÀNG (CTA chính) · 9. ĐỊA CHỈ + bản đồ ·
10. FOOTER (kiểu KFC) · nút nổi Zalo/Messenger · 11. THANH CTA cố định dưới đáy (chỉ mobile).

## Quy ước & lưu ý khi chỉnh sửa

- **Mọi chỗ cần khách hàng tự cập nhật đều được đánh dấu comment `THAY ĐỔI Ở ĐÂY`.**
  Khi thêm nội dung động (giá, sđt, link...), giữ nguyên quy ước này.
- **Hotline hiện tại:** `0704895349` (trong `tel:`) và hiển thị `0704 895 349`. Đổi bằng Ctrl+H nếu cần.
- **Ảnh hiện là placeholder Unsplash.** Khi có ảnh thật, để file ảnh cạnh `index.html` và
  thay `src`. Giữ ảnh < ~500KB cho tải nhanh.
- **Link giao hàng** (Grab/Shopee/Messenger/Zalo) và **mạng xã hội** đang để `href="#"` — cần thay link thật.
- **Bản đồ:** iframe Google Maps mẫu ở phần 9 — thay bằng link Embed thật.
- **Giữ mobile-first:** mọi section phải đẹp trên màn nhỏ; thanh CTA đáy (phần 11) chỉ hiện
  ở mobile (`md:hidden`), nhớ giữ `<div class="h-16 md:hidden">` chừa chỗ cuối trang.
- **CTA lặp lại:** nút "Đặt ngay / Gọi ngay" có ở header, hero, giữa trang và phần 8 — giữ tính nhất quán.

## Hướng phát triển tiếp (gợi ý cho người sau)

- Thêm form đặt hàng online thực sự (hiện chỉ link sang app giao hàng).
- Tách CSS/JS ra file riêng nếu trang phình to.
- Nếu cần nhiều trang / giỏ hàng động → cân nhắc chuyển sang Next.js (đã bàn nhưng tạm chưa cần).
- Tối ưu SEO: thêm Open Graph tags, ảnh đại diện khi chia sẻ link.
- Cân nhắc self-host Tailwind (build CSS tĩnh) để không phụ thuộc CDN khi lên production.

## Tài liệu liên quan

- `README.md` — hướng dẫn dành cho chủ quán (không rành kỹ thuật): cách xem, thay ảnh, đổi sđt/giá/địa chỉ.
