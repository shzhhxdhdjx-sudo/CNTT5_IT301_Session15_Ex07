# Phân tích lỗi: bảng Flash Sale

## 1. Chạy tay thêm 89

Bảng ban đầu: `[49, 79, 99, 99, 149]`. Sau `board.append(89)` → `[49, 79, 99, 99, 149, 89]`, `j = 4`.

| *j* | *So sánh* | *Dịch?* | *board* |
| ----- | ----- | ----- | ----- |
| 4 | `board[4] >= 89` (`149 >= 89`, Đúng) | Có (`board[5] = 149`) | `[49, 79, 99, 99, 149, 149]` |
| 3 | `board[3] >= 89` (`99 >= 89`, Đúng) | Có (`board[4] = 99`) | `[49, 79, 99, 99, 99, 149]` |
| 2 | `board[2] >= 89` (`99 >= 89`, Đúng) | Có (`board[3] = 99`) | `[49, 79, 99, 99, 99, 149]` |
| 1 | `board[1] >= 89` (`79 >= 89`, Sai) | Không (dừng) | `[49, 79, 99, 99, 99, 149]` |

Đặt `board[j + 1] = board[2] = 89` → `[49, 79, 89, 99, 99, 149]`. Giá trị trả về: `j = 1` (lệch 1 so với vị trí thực tế `2`).

## 2. Thêm 29

Sau khi chèn `89` và `99` (ở mã cũ, mảng đang là `[49, 79, 89, 99, 99, 99, 149]`), `append(29)` đặt `j = 6`. Vòng lặp dịch các phần tử từ `j = 6` xuống `j = 1` sang phải, nhưng **dừng tại `j = 0`** vì điều kiện `while j > 0` không cho phép xét ô `0`. Do đó `board[0] = 49` không bị dịch và `29` được đặt ở `board[1]`, tạo ra `[49, 29, 79, 89, 99, 99, 99, 149]`.

## 3. Thêm 99 khi đã có hai món 99

Với bảng `[49, 79, 89, 99, 99, 149]` khi thêm `99`, điều kiện `board[j] >= price` làm dịch cả hai món `99` cũ sang phải và dừng ở `j = 2` (`89 >= 99` sai), nên đặt ở chỉ số `3` (trả về `2`). Theo quy tắc của đề (món mới đứng sau mọi món cùng giá đã có), `99` mới phải nằm ở chỉ số `5` (`[49, 79, 89, 99, 99, 99, 149]`). Dòng gây khác biệt: `while j > 0 and board[j] >= price:`.

## 4. Lỗi vị trí trả về

Dòng `return j` trả về chỉ số ngay trước ô trống thay vì `return j + 1`. Khi bảng trống `[]` và thêm `59`, `append(59)` đặt `j = len(board) - 2 = -1`; điều kiện `j > 0` sai nên không dịch, `board[0] = 59`, nhưng `return j` trả về `-1`.

## 5. Danh sách lỗi và dữ liệu làm lộ

| *Lỗi* | *Dòng* | *Dữ liệu làm lộ* |
| ----- | ----- | ----- |
| Thiếu biên ô `0` (`j > 0` → `j >= 0`) | `while j > 0 and ...` | `board = [49]`, `price = 29` |
| Sai quy tắc trùng giá (`>=` → `>`) | `... board[j] >= price:` | `board = [99]`, `price = 99` |
| Trả về lệch 1 (`return j` → `return j + 1`) | `return j` | `board = []`, `price = 59` |

## 6. Số phép so sánh khi thêm một món

Với bảng có `n` món:
- **Ít nhất:** `1` phép so sánh (khi `price >= board[n - 1]`, dừng ngay ở lần kiểm tra đầu; nếu `n = 0` thì `0`).
- **Nhiều nhất:** `n` phép so sánh (khi `price` nhỏ hơn toàn bộ phần tử, dịch cả `n` ô rồi dừng tại `j = -1` nhờ ngắn mạch `and`).

## 7. So với xếp lại cả bảng

Chèn một lượt chỉ duyệt phần đuôi cần dịch (tối đa `n` phép so sánh, ít hơn nhiều khi bảng gần như đã đúng thứ tự), tránh chi phí vòng lặp ngoài và kiểm tra lại các cặp đã sắp xếp từ đầu như khi gọi lại Insertion sort cho toàn bảng.

## 8. Bộ dữ liệu thử

| *Dữ liệu* | *board và vị trí mong đợi* | *Kết quả sau khi sửa* |
| ----- | ----- | ----- |
| Bảng trống: `[]`, thêm `59` | `[59]`, vị trí `0` | `[59]`, vị trí `0` |
| Giá rẻ nhất: `[49, 79, 99]`, thêm `29` | `[29, 49, 79, 99]`, vị trí `0` | `[29, 49, 79, 99]`, vị trí `0` |
| Giá đắt nhất: `[49, 79, 99]`, thêm `199` | `[49, 79, 99, 199]`, vị trí `3` | `[49, 79, 99, 199]`, vị trí `3` |
| Giá trùng: `[49, 99, 99]`, thêm `99` | `[49, 99, 99, 99]`, vị trí `3` | `[49, 99, 99, 99]`, vị trí `3` |
| Giá ở giữa: `[49, 79, 99, 149]`, thêm `89` | `[49, 79, 89, 99, 149]`, vị trí `2` | `[49, 79, 89, 99, 149]`, vị trí `2` |