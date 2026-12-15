# Plan: Tìm kiếm và lọc danh sách việc cho GET /tasks

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Thêm hàm chuẩn hóa chuỗi và kiểm tra query trong `src/utils/input.js`

**Files:**
- Modify: `src/utils/input.js`
- Test: `test/tasks.test.js`

**Interfaces:**
- Produces: `normalizeSearchText(text) -> string`, `validateTaskQuery(query) -> { ok, errorCode, message, filters }`.

- [ ] **Step 1: Viết `normalizeSearchText` và `validateTaskQuery` trong `src/utils/input.js`**

  Chuẩn hóa chuỗi tìm kiếm (bỏ dấu tiếng Việt bằng `NFD`, chuyển `đ/Đ` sang `d/D`, chữ thường, gộp khoảng trắng thừa và `trim`). Kiểm tra danh sách tham số cho phép (`q`, `assignee_id`, `done`, `due_from`, `due_to`); nếu có tham số lạ như `foo=bar` hoặc sai định dạng (`done`, `assignee_id`, `due_from=2026-13-01`, `due_to`), trả về `{ ok: false, errorCode: 'INVALID_QUERY', ... }`.

- [ ] **Step 2: Kiểm tra đơn vị cho `normalizeSearchText` và `validateTaskQuery`**

  Run: `node -e "const { normalizeSearchText, validateTaskQuery } = require('./src/utils/input'); console.log(normalizeSearchText('  Đăng   Nhập '), validateTaskQuery(new URLSearchParams('foo=bar')).errorCode);"`
  Expected: `dang nhap INVALID_QUERY`, mã thoát 0

### Task 2: Tích hợp tìm kiếm theo `q` và lọc theo `assignee_id`, `done`, `due_from`, `due_to` vào `src/routes/tasks.js`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `normalizeSearchText`, `validateTaskQuery` từ `src/utils/input.js` (Task 1), `isValidDate` từ `src/utils/date.js`.
- Produces: nhánh lọc và tìm kiếm trong `handleListTasks(req, res, params, query)`.

- [ ] **Step 1: Cập nhật `handleListTasks` trong `src/routes/tasks.js`**

  Gọi `validateTaskQuery(query)`; nếu không hợp lệ thì gọi `sendError(res, 400, 'INVALID_QUERY', ...)`. Lọc lần lượt theo kiểu AND: `q` (chuỗi rỗng `q=` thì bỏ qua; khớp chuỗi con trên `normalizeSearchText(task.title)`), `assignee_id`, `done`, `due_from` và `due_to` (loại việc có `due_date === null`).

- [ ] **Step 2: Kiểm tra các truy vấn `GET /tasks` bằng `try-request.js`**

  Run: `node scripts/try-request.js GET "/tasks?q=dang+nhap"`
  Expected: HTTP 200, trả về các việc `#1`, `#5`

  Run: `node scripts/try-request.js GET "/tasks?q=DANG+NHAP"`
  Expected: HTTP 200, trả về các việc `#1`, `#5`

  Run: `node scripts/try-request.js GET "/tasks?q=%20%20bao%20%20cao%20%20"`
  Expected: HTTP 200, trả về việc `#3`

  Run: `node scripts/try-request.js GET "/tasks?q="`
  Expected: HTTP 200, trả về đủ 6 việc (`#1`, `#2`, `#3`, `#4`, `#5`, `#6`)

### Task 3: Bổ sung test tích hợp và kiểm tra các trường hợp kết hợp, biên, báo lỗi

**Files:**
- Modify: `test/tasks.test.js`

**Interfaces:**
- Consumes: `GET /tasks?...` từ `src/routes/tasks.js` (Task 2).
- Produces: bộ test cho tìm kiếm không dấu, khoảng trắng, tham số rỗng, kết hợp AND, khoảng hạn, mảng rỗng, và lỗi 400 `INVALID_QUERY`.

- [ ] **Step 1: Thêm test case vào `test/tasks.test.js`**

  Kiểm tra đầy đủ các trường hợp trong spec, bao gồm lọc kết hợp, khoảng hạn loại `due_date: null`, không có kết quả trả `[]`, và tham số lạ/ngày sai trả HTTP 400 `INVALID_QUERY`.

- [ ] **Step 2: Chạy kiểm tra các trường hợp kết hợp, biên và lỗi**

  Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&done=false"`
  Expected: HTTP 200, trả về các việc `#2`, `#3`

  Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
  Expected: HTTP 200, trả về các việc `#2`, `#3`, `#5`

  Run: `node scripts/try-request.js GET "/tasks?q=khongtontai"`
  Expected: HTTP 200, trả về `[]`

  Run: `node scripts/try-request.js GET "/tasks?foo=bar"`
  Expected: HTTP 400, mã lỗi `INVALID_QUERY`

  Run: `node scripts/try-request.js GET "/tasks?due_from=2026-13-01"`
  Expected: HTTP 400, mã lỗi `INVALID_QUERY`

### Task 4: Cập nhật tài liệu hợp đồng `docs/api.md` và kiểm tra hồi quy

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: các tham số `q`, `assignee_id`, `done`, `due_from`, `due_to` đã chốt ở Task 2.
- Produces: dòng mô tả `GET /tasks` cập nhật trong `docs/api.md`.

- [ ] **Step 1: Cập nhật bảng `GET /tasks` trong `docs/api.md`**

  Bổ sung mô tả các tham số truy vấn `q`, `assignee_id`, `done`, `due_from`, `due_to` và mã lỗi `400 INVALID_QUERY`.

- [ ] **Step 2: Chạy kiểm tra quy ước tên và toàn bộ test**

  Run: `npm run check`
  Expected: 0 lỗi, mã thoát 0

  Run: `npm test`
  Expected: qua hết toàn bộ test cũ và mới, mã thoát 0
