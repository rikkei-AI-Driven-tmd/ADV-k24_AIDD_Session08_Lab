# Spec: Tìm kiếm và lọc danh sách việc cho GET /tasks

Ngày: 16/12/2026 · Người viết: Trần Đức & Agent · Người duyệt: Trần Đức · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là người dùng app quản lý việc của nhóm (Hà và chị Linh), mình muốn tìm kiếm theo tên việc và lọc theo người phụ trách, trạng thái xong/chưa xong, và khoảng hạn trên `GET /tasks`, để nhanh chóng tìm đúng việc cần theo dõi trên màn hình "Việc của nhóm".

## Tiêu chí chấp nhận
Chạy ở thư mục `todo-api`, dữ liệu là `data/tasks.json` hiện có (việc `#1` đến `#6`). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về (hoặc mã lỗi).

1. Tìm không dấu (gõ `"dang nhap"` khớp tên có dấu): `node scripts/try-request.js GET "/tasks?q=dang+nhap"` → HTTP 200, trả về các việc `#1`, `#5`.
2. Tìm không phân biệt hoa thường (Caps Lock): `node scripts/try-request.js GET "/tasks?q=DANG+NHAP"` → HTTP 200, trả về các việc `#1`, `#5`.
3. Tìm có khoảng trắng thừa ở đầu, cuối và giữa hai chữ: `node scripts/try-request.js GET "/tasks?q=%20%20bao%20%20cao%20%20"` → HTTP 200, trả về việc `#3`.
4. Tham số tìm kiếm rỗng trả đủ danh sách như chưa tìm: `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, trả về đủ 6 việc (`#1`, `#2`, `#3`, `#4`, `#5`, `#6`).
5. Kết hợp nhiều bộ lọc (AND) theo người phụ trách và trạng thái: `node scripts/try-request.js GET "/tasks?assignee_id=2&done=false"` → HTTP 200, trả về các việc `#2`, `#3`.
6. Lọc theo khoảng hạn `due_from` và `due_to` (việc `due_date: null` như `#4` không lọt vào kết quả): `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, trả về các việc `#2`, `#3`, `#5`.
7. Không có kết quả khớp trả mảng rỗng: `node scripts/try-request.js GET "/tasks?q=khongtontai"` → HTTP 200, trả về `[]` (mảng rỗng).
8. Gửi tham số lạ không hỗ trợ trả lỗi 400: `node scripts/try-request.js GET "/tasks?foo=bar"` → HTTP 400, mã lỗi `INVALID_QUERY`.
9. Gửi định dạng ngày không hợp lệ cho `due_from` trả lỗi 400: `node scripts/try-request.js GET "/tasks?due_from=2026-13-01"` → HTTP 400, mã lỗi `INVALID_QUERY`.
10. Không ảnh hưởng phần cũ và quy ước tên: `npm run check` → 0 lỗi; `npm test` → qua hết 6 test cũ.

## Ngoài phạm vi
- Tìm kiếm theo tên người phụ trách trong ô tìm `q` (để lần sau).
- Sắp xếp hoặc chia trang (pagination) cho danh sách kết quả `GET /tasks`.
- Thay đổi cấu trúc JSON của từng việc trả về.

## Ràng buộc & Cập nhật tài liệu
- Cập nhật bảng `GET /tasks` trong `docs/api.md` với các tham số `q`, `assignee_id`, `done`, `due_from`, `due_to` và mã lỗi `400 INVALID_QUERY`.
- Giữ nguyên cấu trúc và thứ tự danh sách gốc từ `data/tasks.json`.
