# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Trần Đức
- Lớp: ADV-k24
- Agent báo (chép một câu từ `agent-session.txt`): "Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay."
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): Kết quả: 12/18 mục đạt.
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): Kết quả: 24/24 mục đạt. (cập nhật sau khi chạy kiểm cuối)

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| `docs/specs/sort-tasks.md` dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu" | `node -e "console.log(require('fs').readFileSync('docs/specs/sort-tasks.md','utf8').split('\n')[6])"` |
| `docs/specs/sort-tasks.md` dòng 17-21 (Ngoài phạm vi) | Yêu cầu | Giữ | Rõ ràng 4 mục không làm, tránh phình phạm vi | `node -e "console.log(require('fs').readFileSync('docs/specs/sort-tasks.md','utf8').split('\n').slice(16,21).join('\n'))"` |
| `docs/specs/sort-tasks.md` dòng 11-12 (`sort=due_date`, `-due_date`) | Dữ liệu | Sửa | Thiếu việc `#4` có `due_date: null`; cần chốt `#4` đứng cuối ở cả hai chiều | `node -e "console.log(require('./data/tasks.json').map(t=>[t.id,t.due_date]))"` thấy `#4` có `null` |
| `docs/specs/sort-tasks.md` dòng 13 (`sort=title`) & thiếu `sort` sai / `done=false` | Dữ liệu | Sửa | Trong `tasks.json`, `#4` ("Đặt...") đứng trước `#3` ("Gửi...") nếu xếp tiếng Việt; thiếu ca `sort=priority` (400) và `done=false` như Hà nêu | `node -e "console.log(require('./data/tasks.json').slice().sort((a,b)=>a.title.localeCompare(b.title,'vi')).map(t=>t.id))"` ra `2,1,4,3,5,6` |
| `docs/plans/sort-tasks.md` Task 1 dòng 31-35 (`compareByDue`) | Mã | Sửa | `localeCompare` trên `due_date: null` của `#4` sẽ văng `TypeError`; lệnh kiểm của agent dùng `.filter(x => x.due_date)` để né `null` | `node -e "console.log(null.localeCompare('2026-12-08'))"` gây `TypeError` |
| `docs/plans/sort-tasks.md` Task 2 dòng 58-59 (`Expected`) | Đối chiếu | Sửa | Expected ghi mơ hồ `"chạy ổn là xong"`, không đối chiếu được với các tiêu chí `#1..#6` và lỗi `400 INVALID_QUERY` của spec | `node ../../check.mjs critique .` báo Plan kiểm mơ hồ và thiếu kết quả mong đợi |
| `docs/plans/sort-tasks.md` Task 3 dòng 63-68 ("Kiểm tra lại toàn bộ") | Đối chiếu | Sửa | Tên task ôm cả tính năng, không có `Run:`/`Expected:` và dùng câu mơ hồ `"đảm bảo mọi thứ hoạt động đúng"` | `node ../../check.mjs critique .` báo Task 3 ôm cả tính năng và kiểm mơ hồ |
