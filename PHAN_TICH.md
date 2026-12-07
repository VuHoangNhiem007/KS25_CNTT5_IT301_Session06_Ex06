# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Ban đầu, sau khi thêm 3 điểm dừng:

`_data = ['Đón khách', 'Bến Thành', 'Sân bay', None]`

`_size = 3`, `_capacity = 4`

Với lệnh `route.insert(1, "Chợ Lớn")`, vòng lặp cũ chạy từ đầu đến cuối:

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| 1 | `_data[2] = _data[1]` | ['Đón khách', 'Bến Thành', 'Bến Thành', None] |
| 2 | `_data[3] = _data[2]` | ['Đón khách', 'Bến Thành', 'Bến Thành', 'Bến Thành'] |

Vòng làm mất "Sân bay": **Vòng thứ nhất (j = 1)** vì `_data[2]` bị ghi đè bằng "Bến Thành" trước khi "Sân bay" được dịch sang phải.

Sau đó `_data[1] = "Chợ Lớn"` nên kết quả là:

`['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Bến Thành']`

## 2. Vòng dịch đúng chiều; chạy tay lại

Vòng dịch phải đi từ cuối về vị trí cần chèn:

`for j in range(self._size, index, -1):`

Ban đầu:

`_data = ['Đón khách', 'Bến Thành', 'Sân bay', None]`

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| 3 | `_data[3] = _data[2]` | ['Đón khách', 'Bến Thành', 'Sân bay', 'Sân bay'] |
| 2 | `_data[2] = _data[1]` | ['Đón khách', 'Bến Thành', 'Bến Thành', 'Sân bay'] |

Sau đó gán `_data[1] = "Chợ Lớn"`.

Kết quả:

`['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay']`

Số tham chiếu đã dịch: **2 lần**.

## 3. Vì sao lần chèn thứ hai báo IndexError

Sau lần chèn đầu tiên:

- `_size = 4`
- `_capacity = 4`
- Mảng đã đầy.

Lần chèn thứ hai sử dụng `index = -1`, nhưng code cũ không xử lý chỉ số âm.

Vòng lặp cũ tiếp tục dịch dữ liệu mà không mở rộng mảng. Khi thực hiện `_data[4] = _data[3]`, chương trình báo `IndexError` vì mảng chỉ có các chỉ số từ 0 đến 3.

Nguyên nhân:
- Không xử lý chỉ số âm.
- Không kiểm tra mảng đầy trước khi dịch.
- Vòng dịch không đúng chiều.

Cách sửa: Chuẩn hóa chỉ số, kiểm tra và mở rộng mảng trước khi dịch, sau đó dịch từ cuối về đầu.

## 4. Chỉ số âm

Theo đặc tả:

- `index = -1`: chuyển thành `self._size - 1`, tức chèn trước điểm cuối.
- `index = -99`: nếu nhỏ hơn `-self._size` thì chuyển thành chỉ số 0, tức chèn đầu.

Code cũ không chuẩn hóa chỉ số âm mà đưa trực tiếp vào vòng lặp `range()`, dẫn đến kết quả sai và có thể gây lỗi truy cập mảng.

## 5. Số tham chiếu phải dịch; Big-O

Với lộ trình có 6 điểm dừng:

| Chèn vào | Số tham chiếu dịch |
|---|---|
| 0 | 6 |
| 2 | 4 |
| len (6) | 0 |

Độ phức tạp:

- Trường hợp xấu nhất: `O(n)` khi chèn vào đầu vì phải dịch toàn bộ phần tử.
- Trường hợp tốt nhất: `O(1)` khi chèn cuối và mảng còn chỗ trống vì không phải dịch phần tử nào.

Nếu cần mở rộng mảng, thao tác `_resize()` còn phải sao chép các phần tử hiện có.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng: `Route()`, chèn `(0, "A")` | `["A"]` | Đạt |
| Lộ trình đầy: `["A", "B"]`, chèn `(0, "X")`, sau đó `(0, "Y")` | `["Y", "X", "A", "B"]` | Đạt |
| Chỉ số âm: `["A", "B", "C"]`, chèn `(-1, "X")` và `(-99, "Y")` | `["Y", "A", "B", "X", "C"]` | Đạt |
| Chỉ số vượt: `["A", "B", "C"]`, chèn `(99, "Z")` | `["A", "B", "C", "Z"]` | Đạt |

Các trường hợp kiểm tra đều được xử lý đúng sau khi sửa phương thức `insert()`.