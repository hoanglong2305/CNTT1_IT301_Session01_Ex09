# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | `str` (`"HH:MM"`) | `int` (`0..23`) | Bẫy 1 (thừa khoảng trắng): vẫn trả về giờ (09:05 -> 9). Bẫy 2 (sai định dạng/ngoài khoảng): None |
| `count_by_hour(times)` | `list[str]` | `(list[int] dài 24, int)` | Bẫy 1: đếm bình thường. Bẫy 2: tăng số dòng lỗi. Bẫy 5 (rỗng/toàn lỗi)|
| `peak_hour_message(times)` | `list[str]` | `str`: `"Giờ cao điểm: HH:00 - HH:59 (X đơn). Bỏ qua Y dòng lỗi."` | Bẫy 1–2: đếm đúng và báo số dòng lỗi. Bẫy 3 (bằng nhau): chọn giờ sớm hơn. Bẫy 4 (giờ < 10): đệm 0 (00, 08). Bẫy 5: không có đơn hợp lệ|

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Vì một ngày chỉ có 24 khung giờ cố định (0..23) và bài toán chỉ cần tổng số đơn mỗi giờ, không cần lưu từng đơn. Mỗi đơn hợp lệ chỉ tăng counts[h] += 1

Các ô khác 0 sau danh sách chạy thử:

| Giờ | Số đơn |
|---|---|
| 9 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

## 3. Các bước kiểm tra trong parse_hour

1. Kiểm tra text là str, rồi strip() khoảng trắng hai đầu.
2. Kiểm tra độ dài đúng 5 và ký tự vị trí 2 là ":".
3. Kiểm tra 2 ký tự giờ và 2 ký tự phút đều là chữ số ASCII.
4. Ép kiểu int và kiểm tra 0 <= hour <= 23, 0 <= minute <= 59.

**Lý do kiểm tra độ dài và `:` trước `int()`:** Tránh chấp nhận sai định dạng (`"9:05"`, `"12-30"`, `"+1:05"`) và tránh lỗi `IndexError`/`ValueError` làm dừng chương trình.

## 4. Mã giả của peak_hour_message

```text
counts, invalid ← count_by_hour(times)
peak_hour ← 0; max_orders ← 0
FOR h = 0 TO 23:
    IF counts[h] > max_orders:   // dùng '>' khi duyệt tăng dần -> giữ giờ sớm hơn nếu bằng nhau
        max_orders ← counts[h]
        peak_hour ← h
IF max_orders == 0:
    RETURN "Chưa có đơn hàng hợp lệ. Bỏ qua {invalid} dòng lỗi."
RETURN "Giờ cao điểm: {peak_hour:02d}:00 - {peak_hour:02d}:59 ({max_orders} đơn). Bỏ qua {invalid} dòng lỗi."
```

## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` | O(n) | O(1) |
| `peak_hour_message` | O(n) | O(1) |

So với cách lưu tất cả các giờ rồi sắp xếp:
- **Thời gian:** O(n) thay vì O(n log n).
- **Bộ nhớ phụ:** O(1) (24 ô cố định) thay vì O(n).

## 6. Thêm khung giờ vắng nhất

- **Cần thêm:** Dùng lại mảng counts 24 ô; duyệt h từ 0 đến 23, bỏ qua ô có counts[h] == 0, tìm min_orders nhỏ nhất (dùng < để ưu tiên giờ sớm hơn khi bằng nhau) rồi ghép vào thông báo.
- **Độ phức tạp:** O(n) thời gian và O(1) bộ nhớ phụ.
