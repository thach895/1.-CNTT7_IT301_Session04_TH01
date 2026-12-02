# Phân tích và thiết kế: Highlands Membership CLI

## 1. Input / Output

Lịch sử là list số nguyên không âm theo thứ tự hóa đơn cũ đến mới. Tiền được hiển thị với dấu chấm phân cách hàng nghìn và ký hiệu `đ`.

| Chức năng | Input | Output khi hợp lệ | Trường hợp biên / dữ liệu sai |
|---|---|---|---|
| 1. Xem lịch sử và điểm | Không có; dùng lịch sử hiện tại | Mỗi hóa đơn một dòng theo thứ tự `n. <tiền>`; sau đó `Điểm: <tổng điểm> - Hạng: <hạng>` | Lịch sử rỗng: `Chưa có hóa đơn nào.`; hóa đơn dưới 10.000đ có 0 điểm, đúng 10.000đ có 1 điểm |
| 2. Thêm hóa đơn | Chuỗi số tiền; phải chuyển được thành số nguyên trong khoảng 1.000–5.000.000 | Thêm vào cuối lịch sử; `Đã thêm hóa đơn <tiền>. Điểm mới: <tổng điểm>.` | Sai định dạng hoặc ngoài khoảng: `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000`; lịch sử không đổi |
| 3. Đếm hóa đơn lớn | Chuỗi ngưỡng; số nguyên dương | `Có <số lượng> hóa đơn từ <ngưỡng> trở lên.`; hóa đơn bằng ngưỡng được tính | Không phải số nguyên dương: `Lỗi: Ngưỡng phải là số nguyên dương`; lịch sử rỗng cho kết quả 0 |
| 4. Hóa đơn lớn nhất | Không có; dùng lịch sử hiện tại | `Hóa đơn lớn nhất: <tiền>` | Lịch sử rỗng: hàm trả `None`, CLI in `Chưa có hóa đơn nào.`; một hóa đơn trả chính hóa đơn đó |
| 5. Thoát | Lựa chọn `5` | `Cảm ơn quý khách. Hẹn gặp lại!` rồi kết thúc | — |
| Lựa chọn menu | Chuỗi lựa chọn `1`–`5` | Thực hiện chức năng tương ứng | Giá trị không thuộc `1`–`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hiện menu lại |

Tổng điểm là tổng của `số tiền // 10000` trên từng hóa đơn. Hạng: Thành viên dưới 50, Bạc từ 50, Vàng từ 100, Kim cương từ 200.

## 2. Luồng chương trình

1. Tạo lịch sử làm việc bằng bản sao của `SAMPLE_BILLS`; bản mẫu không bị sửa.
2. In menu, đọc lựa chọn. Nếu sai, báo lỗi và quay lại bước 2.
3. Với chức năng 1, in các hóa đơn theo thứ tự, tính tổng điểm và chọn hạng. Nếu rỗng, báo chưa có hóa đơn.
4. Với chức năng 2, đọc tiền, xác thực trước khi thêm. Nếu hợp lệ, tính lại tổng điểm và in kết quả; nếu sai, báo lỗi rồi tiếp tục vòng menu.
5. Với chức năng 3, xác thực ngưỡng dương trước khi đếm và in số lượng.
6. Với chức năng 4, tìm lớn nhất; nếu kết quả là `None` thì báo chưa có hóa đơn.
7. Với chức năng 5, in lời chào và kết thúc.

## 3. Ba hàm đệ quy

Mỗi bước xử lý phần tử đầu tiên rồi gọi lại hàm với phần còn lại (`bills[1:]`). Không hàm nào thay đổi list ban đầu.

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao chắc chắn dừng |
|---|---|---|---|
| `total_points(bills)` | List rỗng trả `0` | Cộng `bills[0] // 10000` với `total_points(bills[1:])` | Mỗi lần gọi giảm độ dài list đi 1, cuối cùng list rỗng |
| `count_big(bills, threshold)` | List rỗng trả `0` | Cộng 1 nếu phần tử đầu `>= threshold` (nếu không thì 0) với kết quả trên phần còn lại | Mỗi lần gọi giảm độ dài list đi 1, cuối cùng list rỗng |
| `largest(bills)` | List rỗng trả `None`; một phần tử trả phần tử đó | Tìm lớn nhất trong phần còn lại rồi so sánh với phần tử đầu | Mỗi lần gọi giảm độ dài list đi 1; đến list một phần tử hoặc rỗng |

Chuỗi lời gọi và giá trị trả về của `total_points([45000, 120000, 59000])`:

```text
total_points([45000, 120000, 59000])
= 4 + total_points([120000, 59000])
= 4 + 12 + total_points([59000])
= 4 + 12 + 5 + total_points([])
= 4 + 12 + 5 + 0
= 21
```

## 4. Hội viên có 5.000 hóa đơn

Về mặt thuật toán, mỗi hàm cần xử lý 5.000 phần tử và kết quả vẫn được tính theo cùng quy tắc. Tuy nhiên, Python không tối ưu đệ quy đuôi và giới hạn độ sâu đệ quy mặc định thường thấp hơn 5.000. Vì vậy, với 5.000 hóa đơn, các lời gọi lồng nhau có thể vượt giới hạn và phát sinh `RecursionError`; cách đệ quy dùng lát cắt list còn tạo thêm các list con, tốn thời gian và bộ nhớ. Muốn xử lý quy mô này an toàn trong ứng dụng thực tế nên dùng vòng lặp hoặc thuật toán không đệ quy, nhưng bài tập yêu cầu đệ quy để luyện tập.
