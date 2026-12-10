# Yêu cầu cho lệnh `rename`

Họ tên: Vũ Đình Kiên
Lớp: CNTT2

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` vào app Todo, để đổi tên một việc đã có.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal, gọi bằng `node todo.js <lệnh>`. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục với `todo.js`. Mỗi việc có số riêng, tên và trạng thái xong / chưa xong; khi `list` mỗi việc in dạng `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`. Khi lệnh không làm được, app in một dòng lý do rồi thoát với mã 1 và giữ nguyên dữ liệu (xem cách lệnh `done` đang xử lý lỗi).

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm, chỉ dùng mô-đun có sẵn của Node. Không đổi cách lưu của `todos.json`. Lệnh `rename` chỉ đổi tên đúng việc được chỉ định; số và trạng thái xong / chưa xong của việc đó và mọi việc khác giữ nguyên. Khi lỗi chỉ in đúng một dòng lý do, thoát mã 1 và không ghi gì vào `todos.json`. Không in thêm dòng nào ngoài mẫu, không thêm tệp mới. Ba lệnh cũ `add`, `list`, `done` giữ nguyên hành vi.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp": `node todo.js rename 1 "Đặt phòng họp cho khách"` in đúng `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng họp cho khách`, sau đó `node todo.js list` hiện `#1 [ ] Đặt phòng họp cho khách`.
- Tên mới nhiều từ không cần dấu nháy, và trạng thái cùng việc khác giữ nguyên: với #1 đã xong và #2 chưa xong, `node todo.js rename 1 Gửi lịch demo` làm `node todo.js list` hiện `#1 [x] Gửi lịch demo` còn #2 không đổi.
- Số không hợp lệ hoặc không có trong danh sách: `node todo.js rename abc X` và `node todo.js rename 99 X` (khi chưa có #99) mỗi lệnh in đúng một dòng nêu lý do, thoát mã 1 (kiểm bằng `echo $?`), `todos.json` không đổi.
- Thiếu tên mới: `node todo.js rename 1` in đúng một dòng nêu lý do, thoát mã 1, `todos.json` không đổi.
- Tên mới rỗng: `node todo.js rename 1 "   "` in đúng một dòng nêu lý do, thoát mã 1, `todos.json` không đổi.
- Lệnh cũ: `node todo.js add "A"`, `node todo.js list`, `node todo.js done 1` in đúng như trước khi thêm `rename`.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
