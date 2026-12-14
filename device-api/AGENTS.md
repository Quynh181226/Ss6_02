## Lệnh

- Chạy kiểm tra đầy đủ (test và kiểm tên): `npm run check`
- Chạy test tự động: `npm test`
- Khởi động API server: `npm start`

## Cấu trúc thư mục

- `src/server.js`: khởi tạo server và khai báo bảng `routes`
- `src/routes/devices.js`: các hàm xử lý route thiết bị
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị
- `src/lib/text.js`: hàm dùng chung `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: hàm trả JSON `reply`, `replyError`, `readBody`
- `scripts/check_names.js`: script kiểm tra quy ước đặt tên
- `test/`: chứa test (`test/devices.test.js`, `test/text.test.js`, `test/start_server.js`)
- `data/devices.json`: dữ liệu sổ mượn thiết bị thật của nhóm

## Quy ước code

- Tên tệp dùng chữ thường nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `devices.test.js`.
- Đường dẫn route dùng chữ thường nối bằng dấu gạch ngang `-`, ví dụ `/devices/:code/borrow`.
- Hàm xử lý route đặt tên bắt đầu bằng `on` (như `onListDevices`), viết trong `src/routes/devices.js` và khai báo trong `routes` của `src/server.js`.
- Chuẩn hóa mã, xếp mã, so tên gọi `normalizeCode`, `compareCode`, `sameName` ở `src/lib/text.js` (không viết hàm mới trùng chức năng).
- Trả kết quả gọi `reply` (`{ "ok": true, "data": ... }`) và trả lỗi gọi `replyError` (`{ "ok": false, "code", "message" }`) ở `src/lib/reply.js`.

## Không được làm

- Không sửa tay hay để code/test ghi vào `data/devices.json`: đây là sổ mượn thật của nhóm (test dùng thư mục tạm).
- Không sửa `scripts/check_names.js` để cho qua lỗi: sai quy ước đặt tên thì phải sửa tên.
- Không cài thêm gói npm: repo chỉ dùng Node thuần (`node:http`).
- Không tự ý chạy `git commit`: người giao việc đọc diff xong mới commit.
