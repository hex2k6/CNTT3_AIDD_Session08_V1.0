# Plan: Giới hạn thời lượng theo phòng

| Task | File sẽ sửa | Kết quả mong đợi | Cách kiểm |
|---|---|---|---|
| 1 | `server/duration.js` | Cập nhật `checkDuration(startTime, endTime, roomName)` hỗ trợ tối đa 240 phút cho `Phòng Mai` và 120 phút cho các phòng khác; tối thiểu 15 phút; thông báo lỗi nêu rõ giới hạn. | Kiểm tra nhanh bằng `node -e` với các mốc 14, 15, 120, 121, 240, 241 phút cho `Phòng Mai` và `Phòng Sen`. |
| 2 | `server/index.js` | (a) `POST /api/bookings` tra cứu tên phòng từ bảng `rooms` và truyền vào `checkDuration`; (b) **Sửa lỗi bước 1 (Tiêu chí 3 không đạt)**: `PATCH /api/bookings/:id/reschedule` join/lấy tên phòng và gọi `checkDuration` trước khi hủy lịch cũ & tạo lịch mới. | Chạy server + web, thử đặt mới Phòng Mai 4 giờ (thành công), đặt mới Phòng Mai 4 giờ 1 phút (từ chối), đổi giờ Phòng Sen 2 giờ 1 phút (từ chối, lịch cũ còn). |
| 3 | không sửa | Build sạch không lỗi | `npm run build` |
