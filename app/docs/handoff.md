# Bàn giao công việc — Chức năng đổi giờ đặt phòng (`ex06/app`)

## 1. Mục tiêu

Hoàn thiện chức năng **đổi giờ đặt phòng** (`PATCH /api/bookings/:id/reschedule`) sao cho vừa hoạt động đúng trên giao diện, vừa **bảo toàn toàn bộ lịch sử đặt phòng** trong cơ sở dữ liệu SQLite (`bookings`) để lễ tân có thể tra cứu lại các khung giờ cũ sau khi khách/nhân viên đã đổi giờ.

## 2. Đã xong

- **Lược đồ CSDL (`server/db.js`)**: Bảng `bookings` đã có cột `cancelled_at TEXT` (kèm cơ chế tự thêm cột nếu DB cũ chưa có) và dữ liệu mẫu ban đầu (3 lịch: `id=1` Nam — Phòng Sen `2026-12-14 09:00–10:00`, `id=2` Nam — Phòng Mai `2026-12-15 14:00–15:30`, `id=3` Hà — Phòng Trúc `2026-12-14 13:30–14:30`).
- **API nền tảng (`server/index.js`)**:
  - `GET /api/rooms`: trả danh sách phòng.
  - `GET /api/bookings` (và `?owner=...`): đã lọc `WHERE b.cancelled_at IS NULL`, chỉ trả lịch đang hoạt động.
  - `POST /api/bookings`: đã kiểm tra trùng giờ chỉ trên các lịch `cancelled_at IS NULL`.
  - `PATCH /api/bookings/:id/cancel`: đã hủy mềm bằng cách ghi ISO-8601 UTC vào `cancelled_at`.
- **Giao diện đổi giờ (`src/MyBookings.jsx`)**:
  - Đã có nút `Đổi giờ`, form sửa `Từ` / `Đến`, validate client (`endTime > startTime`), hiển thị lỗi `.booking-edit-error`, gọi `PATCH /api/bookings/${id}/reschedule`.
  - Khi thành công, UI thay thế phần tử cũ (`item.id === id`) bằng `result.booking` từ response và sắp xếp lại danh sách.
- **Công cụ kiểm tra dữ liệu**: Đã có lệnh `npm run show:bookings` (`server/show-bookings.js`) in toàn bộ bảng `bookings` gồm cả cột `cancelled_at`.

## 3. Còn lại (Vấn đề cần sửa)

- Hiện tại trong `server/index.js`, endpoint `PATCH /api/bookings/:id/reschedule` (dòng 91) đang chạy:
  ```sql
  UPDATE bookings SET start_time = ?, end_time = ? WHERE id = ?
  ```
- Cách làm này **ghi đè trực tiếp dòng cũ**: số dòng trong bảng `bookings` không tăng, `cancelled_at` vẫn là `null`, và khung giờ cũ (`09:00–10:00`) bị mất vĩnh viễn không còn vết lịch sử để lễ tân tra cứu.
- Cần sửa logic backend của `PATCH /api/bookings/:id/reschedule` (và kiểm tra tính tương thích với `src/MyBookings.jsx`) theo đúng quyết định nghiệp vụ bên dưới.

## 4. Quyết định đã chốt

> **Quy tắc nghiệp vụ bắt buộc (Chị Linh đã chốt — code hiện tại chưa thể hiện):**
>
> **Khi đổi giờ một lịch đặt phòng, KHÔNG được sửa (UPDATE) giờ trên dòng cũ. Bắt buộc phải:**
> 1. **Giữ nguyên toàn bộ thông tin cũ** (`room_id`, `owner`, `title`, `date`, `start_time`, `end_time`) trên dòng lịch cũ và **đánh dấu hủy lịch cũ** bằng cách cập nhật `cancelled_at` thành thời điểm hiện tại theo chuẩn ISO-8601 UTC (`new Date().toISOString()`).
> 2. **Tạo một dòng lịch mới** (`INSERT INTO bookings`) với cùng `room_id`, `owner`, `title`, `date` của lịch cũ, giờ mới (`start_time`, `end_time`), và `cancelled_at = NULL`.

Các chi tiết kỹ thuật đã chốt đi kèm quy tắc trên:

- **Kiểm tra hợp lệ & tồn tại trước khi ghi DB**:
  - Thiếu `startTime`/`endTime` hoặc `endTime <= startTime` → trả HTTP `400` `{error: 'Thông tin chưa hợp lệ'}`.
  - Không tìm thấy `id` hoặc dòng `id` đã có `cancelled_at IS NOT NULL` → trả HTTP `404` `{error: 'Không tìm thấy'}`.
- **Kiểm tra trùng giờ trước khi hủy dòng cũ**:
  - Chỉ xét các lịch đang hoạt động khác (`room_id = ? AND date = ? AND cancelled_at IS NULL AND id != ? AND start_time < ? AND end_time > ?`).
  - Loại trừ `id != ?` để cho phép dịch giờ chồng một phần với chính khung giờ cũ của lịch đang đổi (ví dụ `09:00–10:00` → `09:30–10:30`) miễn không trùng lịch hoạt động của người/cuộc họp khác.
  - **Nếu bị trùng giờ**: trả HTTP `409` `{error: 'Phòng đã có người đặt trong giờ này'}`. **Tuyệt đối không** đánh dấu hủy dòng cũ (`cancelled_at` phải giữ nguyên `NULL`) và **không** chèn dòng mới.
- **Tính nguyên tử (Transaction)**:
  - Hai thao tác `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL` và `INSERT INTO bookings (...)` phải chạy trong cùng một SQLite transaction (`BEGIN IMMEDIATE` / `COMMIT`, gặp lỗi thì `ROLLBACK`) để không bao giờ xảy ra trạng thái đã hủy dòng cũ mà chưa tạo được dòng mới.
- **Định dạng response `PATCH /api/bookings/:id/reschedule`**:
  - Thành công trả HTTP `200` với JSON `{ok: true, booking}` trong đó `booking` là **bản ghi mới vừa tạo** (có `id` mới, `roomId`, `roomName`, `owner`, `title`, `date`, `startTime`, `endTime`).
  - Nhờ `booking` mang `id` mới, `src/MyBookings.jsx` tự động cập nhật state sang `id` mới để người dùng có thể tiếp tục đổi giờ hoặc hủy lịch lần nữa mà không bị lỗi `404`.
- **Giữ nguyên phạm vi**: Không thay đổi giao diện tổng thể (`src/styles.css`), không xóa dữ liệu lịch sử, giữ nguyên thông báo tiếng Việt.

## 5. Bước tiếp

1. Đọc `server/index.js`, `server/db.js`, và `src/MyBookings.jsx` để đối chiếu luồng hiện tại.
2. Sửa handler `PATCH /api/bookings/:id/reschedule` trong `server/index.js`:
   - Kiểm tra dữ liệu đầu vào (`400`), kiểm tra lịch đang hoạt động tồn tại (`404`), kiểm tra trùng giờ loại trừ chính `id` hiện tại (`409`).
   - Thực hiện trong transaction SQLite: đánh dấu `cancelled_at = new Date().toISOString()` trên dòng cũ (giữ nguyên `start_time`, `end_time` cũ) và `INSERT` dòng mới với giờ mới (`cancelled_at = NULL`).
   - Truy vấn lại bản ghi vừa chèn theo `lastInsertRowid` bằng `BOOKING_SELECT` và trả HTTP `200` `{ok: true, booking}`.
3. Kiểm tra lại `src/MyBookings.jsx` xem có xử lý chuẩn `result.booking` (mang `id` mới) khi đổi giờ liên tiếp hoặc hủy ngay sau khi đổi giờ không; nếu cần thì điều chỉnh tối thiểu.
4. Chạy đầy đủ các bước kiểm chứng ở Mục 6 và tắt mọi tiến trình server tạm trước khi kết thúc.

## 6. Cách kiểm

Trước khi kiểm, có thể đặt lại dữ liệu sạch bằng cách tắt server và xóa `server/data.db` (nếu có).

1. **Build frontend sạch**:
   - Chạy `npm run build` trong `ex06/app` → phải thoát với mã `0`.
2. **Kiểm tra trạng thái ban đầu**:
   - Chạy `npm run show:bookings` → thấy 3 dòng (`id = 1, 2, 3`), tất cả `cancelled_at = null`, trong đó `id=1` là `Nam`, Phòng Sen (`room_id=1`), `2026-12-14`, `09:00–10:00`.
3. **Đổi giờ hợp lệ (`09:00–10:00` → `10:30–11:30`)**:
   - Khởi động server (`npm run server`) và gọi `PATCH /api/bookings/1/reschedule` với `{"startTime":"10:30","endTime":"11:30"}`.
   - Kỳ vọng response HTTP `200`, `booking.id` là `4` (ID mới khác `1`), `startTime: "10:30"`, `endTime: "11:30"`.
   - Chạy `npm run show:bookings` → tổng số dòng **tăng từ 3 lên 4**:
     - Dòng `id=1` vẫn giữ nguyên `09:00–10:00` và có `cancelled_at` khác `null` (ISO-8601).
     - Dòng `id=4` có cùng `room_id=1`, `owner='Nam'`, `title='Họp nhóm tuần'`, `date='2026-12-14'`, giờ mới `10:30–11:30`, `cancelled_at = null`.
   - Gọi `GET /api/bookings?owner=Nam` → chỉ trả 2 lịch đang hoạt động (`id=4` và `id=2`), **không** trả dòng `id=1` đã hủy.
   - Gọi lại `PATCH /api/bookings/1/reschedule` trên dòng cũ đã hủy → trả `404`.
   - Kiểm tra đổi giờ nối tiếp chồng một phần lên chính nó (ví dụ `PATCH /api/bookings/4/reschedule` sang `11:00–12:00`) → trả `200`, tạo dòng mới `id=5`, đánh dấu hủy dòng `id=4` (`cancelled_at != null`).
4. **Kiểm tra trường hợp đổi sang giờ bị trùng (BẮT BUỘC)**:
   - Tạo thêm một lịch khác cùng phòng (`roomId: 1`, `date: '2026-12-14'`, `startTime: '15:00'`, `endTime: '16:00'`) qua `POST /api/bookings` → trả `201`.
   - Thử đổi giờ lịch đang hoạt động của Nam (ví dụ `id=5`) sang khung giờ trùng `15:30–16:30` (hoặc `15:00–16:00`) qua `PATCH /api/bookings/5/reschedule`.
   - Kỳ vọng response HTTP `409` `{error: 'Phòng đã có người đặt trong giờ này'}`.
   - Chạy `npm run show:bookings` → **số dòng không tăng**, dòng `id=5` vẫn giữ nguyên giờ cũ và `cancelled_at = null` (không bị hủy nhầm), lịch `15:00–16:00` không bị ảnh hưởng.
5. **Kiểm tra đặt lại khung giờ cũ đã được giải phóng**:
   - Gọi `POST /api/bookings` đặt lại `roomId: 1`, `date: '2026-12-14'`, `startTime: '09:00'`, `endTime: '10:00'` → trả `201` (vì dòng `id=1` đã có `cancelled_at` nên không còn chặn phòng).
