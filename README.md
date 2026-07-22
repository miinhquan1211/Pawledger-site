# PawLedger website

Landing page tĩnh, tách hoàn toàn khỏi Xcode và mã Swift.

## Chạy trong VS Code

Mở riêng thư mục `website` trong VS Code, rồi mở `index.html` bằng extension **Live Server**. Trang không cần Node.js hay server backend.

## Cấu trúc

- `index.html` — nội dung và bố cục trang
- `styles.css` — giao diện responsive
- `script.js` — menu mobile, hiệu ứng cuộn và animation nhẹ
- `privacy.html` — Privacy Policy có thể dùng làm URL privacy policy trong App Store Connect sau khi deploy
- `help.html` — trang hỗ trợ, câu hỏi phổ biến và các nút gửi email

Giao diện đã có breakpoint riêng cho màn hình iPad (dọc/ngang), tablet nhỏ và điện thoại, bao gồm menu chạm, khối nội dung một cột, CTA full-width và mockup app được thu gọn theo chiều rộng màn hình.

Các nút tải app đang trỏ đến trang App Store của PawLedger: `https://apps.apple.com/app/id6790624886`.
