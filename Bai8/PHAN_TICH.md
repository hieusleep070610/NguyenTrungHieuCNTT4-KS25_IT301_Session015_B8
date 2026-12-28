# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

| k | Cặp | Kết quả so sánh |
|---|---|---|
|0 |(75, 99) |75 >= 99 → False |
|1 |(99, 99) |99 >= 99 → True, count = 1 |
|2 |(99, 129) |	99 >= 129 → False |
|3 |(129, 149) |129 >= 149 → False |
|4 | |Lỗi |

## 2. Lỗi với giá bằng nhau

Nếu chỉ sửa phạm vi vòng lặp nhưng vẫn giữ điều kiện >=:
- List [75, 99, 99, 129, 149] có 1 cặp bị tính lệch là (99, 99).
- Chương trình trả về: Gần xếp xong: Insertion sort.


## 3. Lỗi với list một phần tử
Vì bad = 0  mà len(prices) - 1 = 0 => 0 == 0 nên chương trình trả về gợi ý đảo list sai.

## 4. Danh sách lỗi và dữ liệu làm lộ

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
|Vòng lặp duyệt vượt chỉ số |range(len(prices)) |[1]|
|Giá bằng nhau bị tính là lệch |prices[k] >= prices[k + 1]|[5, 5] |
|Thứ tự điều kiện sai |Kiểm tra đảo list trước bad == 0 |[120] |

## 5. List xếp ngược
Cần đảo list vì
- List xếp ngược chỉ cần đảo vị trí các phần tử để trở thành list tăng dần mà không dùng thuật toán sắp xếp
Đảo list có độ phức tạp O(n).
## 6. Chi phí đo trước
-count_out_of_order cần duyệt qua từng cặp kề nhau nên độ phức tạp là O(n)

So sánh với Sắp xếp chèn xử lý tốt với list xếp gần xong


## 7. Một cặp lệch mà vẫn tốn nhiều
[2, 3, 4, 5, 6, 1]
Vì 6 cặp đều sai và khi chạy tốn 9 lần so sánh

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
|[] |0 - Đã xếp |0 - Đã xếp |
|[20, 10] |1 - Xếp ngược |1 - Xếp ngược |
|[9, 1, 8, 2, 7, 3] |3 - Xáo trộn |3 - Xáo trộn |

