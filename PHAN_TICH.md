# Phân tích và thiết kế: Quay lại, Tiến tới VnExpress

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bài đang đọc | Lựa chọn `1` (`str`) | `Đang đọc: <mã>` | Không có bẫy đặc biệt |
| 2. Mở bài | Lựa chọn `2` (`str`), mã bài `text` (`str`, vd: `a201`, `A202`) | `Đang đọc: <mã>` (xóa `forward` — Bẫy 1) | Bẫy 5 (sai dạng): `Lỗi: Mã bài phải có dạng A và 3 chữ số`<br>Bẫy 5 (trùng bài đang đọc): `Lỗi: Bạn đang đọc bài <mã>` |
| 3. Quay lại | Lựa chọn `3` (`str`) | `Đang đọc: <mã>` (đẩy bài cũ vào `forward`, pop từ `back` — Bẫy 3) | Bẫy 5 (hết lịch sử lùi): `Lỗi: Không có bài để quay lại` |
| 4. Tiến tới | Lựa chọn `4` (`str`) | `Đang đọc: <mã>` (đẩy bài cũ vào `back`, pop từ `forward` — Bẫy 3) | Bẫy 5 (hết lịch sử tới): `Lỗi: Không có bài để tiến tới` |
| 5. Xem lịch sử | Lựa chọn `5` (`str`), menu phụ `1` hoặc `2` (`str`) | Danh sách mã bài (bài sẽ tới trước đứng trước); rỗng thì `(trống)` — không đổi `back`, `forward` (Bẫy 4) | Bẫy 5 (menu phụ sai): `Lỗi: Lựa chọn không hợp lệ (chọn 1-2)` |
| 6. Thoát | Lựa chọn `6` (`str`) | `Tạm biệt!` (thoát vòng lặp) | Bẫy 5 (menu chính sai): `Lỗi: Lựa chọn không hợp lệ (chọn 1-6)` |

## 2. Luồng chương trình

1. Khởi tạo `reader = Reader()` (`current = "A100"`, `back = deque(maxlen=5)`, `forward = []`).
2. Lặp vô hạn hiển thị `show_menu()` và đọc `choice`:
   - `1`: in `Đang đọc: {reader.current}`.
   - `2`: đọc `text`, gọi `visit(reader, text)`. Chuẩn hóa qua `check_code(text)`, báo `ValueError` nếu sai dạng hoặc trùng `reader.current`; nếu hợp lệ thì `back.append(current)`, `current = code`, `forward.clear()`.
   - `3`: gọi `go_back(reader)`. Nếu `back` rỗng báo `ValueError("Không có bài để quay lại")`; ngược lại `forward.append(current)`, `current = back.pop()`.
   - `4`: gọi `go_forward(reader)`. Nếu `forward` rỗng báo `ValueError("Không có bài để tiến tới")`; ngược lại `back.append(current)`, `current = forward.pop()`.
   - `5`: hỏi menu phụ (`1`: `history(reader, "back")`, `2`: `history(reader, "forward")`). Không sửa `back`/`forward`. Rỗng thì in `(trống)`.
   - `6`: in `Tạm biệt!` và thoát.
   - Khác `1..6`: in `Lỗi: Lựa chọn không hợp lệ (chọn 1-6)`.

## 3. Trạng thái sau từng thao tác

| Thao tác | current | back (cũ -> mới) | forward (đáy -> đỉnh) |
|---|---|---|---|
| Khởi tạo `Reader()` | `A100` | `[]` | `[]` |
| `go_back` (lỗi) | `A100` | `[]` | `[]` |
| `visit("a201")` | `A201` | `[A100]` | `[]` |
| `visit("A202")` | `A202` | `[A100, A201]` | `[]` |
| `visit("A202")` (lỗi trùng) | `A202` | `[A100, A201]` | `[]` |
| `go_back` | `A201` | `[A100]` | `[A202]` |
| `visit("A301")` (Bẫy 1) | `A301` | `[A100, A201]` | `[]` |

## 4. deque(maxlen) và Big-O

- Khi `back` đã đủ `MAX_BACK = 5` phần tử và gọi `append(x)`, `deque(maxlen=5)` tự động đẩy phần tử đầu trái (bài cũ nhất) ra trong $O(1)$ rồi ghi `x` vào cuối phải, luôn giữ bài vừa đọc và không cần cắt mảng thủ công.
- Dùng `list.pop(0)` để cắt lịch sử vừa tốn $O(n)$ (dịch chuyển toàn bộ phần tử còn lại) vừa dễ sai chỉ số khi xóa nhầm bài gần nhất.

| Thao tác | `deque(maxlen=5)` (`back`) | `list` stack (`forward`) |
|---|---|---|
| `append` (thêm cuối / đẩy đỉnh) | $O(1)$ | $O(1)$ amortized |
| `pop` (lấy gần nhất / đỉnh) | $O(1)$ | $O(1)$ |
| `clear` | $O(1)$ | $O(1)$ |
| `history` (duyệt đảo để in) | $O(k)$ với $k \le 5$ | $O(m)$ |