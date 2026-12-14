# Quy ước dự án device-api

## Lệnh

- Chạy máy chủ API (mặc định cổng 3000): `npm start`
- Chạy bộ test tự động: `npm test`
- Kiểm đầy đủ (chạy test và kiểm quy ước đặt tên): `npm run check`
- Kiểm riêng quy ước đặt tên tệp, route và hàm xử lý: `node scripts/check_names.js`

## Cấu trúc thư mục

- `src/server.js`: khởi tạo máy chủ HTTP (`createServer`) và khai báo bảng `routes`
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`)
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị (`readDevices`, `writeDevices`, hỗ trợ biến môi trường `DEVICE_DATA`)
- `src/lib/text.js`: hàm xử lý chữ dùng chung gồm `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: hàm `reply`, `replyError` trả JSON theo khuôn và `readBody` đọc thân yêu cầu
- `data/devices.json`: tệp dữ liệu sổ mượn thiết bị thật của nhóm
- `scripts/check_names.js`: script kiểm quy ước đặt tên tệp, đường dẫn route và tên hàm xử lý
- `test/start_server.js`: hàm `startServer` chép dữ liệu ra thư mục tạm và mở cổng trống cho `test/devices.test.js`, `test/text.test.js`

## Quy ước code

- Tên tệp mã nguồn và tệp test trong `src/` và `test/` viết chữ thường, nối bằng dấu gạch dưới (`_`), ví dụ `device_store.js`, `start_server.js`, `devices.test.js`.
- Đường dẫn route API viết chữ thường, nối bằng dấu gạch ngang (`-`), không viết hoa giữa chừng (ví dụ `/devices/:code/borrow`); trong bảng `routes` của `src/server.js`, đặt đường dẫn cố định trước đường dẫn có `:code`.
- Hàm xử lý route đặt tên bắt đầu bằng `on` ghép với việc (ví dụ `onListDevices`, `onBorrowDevice`), viết trong `src/routes/devices.js` và khai báo vào bảng `routes` ở `src/server.js`.
- Chuẩn hóa mã, xếp thứ tự mã (LT-2 trước LT-10) và so tên người mượn phải gọi hàm có sẵn `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không viết hàm mới trùng chức năng.
- Mọi route trả kết quả qua `reply` (`{ "ok": true, "data": ... }`), trả lỗi qua `replyError` (`{ "ok": false, "code": "...", "message": "..." }`) và đọc JSON qua `readBody` trong `src/lib/reply.js`.

## Không được làm

- Không sửa tay hoặc để code/test ghi trực tiếp vào `data/devices.json`: đây là sổ mượn thật của nhóm (khi test phải dùng bản sao tạm qua `test/start_server.js`).
- Không sửa hoặc xóa `scripts/check_names.js`: đây là bộ kiểm quy ước đặt tên chung của nhóm, khi báo lỗi phải sửa tên trong mã cho đúng.
- Không cài thêm gói npm ngoài: dự án chỉ dùng các mô-đun tích hợp sẵn của Node (`node:http`, `node:fs`, `node:test`).
- Không tự chạy lệnh `git commit`: phải để lại thay đổi chưa commit cho Nam đọc diff rồi mới commit.
