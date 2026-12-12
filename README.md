# Nhà Sóc – Website dịch vụ (bản demo)

## Chạy thử
- Giải nén thư mục.
- Mở `index.html` bằng trình duyệt hoặc dùng VS Code Live Server.
- Website không cần cài thư viện để chạy bản demo.

## Quản trị
- Bấm **Quản trị** ở góc trên.
- Mật khẩu demo: `nhasoc123`
- Có thể chỉnh tên, giá, mô tả, danh mục, icon và trạng thái hiển thị.
- Nhấn **Lưu tất cả thay đổi** để cập nhật giao diện.
- Sửa mật khẩu demo trong `app.js`, dòng `const ADMIN_PASSWORD = "nhasoc123"`.

## Lưu ý quan trọng
Đây là bản frontend demo dùng `localStorage`. Dữ liệu giá và đơn hàng chỉ lưu trong trình duyệt/thiết bị hiện tại; mật khẩu demo không phải xác thực an toàn. Không dùng bản này để nhận thanh toán hoặc lưu dữ liệu khách hàng nhạy cảm trên môi trường thực tế.

Để vận hành thật và đồng bộ nhiều thiết bị, cần nâng cấp:
1. Backend/API và cơ sở dữ liệu (ví dụ Supabase).
2. Xác thực admin phía server, phân quyền và Row Level Security.
3. Tạo đơn hàng và tính giá phía server.
4. Tích hợp cổng thanh toán chính thức nếu cần.
5. Cấu hình tên miền, HTTPS, chính sách riêng tư và sao lưu dữ liệu.

## Đưa lên GitHub Pages
1. Tạo repository GitHub.
2. Upload `index.html`, `style.css`, `app.js` lên thư mục gốc.
3. Vào Settings → Pages.
4. Chọn Deploy from a branch → `main` → `/ (root)` → Save.
5. Chờ GitHub cấp đường dẫn website.
