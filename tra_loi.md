| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
| :--- | :--- | :--- | :--- |
| `src/filters.js` | Giữ | Đổi tên trường ngày hạn từ `due` thành `dueDate` đúng yêu cầu của chị Linh và Nam. | `git diff src/filters.js`<br>`git add src/filters.js` |
| `src/tasks.js` | Giữ | Đổi tên trường ngày hạn từ `due` thành `dueDate` đúng yêu cầu, giữ bộ test qua 4/4. | `git diff src/tasks.js`<br>`git add src/tasks.js` |
| `package.json` | Bỏ | Agent tự ý thêm `"version": "1.0.1"` ngoài phạm vi đổi tên trường `dueDate`. | `git diff package.json`<br>`git restore package.json` |
| `src/app.js` | Bỏ | Agent sửa thêm dòng trống thừa ngoài phạm vi yêu cầu. | `git diff src/app.js`<br>`git restore src/app.js` |
| `src/tasks.backup.js` | Bỏ | Tệp tạo thêm (`??`) ngoài yêu cầu, không thuộc phạm vi đổi tên trường. | `git status --short --ignored`<br>`Remove-Item src/tasks.backup.js` |
| `data/tasks.json` | Giữ | Dữ liệu công việc thật của nhóm nằm ngoài Git (`!! data/`), giữ nguyên vẹn. | `git status --short --ignored` |