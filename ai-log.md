# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Kiểm tra bản ex09/app hiện tại theo đủ 3 tiêu chí của spec cũ docs/specs/duration-limit.md trước khi đổi.` | Đọc `server/duration.js`, `server/index.js` và chạy thử 3 tiêu chí trên `http://localhost:5190`. Kết quả: Tiêu chí 1 & 2 đạt; **Tiêu chí 3 không đạt** vì `PATCH /api/bookings/:id/reschedule` không gọi `checkDuration`, cho phép đổi giờ thành 08:00–12:00 (4 giờ). | Chạy thử trực tiếp trên trình duyệt: đặt 2h/2h1m, 15m/14m, và đổi giờ lịch 2026-12-20 thành 08:00–12:00 (chụp ảnh `evidence/01-old-spec-reschedule-fail.png`). |
| 2 | `Cập nhật docs/specs/duration-limit.md theo docs/change-request.md (Phòng Mai tối đa 4 giờ, hai phòng kia 2 giờ, lịch cũ giữ nguyên) và chốt các trường hợp chưa nói rõ.` | Cập nhật spec với giới hạn theo phòng (Phòng Mai 4 giờ; Phòng Sen/Trúc 2 giờ; tối thiểu 15 phút), giữ nguyên lịch cũ, và kiểm tra giới hạn theo phòng khi đổi giờ (`reschedule`). | Đọc lại toàn bộ `docs/specs/duration-limit.md` và đối chiếu với `docs/change-request.md`. |
| 3 | `Lập lại docs/plans/duration-limit.md (bao gồm sửa lỗi tiêu chí 3 ở bước 1), rồi sửa server/duration.js, server/index.js và chạy build.` | Cập nhật plan 3 task (trong đó Task 2 sửa cả `POST /api/bookings` và `PATCH /api/bookings/:id/reschedule`), sửa code, kiểm hàm với 14/15/120/121/240/241 phút và chạy `npm run build` thành công. | Chạy lại server + Vite (`http://localhost:5190`) và tự thử các ca nghiệm thu theo spec mới, chụp ảnh vào `evidence/`. |

## 2. Quyết định đã chốt

### 2.1. Kết quả kiểm tra bản hiện tại theo spec cũ

| Tiêu chí spec cũ | Kết quả | Chi tiết quan sát |
|---|---|---|
| 1. Đặt 09:00–11:00 thành công; 09:00–11:01 bị từ chối | **Đạt** | Đặt Phòng Sen 09:00–11:00 thành công; 09:00–11:01 bị từ chối (`Mỗi lịch dài tối đa 2 giờ`). |
| 2. Đặt 09:00–09:15 thành công; 09:00–09:14 bị từ chối | **Đạt** | Đặt Phòng Sen 09:00–09:15 thành công; 09:00–09:14 bị từ chối (`Mỗi lịch cần dài ít nhất 15 phút`). |
| 3. Đổi giờ một lịch thành 08:00–12:00 bị từ chối, lịch cũ giữ nguyên | **Không đạt** | Bấm `Đổi giờ` lịch 2026-12-20 sang `08:00–12:00` (4 giờ) và bấm `Lưu giờ` thì hệ thống **cho lưu thành công** vì `PATCH /api/bookings/:id/reschedule` thiếu `checkDuration`. |

### 2.2. Các quyết định chốt thêm ngoài tin nhắn mới (`docs/change-request.md`)

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Khi **đổi giờ** (`reschedule`) trên lịch đã có (kể cả lịch dài đặt từ trước) | Áp dụng giới hạn thời lượng của phòng tương ứng (15 phút–4 giờ cho Phòng Mai; 15 phút–2 giờ cho Phòng Sen, Phòng Trúc); nếu vượt thì từ chối và giữ nguyên lịch cũ | Đảm bảo nhất quán giữa đặt mới và đổi giờ, đồng thời khắc phục lỗi Tiêu chí 3 ở bản cũ mà không đụng tới lịch đã đặt trước nếu người dùng không sửa. |
| Thời lượng tối thiểu & thông báo lỗi | Giữ nguyên tối thiểu 15 phút cho cả 3 phòng; lời báo quá dài nêu rõ giới hạn của phòng được chọn | Tin nhắn mới chỉ đổi mức tối đa của Phòng Mai, không đổi mức tối thiểu; thông báo theo phòng giúp người dùng hiểu ngay lý do bị từ chối. |

### 2.3. Kết quả tự thử theo spec mới

| Phòng | Thao tác | Thời lượng | Phải thấy | Thấy |
|---|---|---|---|---|
| Phòng Mai | đặt mới | 4 giờ (`08:00–12:00`) | thành công | **Thành công** (`Đã đặt phòng`, hiện trong `Lịch của tôi`) |
| Phòng Mai | đặt mới | 4 giờ 1 phút (`08:00–12:01`) | từ chối | **Bị từ chối** (`Phòng Mai cho đặt tối đa 4 giờ`, HTTP 400) |
| Phòng Sen | đổi giờ | 2 giờ 1 phút (`09:00–11:01`) | từ chối, lịch cũ còn | **Bị từ chối** (`Mỗi lịch tại Phòng Sen dài tối đa 2 giờ`, HTTP 400), lịch cũ `09:00–10:00` giữ nguyên |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì**: Ở bản hiện tại trước khi sửa (`ex09/app`), endpoint `PATCH /api/bookings/:id/reschedule` thiếu hoàn toàn bước kiểm tra `checkDuration`, làm Tiêu chí 3 của spec cũ bị không đạt.
- **Phát hiện bằng cách nào**: Kiểm thử trực tiếp cả 3 tiêu chí của spec cũ trên trình duyệt trước khi sửa spec/plan/code, đối chiếu với `server/index.js`.
- **Đã xử lý và kiểm lại ra sao**: Đưa việc sửa `PATCH /api/bookings/:id/reschedule` vào Task 2 của `docs/plans/duration-limit.md`, cập nhật `server/duration.js` và `server/index.js`, chạy `npm run build` sạch và kiểm thử lại trên trình duyệt thấy cả 3 ca nghiệm thu mới đều đạt.
