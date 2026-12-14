[ŋɛː.ɔ] — Ngữ Âm Tiếng Anh & Cơ Quan Phát Âm (PWA)

Cấu trúc:
  index.html            ứng dụng (đã thêm manifest, icon PNG, đăng ký service worker)
  manifest.webmanifest  thông tin cài đặt PWA
  sw.js                 service worker (cache app shell + Tailwind CDN + Google Fonts)
  icons/                icon 192 / 512 / maskable 512 / apple-touch 180 / favicon 32 (+ nguồn SVG)

Chạy thử tại máy:
  cd thư-mục-này && python3 -m http.server 8080
  mở http://localhost:8080

Triển khai: đưa nguyên thư mục lên hosting HTTPS (GitHub Pages, Netlify, Cloudflare Pages...).
Service worker không chạy khi mở file trực tiếp (file://).

Lưu ý offline: Tailwind CDN và Google Fonts được lưu vào cache ở lần mở ĐẦU TIÊN có mạng.
Sau đó app chạy offline hoàn toàn. Đổi nội dung -> tăng VERSION trong sw.js để máy người dùng cập nhật.

Cài đặt: Android/Chrome: menu ⋮ > Cài đặt ứng dụng. iPhone/Safari: Chia sẻ > Thêm vào MH chính.
