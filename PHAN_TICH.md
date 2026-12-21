# PHÂN TÍCH LỖI insert_sorted

## 1. Chạy tay mã cũ khi thêm 89 vào [49, 79, 99, 99, 149]

Sau append: [49, 79, 99, 99, 149, 89], j = 4.

| Lần | j | So sánh | Kết quả | Hành động |
|---|---|---|---|---|
| 1 | 4 | 149 >= 89 | đúng | board[5] = 149, j = 3 |
| 2 | 3 | 99 >= 89 | đúng | board[4] = 99, j = 2 |
| 3 | 2 | 99 >= 89 | đúng | board[3] = 99, j = 1 |
| 4 | 1 | 79 >= 89 | sai | dừng |

- Ô bị dịch: 4 → 5, 3 → 4, 2 → 3.
- Ô đặt giá mới: board[j + 1] = board[2] = 89.
- Giá trị trả về: j = 1 (đúng phải là 2, vì 89 nằm ở ô 2).

## 2. Chạy tay khi thêm 29

Bảng lúc đó: [49, 79, 89, 99, 99, 99, 149], sau append có 8 ô, j = 6.

- Vòng dịch 149, 99, 99, 99, 89, 79 sang phải, j giảm đến 0.
- Tại j = 0 điều kiện `j > 0` sai nên vòng dừng, không xét board[0] = 49.
- Đặt board[j + 1] = board[1] = 29, còn 49 vẫn ở ô 0 nên bảng thành [49, 29, 79, ...], hết tăng dần.
- Nguyên nhân: điều kiện `j > 0` phải là `j >= 0` để xét được ô 0.

## 3. Thêm 99 khi bảng đã có hai món 99

Bảng [49, 79, 89, 99, 99, 149], sau append j = 4.

- 99 >= 99 đúng nên dịch ô 4, j = 3; 99 >= 99 đúng nên dịch ô 3, j = 2; 89 >= 99 sai nên dừng.
- Món mới đặt ở ô 3, đứng trước hai món 99 cũ. Hàm trả về 2.
- Theo đề phải đứng sau mọi món cùng giá, tức ô 5 (trả về 5).
- Dòng gây khác biệt: `while j > 0 and board[j] >= price` ở toán tử `>=`, phải là `>`.

## 4. Vị trí trả về sai và bảng trống

- Dòng `return j` sai. Khi vòng dừng ở j, ô trống là j + 1 nên phải `return j + 1`.
- Bảng trống: sau append có 1 ô, j = len - 2 = -1, vòng không chạy, đặt board[0] = 59 đúng nhưng trả về j = -1.

## 5. Tổng số lỗi

Có 3 lỗi (3 dòng sai), dữ liệu nhỏ nhất làm lộ lỗi:

| Lỗi | Dòng | Dữ liệu nhỏ nhất |
|---|---|---|
| `j > 0` không xét ô 0 | while | board = [49], price = 29 → [49, 29] |
| `>=` làm món mới lọt trước món cùng giá | while | board = [99], price = 99, trả về 0 thay vì 1 |
| `return j` thiếu + 1 | return | board = [], price = 59 → trả về -1 |

## 6. Số phép so sánh sau khi sửa (bảng n món)

- Ít nhất: 1 phép so sánh, khi giá mới không nhỏ hơn món cuối (>= giá lớn nhất, ví dụ thêm 199 vào cuối). Bảng trống thì 0.
- Nhiều nhất: n phép so sánh, khi giá mới nhỏ hơn mọi món (thêm 29 lên đầu), vòng đi hết đến j = -1.

## 7. So với thêm vào cuối rồi Insertion sort lại cả bảng

- Insertion sort cả bảng trên dữ liệu đã xếp sẵn vẫn tốn ít nhất khoảng n phép so sánh (mỗi phần tử so một lần với phần tử trước).
- Chèn một lượt chỉ so với các món đắt hơn món mới, tốt nhất chỉ 1 phép so sánh, xấu nhất n.
- Khi bảng đã xếp sẵn, chèn một lượt rẻ hơn rõ rệt.

## 8. Năm bộ dữ liệu thử (đã chạy thật)

| Trường hợp | Bảng | Giá thêm | Vị trí mong đợi | Kết quả thật |
|---|---|---|---|---|
| Bảng trống | [] | 59 | 0 | 0, [59] |
| Rẻ nhất | [49, 79, 99] | 29 | 0 | 0, [29, 49, 79, 99] |
| Đắt nhất | [49, 79, 99] | 199 | 3 | 3, [49, 79, 99, 199] |
| Trùng giá | [49, 79, 99, 99] | 99 | 4 | 4, [49, 79, 99, 99, 99] |
| Ở giữa | [49, 79, 99] | 89 | 2 | 2, [49, 79, 89, 99] |

Chạy `python flash_sale.py` in đúng toàn bộ "Kết quả đúng cần hiển thị" của đề.
