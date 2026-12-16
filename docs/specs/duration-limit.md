# Spec: Giới hạn thời lượng một lịch

## Vấn đề
Có người giữ phòng cả ngày rồi chỉ dùng một tiếng, nhưng Phòng Mai hay dùng cho đào tạo nên cần khung thời gian dài hơn.

## Phạm vi
- Làm: giới hạn thời lượng khi **đặt mới** và khi **đổi giờ**:
  - Thời lượng tối thiểu cho mọi phòng: **15 phút**.
  - Thời lượng tối đa của **Phòng Mai**: **4 giờ** (240 phút).
  - Thời lượng tối đa của các phòng còn lại (**Phòng Sen**, **Phòng Trúc**): **2 giờ** (120 phút).
- Không làm: hạn mức theo người; sửa hoặc hủy các lịch đã đặt trước đây.

## Hành vi
- Lịch quá ngắn (< 15 phút) hoặc quá dài (> giới hạn tối đa của phòng được chọn) thì không lưu (máy chủ trả HTTP 400), hiện lời báo nói rõ giới hạn của phòng đó.
- Lịch đã đặt từ trước vẫn giữ nguyên, kể cả khi có thời lượng dài hơn giới hạn mới/cũ.
- Khi đổi giờ (`reschedule`) một lịch (kể cả lịch dài đã đặt từ trước), thời lượng mới vẫn phải nằm trong giới hạn của phòng đó (15 phút đến 4 giờ với Phòng Mai; 15 phút đến 2 giờ với Phòng Sen, Phòng Trúc). Nếu vượt giới hạn thì từ chối và giữ nguyên lịch cũ.

## Tiêu chí nghiệm thu
1. **Phòng Mai** đặt mới 4 giờ (08:00–12:00) thành công; đặt 4 giờ 1 phút (08:00–12:01) bị từ chối và báo rõ tối đa 4 giờ.
2. **Phòng Sen** / **Phòng Trúc** đặt mới 2 giờ (09:00–11:00) thành công; đặt 2 giờ 1 phút (09:00–11:01) bị từ chối và báo rõ tối đa 2 giờ.
3. Đặt 09:00–09:15 (15 phút) thành công; đặt 09:00–09:14 (14 phút) bị từ chối và báo rõ tối thiểu 15 phút.
4. Đổi giờ một lịch của **Phòng Sen** thành 2 giờ 1 phút (ví dụ 09:00–11:01) bị từ chối, lịch cũ giữ nguyên; đổi giờ một lịch của **Phòng Mai** thành 4 giờ (08:00–12:00) thành công, còn 4 giờ 1 phút bị từ chối và lịch cũ giữ nguyên.
