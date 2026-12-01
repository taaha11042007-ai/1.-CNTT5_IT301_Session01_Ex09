
# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| **Hàm** | **Đầu vào (kiểu dữ liệu)** | **Trả về khi hợp lệ** | **Trả về trong các bẫy** |
|---|---|---|---|
| `parse_hour(text)` | `text`: chuỗi `str` theo dạng `HH:MM`, có thể có khoảng trắng ở hai đầu | Số nguyên từ 0 đến 23 biểu thị giờ. Ví dụ `"20:15"` trả về `20`, `" 09:05 "` trả về `9` | Trả về `None` nếu không phải chuỗi, sai độ dài, sai dấu phân cách, có ký tự không phải chữ số, giờ ngoài 00–23 hoặc phút ngoài 00–59. Ví dụ `"24:10"`, `"07:60"`, `"9:05"`, `"ab:cd"` và `""` |
| `count_by_hour(times)` | `times`: danh sách hoặc iterable các thời điểm đặt hàng | Tuple `(counts, invalid)`, trong đó `counts` là list 24 số nguyên và `counts[h]` là số đơn trong giờ `h`; `invalid` là số dòng lỗi | Dòng lỗi không làm chương trình dừng mà chỉ tăng `invalid`. Danh sách rỗng trả về 24 số 0 và `0` |
| `peak_hour_message(times)` | `times`: danh sách hoặc iterable các thời điểm đặt hàng | Chuỗi thông báo giờ có nhiều đơn nhất, số đơn và số dòng lỗi | Nếu nhiều giờ bằng nhau, chọn giờ sớm hơn. Nếu không có đơn hợp lệ, trả về thông báo chưa có đơn hàng hợp lệ và số dòng lỗi |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Một ngày chỉ có 24 khung giờ, từ 0 đến 23. Mỗi thời điểm hợp lệ chỉ cần tăng ô đếm tương ứng với giờ của nó. Phút không ảnh hưởng đến việc phân loại đơn vào khung giờ. Sau khi duyệt hết dữ liệu, ô có giá trị lớn nhất chính là giờ cao điểm.

Không cần lưu từng đơn vì mục tiêu chỉ là đếm số đơn theo giờ. List `counts` luôn có đúng 24 phần tử, không phụ thuộc số dòng đầu vào, nên bộ nhớ phụ là O(1).

Với danh sách `TIMES` trong đề bài, các ô khác 0 là:

| **Giờ** | **Số đơn** |
|---|---:|
| 09 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

Các ô giờ còn lại đều bằng 0. Có 3 dòng lỗi: `24:10`, `07:60` và `9:05`.

## 3. Các bước kiểm tra trong `parse_hour`

1. Kiểm tra `text` có phải chuỗi hay không. Nếu không phải chuỗi, trả về `None`.
2. Dùng `strip()` để xóa khoảng trắng ở hai đầu.
3. Kiểm tra chuỗi có đúng 5 ký tự và ký tự ở vị trí thứ 3 là dấu `:`.
4. Kiểm tra hai ký tự giờ và hai ký tự phút đều là chữ số.
5. Chuyển hai ký tự đầu thành giờ và hai ký tự cuối thành phút bằng `int()`.
6. Kiểm tra giờ không lớn hơn 23 và phút không lớn hơn 59.
7. Nếu tất cả điều kiện đều đúng, trả về giờ; nếu không, trả về `None`.

Phải kiểm tra độ dài, dấu `:` và các ký tự số trước khi gọi `int()` để tránh lỗi chuyển đổi `ValueError` với chuỗi sai định dạng như `"ab:cd"`, `""` hoặc `"123:4"`. Các bước này cũng bảo đảm dữ liệu có đúng cấu trúc `HH:MM`.

## 4. Mã giả của `peak_hour_message`

```text
NHẬN times
counts, invalid = count_by_hour(times)
highest_count = giá trị lớn nhất trong counts

NẾU highest_count = 0:
    TRẢ VỀ thông báo chưa có đơn hàng hợp lệ
    kèm số dòng lỗi

peak_hour = vị trí đầu tiên có giá trị bằng highest_count trong counts

TRẢ VỀ thông báo gồm:
    peak_hour được hiển thị đủ hai chữ số
    highest_count
    invalid
```

Lệnh lấy vị trí xuất hiện đầu tiên của `highest_count` bảo đảm chọn giờ sớm hơn khi có nhiều giờ đồng hạng. Vì list `counts` được duyệt theo thứ tự chỉ số từ 0 đến 23, vị trí đầu tiên chính là giờ nhỏ nhất trong các giờ có số đơn cao nhất.

## 5. Độ phức tạp

Gọi `n` là số dòng thời điểm đặt hàng.

| **Hàm** | **Thời gian** | **Bộ nhớ phụ** |
|---|---|---|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` | O(n) | O(1) |
| `peak_hour_message` | O(n) | O(1) |

`parse_hour` chỉ xử lý một chuỗi có độ dài cố định 5 ký tự sau khi bỏ khoảng trắng, nên thời gian và bộ nhớ phụ là O(1).

`count_by_hour` duyệt danh sách đúng một lần. Mỗi dòng chỉ thực hiện các thao tác có thời gian O(1), đồng thời chỉ dùng list 24 ô đếm và một biến đếm lỗi. Vì 24 là hằng số nên bộ nhớ phụ là O(1).

`peak_hour_message` gọi `count_by_hour`, sau đó tìm giá trị lớn nhất và vị trí đầu tiên trong đúng 24 ô. Các thao tác trên 24 ô đều là O(1), vì vậy tổng thời gian là O(n), bộ nhớ phụ là O(1).

### So với cách lưu tất cả các giờ rồi sắp xếp

Nếu lưu giờ của từng đơn vào một list, cần O(n) bộ nhớ phụ. Sắp xếp list đó cần O(n log n) thời gian.

Cách 24 ô đếm chỉ cần O(1) bộ nhớ phụ và O(n) thời gian vì mỗi dòng được xử lý một lần, không cần sắp xếp. Cách đếm phù hợp hơn khi chỉ cần tìm giờ cao điểm trong 24 khung giờ cố định.

## 6. Thêm khung giờ vắng nhất

Cần duyệt 24 ô đếm để tìm số đơn nhỏ nhất nhưng chỉ xét các ô có số đơn lớn hơn 0, vì đề bài yêu cầu tìm giờ vắng nhất trong những giờ có ít nhất một đơn.

Có thể dùng hai biến: một biến lưu số đơn nhỏ nhất đang tìm được và một biến lưu giờ tương ứng. Duyệt các giờ từ 0 đến 23; bỏ qua ô có giá trị 0 và cập nhật khi gặp số đếm dương nhỏ hơn giá trị nhỏ nhất hiện tại.

Nếu có nhiều giờ cùng số đơn thấp nhất, duyệt từ nhỏ đến lớn và chỉ cập nhật khi nhỏ hơn sẽ giữ lại giờ sớm nhất.

Độ phức tạp không thay đổi. Duyệt thêm 24 ô là O(1), nên tổng thời gian vẫn là O(n) và bộ nhớ phụ vẫn là O(1).
