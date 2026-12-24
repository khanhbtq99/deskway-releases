# Bản phát hành Deskway

Deskway là trình duyệt tab dọc viết bằng Rust, nhân Chromium. Repo này chỉ chứa **bản đã build** để tải về và để Deskway tự cập nhật; mã nguồn nằm ở repo riêng.

## Cài lần đầu

Vào mục **Releases**, tải `Deskway-windows-x64.zip` của bản mới nhất, giải nén vào một thư mục của mình (ví dụ `D:\Apps\Deskway`) rồi chạy `Deskway.exe`. Không cần quyền quản trị.

## Tự cập nhật

Deskway tự đọc `manifest.json` của bản mới nhất ở đây khi mở và mỗi 6 giờ:

- Chữ ký Ed25519 trong `manifest.json.sig` phải khớp khoá công khai nhúng trong Deskway, nên file lạ không lọt vào máy được.
- Chỉ tải file đã đổi (so mã SHA-256). Thư viện Chromium khoảng 200 MB chỉ tải lại khi nâng phiên bản Chromium.
- Cài khi tắt Deskway, hoặc khi bấm "Khởi động lại để cập nhật" trong cài đặt.

Mỗi bản phát hành ở đây do GitHub Actions của repo mã nguồn build, ký và đăng. File có thư mục được đăng với tên thay `/` bằng `--` (ví dụ `locales--vi.pak`), đúng như trường `name` trong `manifest.json`.
