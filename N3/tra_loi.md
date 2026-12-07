# Bài N3: Giữ phần đúng phạm vi, bỏ phần thừa

## 1. Bảng quyết định từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ (commit) | Tệp đang được git theo dõi bị sửa (`M`): đổi tên trường `due` thành `dueDate` ở cả 3 việc (`T1`, `T2`, `T3`). Đúng phạm vi yêu cầu đổi tên trường ngày hạn. | `git add src/tasks.js src/filters.js`<br>`git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/filters.js` | Giữ (commit) | Tệp đang được git theo dõi bị sửa (`M`): đổi `t.due < today` thành `t.dueDate < today` trong hàm `overdue`. Đúng phạm vi yêu cầu để khớp với `src/tasks.js` và giúp 4/4 test qua. | `git add src/tasks.js src/filters.js`<br>`git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/app.js` | Bỏ (khôi phục) | Tệp đang được git theo dõi bị sửa (`M`): agent tự thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');`, nằm ngoài phạm vi công việc được giao. | `git restore src/app.js package.json` |
| `package.json` | Bỏ (khôi phục) | Tệp đang được git theo dõi bị sửa (`M`): agent tự thêm trường `"version": "1.0.1",`, nằm ngoài phạm vi công việc được giao. | `git restore src/app.js package.json` |
| `src/tasks.backup.js` | Bỏ (xóa) | Tệp mới chưa được git theo dõi (`??`): bản sao lưu cũ của `src/tasks.js` do agent tự tạo thêm. Đã có lịch sử commit của git để quay lui nên tệp này thừa; `git restore` không xóa được tệp untracked nên cần xóa đích danh đúng tệp (không dùng lệnh xóa rộng như `git clean -fdx` để tránh mất dữ liệu ngoài git). | `rm src/tasks.backup.js` |
| `data/tasks.json` | Giữ nguyên (ngoài git) | Dữ liệu danh sách việc thật của nhóm, thuộc thư mục bị `.gitignore` bỏ qua (`!! data/`). Vì nằm ngoài git nên nếu bị xóa thì git không thể khôi phục lại. | Không sửa, không xóa (chỉ kiểm tra bằng `git status --short --ignored` và `git check-ignore -v data/tasks.json`) |

## 2. Quy trình kiểm tra và kết quả cuối

1. **Xem thay đổi trước khi xử lý:** chạy `git status --short --ignored` và `git diff` để phân loại từng tệp đã sửa (`M`), tệp mới ngoài git (`??`), và thư mục bị bỏ qua (`!! data/`).
2. **Xử lý theo phạm vi:** khôi phục riêng 2 tệp sửa thừa bằng `git restore src/app.js package.json` (không dùng `git restore .` để tránh mất phần đổi tên hợp lệ), xóa tệp backup bằng `rm src/tasks.backup.js`, rồi stage và commit riêng `src/tasks.js` và `src/filters.js`.
3. **Kiểm tra lại sau khi commit:**
   - `git show --stat HEAD`: đúng 2 tệp `src/filters.js` và `src/tasks.js`, thông điệp `Đổi tên trường ngày hạn thành dueDate`.
   - `git status --short --ignored`: chỉ còn `!! data/` (`data/tasks.json` còn nguyên).
   - `npm test`: `# tests 4`, `# pass 4`, `# fail 0`.

