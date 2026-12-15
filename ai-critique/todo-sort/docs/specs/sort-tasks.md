# Spec: sắp xếp danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Trần Đức (phản biện) · Trạng thái: đã sửa, chờ duyệt
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc `#1` đến `#6`, trong đó `#4` có `due_date: null`). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự.
1. Xếp theo hạn, hạn sớm trước (việc `due_date: null` như `#4` đứng cuối): `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, việc `#1`, `#2`, `#5`, `#3`, `#6`, `#4`.
2. Xếp theo hạn, hạn muộn trước (việc `due_date: null` như `#4` vẫn đứng cuối): `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, việc `#6`, `#3`, `#5`, `#2`, `#1`, `#4`.
3. Xếp theo tên (so sánh theo tiếng Việt, từ A đến Z): `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, việc `#2`, `#1`, `#4`, `#3`, `#5`, `#6`.
4. Kết hợp `sort=due_date` với lọc `done=false`: `node scripts/try-request.js GET "/tasks?sort=due_date&done=false"` → HTTP 200, việc `#2`, `#5`, `#3`, `#6`, `#4`.
5. Giá trị `sort` không hợp lệ trả lỗi 400: `node scripts/try-request.js GET "/tasks?sort=priority"` → HTTP 400, mã lỗi `INVALID_QUERY`.
6. Không gửi `sort`: `node scripts/try-request.js GET /tasks` → HTTP 200, giữ nguyên thứ tự gốc: việc `#1`, `#2`, `#3`, `#4`, `#5`, `#6`.
7. Không ảnh hưởng phần cũ: `npm run check` → `Kiểm tên: 0 lỗi.`; `npm test` → qua hết 6 test cũ; `git status --short data/` không in gì.

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt
- Tham số `sort` nhận ba giá trị: `due_date`, `-due_date`, `title` (dấu trừ là xếp ngược, lời Hà).
- Việc chưa có hạn (`due_date: null`) luôn đứng cuối khi xếp theo `due_date` hoặc `-due_date`.
- Không gửi `sort` thì giữ thứ tự như hiện nay (lời chị Linh).

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn; dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.
