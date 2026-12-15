# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Trần Đức
- Lớp: ADV-k24
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 16/12/2026

## 1. Nhật ký brainstorm

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Ô tìm kiếm `q` tìm trong những trường nào và xử lý chữ hoa/thường, không dấu, khoảng trắng thừa ra sao? | Câu mở | Chỉ tìm theo tên việc (`title`), gõ một phần tên là ra; hỗ trợ không dấu, không phân biệt hoa/thường, bỏ khoảng trắng thừa ở đầu/cuối và giữa hai chữ. | Lời Hà & Lời chị Linh |
| 2 | Cần những bộ lọc nào ngoài `done`, và khi bật nhiều bộ lọc cùng lúc thì kết hợp kiểu AND hay OR? | Lựa chọn | Lọc theo `assignee_id`, `done`, và hạn (`due_from`, `due_to`). Khi bật nhiều nút cùng lúc thì kết hợp AND (thỏa hết các điều kiện đang bật); việc `due_date: null` không lọt vào lọc theo hạn. | Lời Hà & Lời chị Linh |
| 3 | Khi ô tìm rỗng (`?q=`), không có kết quả, hoặc gửi tham số lạ server không hiểu thì xử lý thế nào? | Câu mở | `?q=` rỗng thì coi như không tìm (trả cả danh sách); không có kết quả trả HTTP 200 mảng rỗng `[]`; gửi tham số lạ hoặc sai định dạng ngày trả HTTP 400 `INVALID_QUERY`. | Lời Hà |
| 4 | Đề xuất phương án: thêm hàm lọc tách dấu/lọc trong `src/utils/input.js` và nối vào `handleListTasks` ở `src/routes/tasks.js`, giữ nguyên thứ tự danh sách, không chia trang hay sắp xếp; ghi bảng tham số vào `docs/api.md`? | Cách làm | Đồng ý phương án này; chưa cần sắp xếp hay chia trang, giữ nguyên dạng mảng việc của `GET /tasks`. | Đồng ý đề xuất |
| 5 | Tóm tắt lại toàn bộ phạm vi và đề xuất viết spec vào `docs/specs/task-search-filter.md`. Bắt đầu viết spec được chưa? | Trình bày lại | Đúng rồi, viết spec vào `docs/specs/task-search-filter.md`, chưa viết code. | Đồng ý đề xuất |

## 2. Quyết định đã chốt

- Tham số tìm kiếm `q` chỉ tìm trong `title`, khớp chuỗi con, bỏ dấu tiếng Việt, không phân biệt hoa/thường, chuẩn hóa khoảng trắng thừa (lời Hà, lời chị Linh).
- Bộ lọc gồm `assignee_id`, `done`, `due_from`, `due_to`; bật nhiều bộ lọc kết hợp theo điều kiện AND; việc có `due_date: null` bị loại khi lọc `due_from`/`due_to` (lời Hà, lời chị Linh).
- `?q=` (hoặc tham số lọc rỗng) coi như không áp dụng điều kiện đó; không có kết quả trả HTTP 200 `[]` (lời Hà).
- Tham số query lạ (không nằm trong `q`, `assignee_id`, `done`, `due_from`, `due_to`) hoặc giá trị sai định dạng (`done`, `assignee_id`, `due_from`, `due_to`) trả HTTP 400 với mã `INVALID_QUERY` (lời Hà).
- Giữ nguyên cấu trúc phần tử trả về và thứ tự danh sách hiện có, chưa sắp xếp hay chia trang; cập nhật hợp đồng tham số vào `docs/api.md` (lời chị Linh, lời Hà).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): 7/7 mục đạt (10 tiêu chí, phủ 7/7 loại trường hợp biên)
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự rà soát đối chiếu từng tiêu chí với `data/tasks.json` (#1-#6), `requester-notes.md` và `docs/api.md`, xác nhận đủ trường hợp `due_date: null`, tham số rỗng `q=`, tham số lạ `foo=bar` trả 400 `INVALID_QUERY`.
- `node check.mjs spec <tệp spec>` sau khi sửa: 7/7 mục đạt

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: 7/7 mục đạt (4 task liên tiếp, 9/9 tiêu chí spec được kiểm)
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Không có task ôm trọn tính năng; đã tách riêng Task 1 (chuẩn hóa/validate ở `src/utils/input.js`), Task 2 (nối route `src/routes/tasks.js`), Task 3 (test tích hợp), Task 4 (cập nhật `docs/api.md` và kiểm tra hồi quy). Mỗi task đều có `Run:` và `Expected:` cụ thể.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 5 | 0 | Không |
| Plan | 2 | 0 | Không |
