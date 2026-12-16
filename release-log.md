# Nhật ký bản 0.1

Link chạy: (Điền sau khi deploy lên Render theo `docs/deploy.md`)
Dịch vụ dùng: Render (Free Web Service)
Commit gắn tag v0.1: `7e3ec91` (cập nhật kèm `release-log.md`)

## Từng task trong plan

| Task | Lời giao (tóm tắt) | Bạn kiểm bằng cách | Kết quả | Chỗ agent làm lệch |
|---|---|---|---|---|
| 1 | Cập nhật `server/duration.js` hỗ trợ tối thiểu 15 phút, tối đa 240 phút cho Phòng Mai và 120 phút cho các phòng còn lại, báo lỗi rõ giới hạn | Chạy `node -e` kiểm tra các mốc 14, 15, 120, 121, 240, 241 phút cho `Phòng Mai` và `Phòng Sen` | Đạt | Không có (đã có sẵn từ Session 07 và kiểm tra lại đúng hết) |
| 2 | Cập nhật `server/index.js`: `POST /api/bookings` và `PATCH /api/bookings/:id/reschedule` tra tên phòng và gọi `checkDuration` | Chạy server production (`PORT=5199 npm start`), gửi request và bấm trên giao diện web | Đạt | Không có |
| 3 | Chạy `npm run build` kiểm tra build sạch | Chạy `npm run build` | Đạt (built `dist/` sạch, không lỗi) | Không có |
| Deploy prep | Dùng câu trong `prompt-deploy.txt`: cấu hình một tiến trình Node duy nhất (`npm run build` + `npm start` đọc `PORT`), viết `docs/deploy.md` | Chạy `npm run build` rồi `$env:PORT=5199; npm start`, mở trình duyệt kiểm tra UI + API | Đạt | Không có |

## Tiêu chí nghiệm thu của spec

| Tiêu chí | Ở máy | Trên mạng |
|---|---|---|
| 1. **Phòng Mai** đặt mới 4 giờ (08:00–12:00) thành công; 4 giờ 1 phút (08:00–12:01) bị từ chối và báo rõ tối đa 4 giờ | Đạt (HTTP 201 khi 4h; HTTP 400 `"Phòng Mai cho đặt tối đa 4 giờ"` khi 4h1m, đã kiểm cả trên trình duyệt) | Chưa kiểm (chờ deploy & mở bằng điện thoại) |
| 2. **Phòng Sen** / **Phòng Trúc** đặt mới 2 giờ (09:00–11:00) thành công; 2 giờ 1 phút (09:00–11:01) bị từ chối và báo rõ tối đa 2 giờ | Đạt (HTTP 201 khi 2h; HTTP 400 `"Mỗi lịch tại Phòng Sen dài tối đa 2 giờ"` khi 2h1m) | Chưa kiểm |
| 3. Đặt 09:00–09:15 (15 phút) thành công; 09:00–09:14 (14 phút) bị từ chối và báo rõ tối thiểu 15 phút | Đạt (HTTP 201 khi 15p; HTTP 400 `"Mỗi lịch cần dài ít nhất 15 phút"` khi 14p) | Chưa kiểm |
| 4. Đổi giờ lịch **Phòng Sen** thành 2 giờ 1 phút bị từ chối và giữ lịch cũ; đổi giờ lịch **Phòng Mai** thành 4 giờ thành công, 4 giờ 1 phút bị từ chối và giữ lịch cũ | Đạt (Sen 2h1m trả HTTP 400; Mai 4h trả HTTP 200; Mai 4h1m trả HTTP 400) | Chưa kiểm |

## Cách quay lại bản trước

1. **Trên Render Dashboard**: vào mục **Deploys** (hoặc **Events**) của dịch vụ -> chọn bản deploy ổn định trước đó -> nhấn **Rollback to this deploy** (hoặc **Redeploy**).
2. **Bằng Git**: chạy `git revert <mã-commit-lỗi>` rồi `git push origin main` để Render tự build và deploy lại bản ổn định (hoặc `git checkout v0.1` để lấy lại đúng mã nguồn của bản 0.1).

## Giới hạn người dùng thử cần biết

- Bản `v0.1` chạy trên gói miễn phí của Render: dịch vụ sẽ tự ngủ sau **15 phút** không có truy cập; khi mở lại sẽ mất khoảng **1 phút** để khởi động.
- Gói miễn phí không lưu trữ đĩa cứng lâu dài, nên tệp SQLite (`server/data.db`) sẽ **mất dữ liệu đã đặt mới/đổi lịch** mỗi khi dịch vụ ngủ, khởi động lại hoặc deploy lại, và ứng dụng sẽ tự quay về dữ liệu mẫu ban đầu (3 phòng và 3 lịch mẫu).
