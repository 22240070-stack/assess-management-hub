# Assess Management Hub – v2.2 (prototype)

Bản prototype giao diện quản lý rà soát quyền truy cập (User Access Review) của Talentnet.

- Toàn bộ ứng dụng nằm trong một file `index.html` (HTML + CSS + JS, logo nhúng base64), không cần build.
- Dữ liệu demo lưu trong `localStorage` của trình duyệt; không có backend, không có xác thực thật.
- Chuyển vai trò (GRC Admin, GRC Member, System Admin, System Owner, Line Manager) chỉ là giả lập RBAC.

> Không nhập dữ liệu nhân sự hoặc EEList thật vào bản demo này: trang GitHub Pages công khai với bất kỳ ai có link.

## Chạy local
Mở trực tiếp `index.html` bằng trình duyệt.

## GitHub Pages
Settings → Pages → Build and deployment → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
