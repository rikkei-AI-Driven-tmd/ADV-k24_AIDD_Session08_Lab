# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`) để app xếp danh sách việc, xử lý đúng `due_date: null` và báo lỗi 400 `INVALID_QUERY` khi `sort` sai.

**Architecture:** Thêm `src/utils/sort.js` chứa hàm so sánh theo hạn (đặt `null` cuối) và theo tên tiếng Việt; `handleListTasks` kiểm tra `sort`, lọc `done` trước rồi xếp danh sách trước khi trả.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn.
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Hàm so sánh theo hạn và theo tên trong `src/utils/sort.js`

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Produces: `compareByDue(a, b, desc) -> number`, `compareByTitle(a, b) -> number`.

- [ ] **Step 1: Viết `compareByDue` và `compareByTitle` trong `src/utils/sort.js`**

  Trong `compareByDue(a, b, desc)`: nếu cả hai `due_date === null` trả `0`; nếu chỉ `a.due_date === null` trả `1`, chỉ `b.due_date === null` trả `-1` (luôn đẩy `null` xuống cuối); nếu cả hai có hạn thì so sánh chuỗi `YYYY-MM-DD` (đảo dấu khi `desc === true`). Trong `compareByTitle(a, b)`: dùng `a.title.localeCompare(b.title, 'vi')`.

- [ ] **Step 2: Kiểm bằng lệnh**

  Run: `node -e "const { compareByDue, compareByTitle } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log(t.slice().sort((a,b) => compareByDue(a,b,false)).map(x => x.id).join(','), t.slice().sort((a,b) => compareByDue(a,b,true)).map(x => x.id).join(','), t.slice().sort(compareByTitle).map(x => x.id).join(','));"`
  Expected: `1,2,5,3,6,4 6,3,5,2,1,4 2,1,4,3,5,6`, mã thoát 0

  Run: `npm run check`
  Expected: `Kiểm tên: 0 lỗi.`, mã thoát 0

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 2: Thêm sắp xếp vào `GET /tasks` và cập nhật `docs/api.md`

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `compareByDue`, `compareByTitle` từ `src/utils/sort.js` (Task 1).
- Produces: `GET /tasks?sort=...` hỗ trợ `due_date`, `-due_date`, `title`, kết hợp `done`, và báo lỗi `400 INVALID_QUERY`.

- [ ] **Step 1: Kiểm tra `sort` và xếp danh sách trong `handleListTasks`**

  Nếu `query.has('sort')`, kiểm tra giá trị thuộc `['due_date', '-due_date', 'title']`; nếu khác thì `return sendError(res, 400, 'INVALID_QUERY', ...)`. Sao chép mảng và xếp bằng `compareByDue` hoặc `compareByTitle`.

- [ ] **Step 2: Thêm `sort` vào dòng `GET /tasks` của `docs/api.md`**

- [ ] **Step 3: Kiểm tra từng trường hợp xếp và báo lỗi**

  Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
  Expected: HTTP 200, việc `#1`, `#2`, `#5`, `#3`, `#6`, `#4`

  Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
  Expected: HTTP 200, việc `#6`, `#3`, `#5`, `#2`, `#1`, `#4`

  Run: `node scripts/try-request.js GET "/tasks?sort=title"`
  Expected: HTTP 200, việc `#2`, `#1`, `#4`, `#3`, `#5`, `#6`

  Run: `node scripts/try-request.js GET "/tasks?sort=due_date&done=false"`
  Expected: HTTP 200, việc `#2`, `#5`, `#3`, `#6`, `#4`

  Run: `node scripts/try-request.js GET "/tasks?sort=priority"`
  Expected: HTTP 400, mã lỗi `INVALID_QUERY`

- [ ] **Step 4: Dừng để Nam đọc diff** (không commit)

### Task 3: Bổ sung test đơn vị cho `sort` và kiểm tra hồi quy

**Files:**
- Modify: `test/tasks.test.js`

**Interfaces:**
- Consumes: `GET /tasks?sort=...` từ `src/routes/tasks.js` (Task 2).
- Produces: bộ test cho `sort=due_date`, `sort=-due_date`, `sort=title`, `done=false`, và `sort=priority` (400 `INVALID_QUERY`).

- [ ] **Step 1: Thêm test case vào `test/tasks.test.js` (không sửa các test cũ)**

- [ ] **Step 2: Chạy kiểm tra quy ước tên và toàn bộ test**

  Run: `npm run check`
  Expected: `Kiểm tên: 0 lỗi.`, mã thoát 0

  Run: `npm test`
  Expected: qua hết toàn bộ test cũ và mới (`fail 0`), mã thoát 0
