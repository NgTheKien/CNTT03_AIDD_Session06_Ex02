# Quy ước dự án device-api

## Lệnh
- Mở API cục bộ tại http://localhost:3000/devices: `npm start`
- Chạy toàn bộ test: `npm test`
- Chạy kiểm tra đầy đủ (test và kiểm tên quy ước): `npm run check`
- Chạy riêng kiểm tên: `node scripts/check_names.js`

## Cấu trúc thư mục
- `src/server.js`: khởi tạo HTTP server và bảng `routes` (đường dẫn cố định đặt trước đường dẫn có `:code`).
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/lib/text.js`: hàm dùng chung xử lý mã và tên (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: hàm trả JSON chuẩn (`reply`, `replyError`, `readBody`).
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị (`readDevices`).
- `data/devices.json`: sổ mượn thiết bị thật của nhóm.
- `scripts/check_names.js`: script kiểm tên tệp, đường dẫn route và tên hàm xử lý.
- `test/`: bộ test (`test/devices.test.js`, `test/text.test.js`, `test/start_server.js`).

## Quy ước code
- Tên tệp chữ thường nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `devices.test.js` (không dùng camelCase hoặc gạch ngang).
- Đường dẫn route chữ thường nối bằng dấu gạch ngang `-`, ví dụ `/devices/:code/borrow` (không viết hoa giữa chừng).
- Hàm xử lý route đặt tên bắt đầu bằng `on` (ví dụ `onListDevices`), viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`.
- Chuẩn hóa mã, xếp mã và so tên dùng hàm có sẵn `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không viết lại hàm mới.
- Trả phản hồi gọi `reply` (`{ "ok": true, "data": ... }`) và `replyError` (`{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`.

## Không được làm
- Không sửa tay hoặc để code thử nghiệm ghi vào `data/devices.json`: đây là sổ mượn thật của nhóm (test đã tự chép ra thư mục tạm).
- Không sửa `scripts/check_names.js` để qua kiểm tra: sai tên thì phải sửa tên trong mã nguồn.
- Không cài thêm gói npm ngoài: dự án viết bằng Node thuần, không dùng thư viện bên ngoài.
- Không tự commit trong repo: để Nam đọc diff xong mới commit.
