# Phân tích và thiết kế: màn hình bếp Jollibee

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| `make_board()` | Không có | Tạo màn hình có 5 đơn mẫu, sức chứa tối đa 6 đơn | Không có |
| `add_order(board, text)` | `board`: Board; `text`: str | Trả về đơn mới và đơn bị đẩy ra (nếu có). Mã đơn tự tăng JB001, JB002,... | Tên món trống hoặc dài hơn 40 ký tự: `Tên món phải có từ 1 đến 40 ký tự` |
| Xem màn hình | Không có | In mã đơn, tên món và số lượng đơn đang hiện, ví dụ `Đang hiện 5/6 đơn` | Nếu chưa có đơn thì hiển thị `Đang hiện 0/6 đơn` |
| Thêm đơn | Tên món (str) | `Đã thêm JB006: Cơm gà sốt cay.` | Nếu màn hình đủ 6 đơn: in thêm `JB001 rời màn hình.`. Tên món sai: `Lỗi: Tên món phải có từ 1 đến 40 ký tự` |
| `finish(board, text)` | `board`: Board; `text`: mã đơn (str) | Trả về đơn đã hoàn thành và in `Đã xong JB004: Gà giòn 1 miếng.` | Mã không có trên màn hình: `Đơn JB004 không có trên màn hình`. Mã nhập chữ thường vẫn hợp lệ |
| Đo hiệu năng | N: số nguyên; m: số lần thêm | In thời gian thực hiện của ba phương pháp theo mili giây | N phải lớn hơn 0, m không được âm |
| Thoát | Lựa chọn 5 | In `Bếp đóng ca. Tạm biệt!` | Nhập lựa chọn ngoài 1–5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo màn hình bếp bằng `make_board()`, tạo sẵn 5 đơn mẫu.
2. Hiển thị menu chính và yêu cầu người dùng nhập lựa chọn từ 1 đến 5.
3. Nếu chọn 1:
   - Duyệt danh sách `orders`.
   - In mã đơn và tên món theo thứ tự cũ đến mới.
   - In số lượng đơn đang hiển thị trên tổng số 6 đơn.
4. Nếu chọn 2:
   - Nhập tên món.
   - Kiểm tra tên món có từ 1 đến 40 ký tự sau khi bỏ khoảng trắng hai đầu.
   - Nếu hợp lệ, cấp mã đơn mới và thêm vào deque.
   - Nếu màn hình đã đủ 6 đơn, deque tự động loại đơn cũ nhất.
   - In thông báo đơn mới và đơn rời màn hình nếu có.
5. Nếu chọn 3:
   - Nhập mã đơn cần hoàn thành.
   - Chuẩn hóa mã bằng cách bỏ khoảng trắng và chuyển thành chữ in hoa.
   - Nếu mã tồn tại, xóa đơn khỏi màn hình và thông báo hoàn thành.
   - Nếu không tồn tại, thông báo lỗi và tiếp tục chương trình.
6. Nếu chọn 4:
   - Đo thời gian thực hiện ba phương pháp giữ N phần tử gần nhất.
   - Thực hiện với N = 1.000, 2.000, 4.000 và m = 20.000.
   - In kết quả thành bảng so sánh.
7. Nếu chọn 5:
   - In thông báo đóng ca.
   - Kết thúc vòng lặp chương trình.
8. Nếu nhập sai lựa chọn, in thông báo lỗi và quay lại menu chính.

## 3. Ba cách giữ N phần tử gần nhất

| Cách | Mỗi lần thêm (Big-O theo N) | m lần thêm |
|---|---|---|
| `del items[0]` | O(N) khi danh sách đầy vì phải dịch chuyển các phần tử còn lại | O(m × N) |
| Cắt lát `items[-N:]` | O(N) vì phải tạo danh sách mới và sao chép tối đa N phần tử | O(m × N) |
| `deque(maxlen)` | O(1) trung bình/khấu hao vì tự động loại phần tử cũ nhất | O(m) |

Khi m nhỏ hơn N, danh sách chưa đầy nên chưa cần xóa phần tử cũ. Bảng trên xét trường hợp cửa sổ đã đầy và tiếp tục thêm dữ liệu.

### Số đo thực tế

- Phiên bản Python: Python 3.13.5
- Máy đo: AMD EPYC 9V74 80-Core Processor (môi trường thực thi).
- Số lần thêm: m = 20.000.
- Đơn vị đo: mili giây (ms).

| N | del items[0] (ms) | cắt lát (ms) | deque (ms) |
|---|---:|---:|---:|
| 1.000 | 2.702 | 37.474 | 0.737 |
| 2.000 | 4.680 | 75.436 | 0.653 |
| 4.000 | 9.010 | 135.776 | 0.635 |

### Nhận xét khi N tăng gấp đôi

- `del items[0]`: thời gian tăng khoảng 1,73 lần và 1,93 lần.
- Cắt lát: thời gian tăng khoảng 2,01 lần và 1,80 lần.
- `deque`: thời gian gần như không đổi.

Kết quả cho thấy hai phương pháp sử dụng list phải dịch chuyển hoặc sao chép dữ liệu khi thêm phần tử mới. Vì vậy, khi N tăng, thời gian xử lý cũng tăng.

Trong khi đó, `deque(maxlen=N)` tự động loại bỏ phần tử cũ nhất khi đầy, không cần dịch chuyển toàn bộ dữ liệu. Do đó, thời gian thêm phần tử gần như không phụ thuộc vào N.

Lưu ý: Số đo có thể thay đổi tùy CPU, phiên bản Python và tình trạng tải của máy.

## 4. finish và kết luận

### Vì sao `finish` dùng `remove` trên deque vẫn chấp nhận được?

Phương thức `remove()` trên deque có độ phức tạp O(N) vì phải tìm kiếm phần tử cần xóa và loại bỏ nó.

Tuy nhiên, màn hình bếp Jollibee chỉ hiển thị tối đa 6 đơn. Vì vậy, số phần tử cần tìm kiếm rất ít, tối đa chỉ có 6 đơn. Sử dụng `remove()` giúp code đơn giản, dễ hiểu và đáp ứng tốt yêu cầu nghiệp vụ.

Nếu N = 100.000, việc sử dụng `remove()` có thể gây chậm vì phải tìm kiếm và xóa phần tử trong một deque rất lớn. Khi đó nên cân nhắc cấu trúc dữ liệu khác hoặc kết hợp thêm bảng băm để hỗ trợ tìm kiếm và xóa hiệu quả hơn.

### Kết luận

Đối với màn hình bếp Jollibee, nên sử dụng `deque(maxlen=6)` vì:

- Tự động loại bỏ đơn cũ nhất khi màn hình đầy.
- Thêm đơn mới nhanh, không cần tự viết thao tác xóa đầu.
- Giữ đúng thứ tự các đơn từ cũ đến mới.
- Dễ triển khai và quản lý dữ liệu.

Đối với hệ thống báo cáo cần lưu hàng nghìn sự kiện gần nhất, `deque(maxlen=N)` cũng là lựa chọn phù hợp hơn hai phương pháp sử dụng list khi liên tục thêm dữ liệu.

Vì vậy, `deque(maxlen=N)` là giải pháp phù hợp cho cả màn hình bếp Jollibee và hệ thống lưu trữ N sự kiện gần nhất.