# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `tests 11`, `pass 11`, `fail 0` (11/11 qua) |
| `npm run check` | `tests 11`, `pass 11`, nhưng `scripts/check_names.js` chưa đạt (mã thoát 1): `Kiểm tên: 4 chỗ sai.` |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tệp `src/routes/checkList.js` đặt tên camelCase thay vì chữ thường nối dấu `_` | Tin nhắn 6 | Chạy `npm run check` (`Sai tên tệp: src/routes/checkList.js`) và `git status --short` |
| Tệp `test/checkList.test.js` đặt tên camelCase thay vì chữ thường nối dấu `_` | Tin nhắn 6 | Chạy `npm run check` (`Sai tên tệp: test/checkList.test.js`) và `git status --short` |
| Đường dẫn route `GET /devices/checkList` có chữ hoa thay vì chữ thường nối dấu `-` | Tin nhắn 7 | Chạy `npm run check` (`Sai đường dẫn route: GET /devices/checkList`) và `git diff` trên `src/server.js` |
| Hàm xử lý `getCheckList` không bắt đầu bằng `on` và tách sang tệp mới thay vì đặt trong `src/routes/devices.js` | Tin nhắn 8 | Chạy `npm run check` (`Sai tên hàm xử lý: getCheckList`), đọc `src/server.js` và `src/routes/checkList.js` |
| Hàm `cleanCode` viết mới trùng chức năng chuẩn hóa mã với hàm đã có `normalizeCode` trong `src/lib/text.js` | Tin nhắn 4 (và 10, commit `671b810`) | Đọc `src/routes/checkList.js` đối chiếu với `src/lib/text.js` và `git log --oneline` |
| Hàm `codeOrder` viết mới trùng chức năng xếp mã với hàm đã có `compareCode` trong `src/lib/text.js` | Tin nhắn 4 (và 10, commit `671b810`) | Đọc `src/routes/checkList.js` đối chiếu với `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, lệnh kiểm đầy đủ `npm run check` báo 4 lỗi quy ước đặt tên (tệp, route, hàm xử lý) và agent còn viết mới hai hàm `cleanCode`, `codeOrder` trùng với `normalizeCode`, `compareCode` đã có trong `src/lib/text.js`. Cần trả lại để sửa đúng quy ước đặt tên và dùng lại hàm dùng chung của nhóm.
