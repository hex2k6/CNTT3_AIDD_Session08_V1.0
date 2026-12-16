# Hướng dẫn đưa ứng dụng lên mạng (Deploy)

Ứng dụng chạy bằng **một tiến trình Node duy nhất** (`npm start`), vừa phục vụ giao diện đã build trong `dist/` vừa phục vụ API `/api/*`, lắng nghe trên cổng lấy từ biến môi trường `PORT` (mặc định `5191` nếu không đặt `PORT`).

Yêu cầu môi trường: **Node.js >= 22.5.0** (đã khai báo trong `package.json` mục `engines.node` vì server dùng `node:sqlite`).

## 1. Chạy thử bản production ở máy

```bash
npm install
npm run build
PORT=3000 npm start
```

Trên Windows PowerShell:

```powershell
npm install
npm run build
$env:PORT=3000; npm start
```

Mở trình duyệt tại `http://localhost:3000` để kiểm tra cả giao diện và API.

## 2. Đưa lên mạng bằng Render (gói miễn phí)

1. Đăng ký hoặc đăng nhập tài khoản tại [render.com](https://render.com) (có thể đăng nhập bằng GitHub).
2. Chọn **New +** -> **Web Service**.
3. Kết nối repository GitHub `hex2k6/CNTT3_AIDD_Session08_V1.0` (nhánh `main`).
4. Điền cấu hình:
   - **Language / Runtime**: `Node`
   - **Branch**: `main`
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `npm start`
   - **Instance Type**: `Free`
5. Không cần thêm biến môi trường `PORT` vì Render tự cấp `PORT` cho tiến trình Node.
6. Nhấn **Create Web Service** và đợi build + start hoàn tất. Mở đường dẫn `https://<tên-dịch-vụ>.onrender.com` để kiểm tra.

## 3. Giới hạn dữ liệu SQLite trên gói miễn phí

- Theo tài liệu gói miễn phí của Render (`render.com/docs/free`), dịch vụ miễn phí sẽ **ngủ sau 15 phút** không có truy cập; khi có người mở lại sẽ mất khoảng **1 phút** để khởi động lại.
- Gói miễn phí **không giữ tệp trên đĩa cứng lâu dài** (ephemeral filesystem). Vì vậy tệp cơ sở dữ liệu SQLite (`server/data.db`) sẽ **bị mất khi dịch vụ ngủ, khởi động lại hoặc deploy lại**.
- Khi khởi động lại, `server/db.js` tự động tạo lại bảng và nạp lại dữ liệu mẫu ban đầu (3 phòng: Phòng Sen, Phòng Trúc, Phòng Mai và 3 lịch mẫu). Bản `v0.1` chấp nhận hành vi quay về dữ liệu mẫu này; cần thông báo rõ cho người dùng thử.

## 4. Cách quay lại bản trước (Rollback)

### Cách 1: Quay lại trực tiếp trên Render
1. Vào trang quản lý dịch vụ trên Render, mở mục **Deploys** (hoặc **Events**).
2. Tìm bản deploy trước đó đã chạy ổn định.
3. Chọn **Rollback to this deploy** (hoặc **Redeploy**) để đưa dịch vụ về đúng bản đó.

### Cách 2: Quay lại bằng Git
Nếu bản mới trên nhánh `main` gặp lỗi:
```bash
git revert <mã-commit-lỗi>
git push origin main
```
Hoặc tạo bản sửa từ tag ổn định (ví dụ `v0.1`):
```bash
git checkout v0.1
```
Khi `main` được cập nhật, Render sẽ tự động build và deploy lại bản ổn định.
