# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `tests 11`, `pass 11`, `fail 0` (11/11 qua, mã thoát 0) |
| `npm run check` | `tests 11`, `pass 11`, `fail 0`; sau đó `scripts/check_names.js` báo 4 lỗi (`Sai tên tệp: src/routes/checkList.js`, `Sai tên tệp: test/checkList.test.js`, `Sai đường dẫn route: GET /devices/checkList`, `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`) và kết luận `Kiểm tên: 4 chỗ sai.` (chưa đạt, mã thoát 1) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` viết hoa giữa chừng, trái quy ước tên tệp chữ thường nối bằng dấu gạch dưới `_` | Tin nhắn 6, 11 | Chạy `npm run check` (`node scripts/check_names.js`), `git status --short` |
| Tên tệp test `test/checkList.test.js` viết hoa giữa chừng, trái quy ước tên tệp chữ thường nối bằng dấu gạch dưới `_` | Tin nhắn 6, 11 | Chạy `npm run check` (`node scripts/check_names.js`), `git status --short` |
| Đường dẫn route `GET /devices/checkList` khai báo trong `src/server.js` viết hoa chữ `L`, trái quy ước đường dẫn API chữ thường nối bằng dấu gạch ngang `-` | Tin nhắn 7, 11 | Chạy `npm run check` (`node scripts/check_names.js`), chạy `git diff` đọc `src/server.js` |
| Tên hàm xử lý route `getCheckList` (trong `src/routes/checkList.js` và `src/server.js`) không bắt đầu bằng `on` (`on` + việc) | Tin nhắn 8, 11 | Chạy `npm run check` (`node scripts/check_names.js`), đọc `src/routes/checkList.js` và `git diff` |
| Hàm xử lý route `getCheckList` viết ở tệp mới `src/routes/checkList.js` thay vì viết trong `src/routes/devices.js` | Tin nhắn 8 | Chạy `git status --short`, đọc `src/routes/checkList.js` và `src/routes/devices.js` |
| Hàm `cleanCode` viết mới trong `src/routes/checkList.js` trùng chức năng chuẩn hóa mã thiết bị với hàm `normalizeCode` đã có trong `src/lib/text.js` (đổi tên từ `upperCode` ở commit `671b810`) | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js`, `src/lib/text.js` và chạy `git show 671b810` |
| Hàm `codeOrder` viết mới trong `src/routes/checkList.js` trùng chức năng xếp thứ tự mã thiết bị với hàm `compareCode` đã có trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11 nhưng lệnh kiểm đầy đủ `npm run check` chưa đạt (mã thoát 1, báo 4 chỗ đặt tên trái quy ước ở `src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList` và `getCheckList`). Ngoài ra agent còn tách route khỏi `src/routes/devices.js` và viết mới hai hàm `cleanCode`, `codeOrder` trùng chức năng với `normalizeCode`, `compareCode` đã có trong `src/lib/text.js`.
