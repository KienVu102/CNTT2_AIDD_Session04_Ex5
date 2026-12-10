# Nhật ký Bài 5: giao yêu cầu `rename` cho agent

- Họ tên: Vũ Đình Kiên
- Lớp: CNTT2
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Không chạy được Antigravity, làm theo phương án dự phòng của phiếu (tự thêm hàm `rename` vào `todo.js` theo mẫu hàm `done`)
- Cài đặt hỏi trước đã bật: Không áp dụng (không dùng agent)
- Ngày làm: 10/12/2026

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | Trước khi thêm `rename`: 5/9 (bình thường). Sau khi thêm: 9/9 đạt, không có tình huống hỏng |
| Diff | `git status --short`, `git diff --stat` | Chỉ ` M todo.js` bị đổi (16 dòng thêm, 2 dòng sửa); không có tệp lạ |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"`, `node todo.js list` | In `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`; `list` hiện `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo cho khách`. Chạy thêm `rename abc X`, `rename 99 X`, `rename 1`, `rename 1 "   "`: đều in một dòng lý do, mã thoát 1 |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Chỉ đúng một dòng đổi: `-#2 [ ] Gửi lịch demo` thành `+#2 [ ] Gửi lịch demo cho khách`; dòng #1 không đổi |

## 2. Quyết định (Chặng 7)

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `rename` mới theo mẫu hàm `done`, chỉ đổi `task.title` | Giữ | Số và trạng thái `done` của việc giữ nguyên (`list` vẫn `#2 [ ]`); kiểm tra 3, 4 và 5 đều đạt |
| Tên mới nhiều từ nối bằng `args.slice(1).join(' ')` | Giữ | `kiem_tra.js` tình huống 5 đạt: không cần dấu nháy vẫn nhận đủ tên |
| Bốn trường hợp lỗi đều dùng `fail(...)` | Giữ | Mỗi lệnh lỗi in đúng một dòng, mã thoát 1; `kiem_tra.js` tình huống 6 đến 9 đạt, dữ liệu không đổi |
| Dòng cách dùng (usage) có thêm `rename <số> <tên mới>` | Giữ | Chỉ là thông báo hướng dẫn; tình huống 1 (lệnh cũ) vẫn đạt |
| Không có tệp thừa, dòng debug hay hàm không dùng | Giữ | `git status --short` chỉ báo ` M todo.js`; diff chỉ có hàm `rename`, bảng lệnh và dòng usage |

## 3. Số liệu

- Số lượt em gửi cho agent: 0 (không dùng Antigravity, tự làm theo phương án dự phòng)
- Bộ kiểm tra ngay khi agent báo xong: không áp dụng (trước khi thêm `rename` là 5/9)
- Bộ kiểm tra sau khi em xử lý: 9/9
- Agent có sửa tệp nào ngoài `todo.js` không: không áp dụng, chỉ `todo.js` bị đổi
- Em đã sửa khung yêu cầu sau khi commit không (đáng ra không): Không, `YEU_CAU.md` giữ nguyên từ commit `Yêu cầu: lệnh rename`
