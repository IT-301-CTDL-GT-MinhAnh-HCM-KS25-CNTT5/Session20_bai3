# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem lịch theo tiêu chí | Tiêu chí (str: 1, 2, 3) | Danh sách suất chiếu đã sắp xếp | Lỗi: Tiêu chí phải là 1, 2 hoặc 3 |
| Đặt vé | Mã suất (str), số vé (str) | Mã suất và số ghế còn lại | Lỗi: Không có suất S10 |
| Đặt vé | Mã suất (str), số vé (str) | Đặt vé thành công | Lỗi: Suất S04 đã hết vé |
| Đặt vé | Mã suất (str), số vé (str) | Đặt vé thành công | Lỗi: Số vé phải từ 1 đến 42 |
| Xem suất còn vé | Không có | Danh sách các suất còn ghế, sắp xếp theo giờ tăng dần | Không có |
| Thoát | Lựa chọn (str: 4) | Tạm biệt! | Không có |
| Chọn chức năng | Lựa chọn (str) | Thực hiện chức năng tương ứng | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4. |

## 2. Luồng chương trình

- Khởi tạo danh sách suất chiếu bằng hàm `make_shows()`.
- Hiển thị menu chính và nhận lựa chọn từ người dùng.
- Nếu chọn 1: Nhập tiêu chí, kiểm tra dữ liệu và sử dụng `sorted()` để sắp xếp lịch chiếu.
- Nếu chọn 2: Nhập mã suất và số vé, tìm suất chiếu, kiểm tra điều kiện rồi cập nhật số ghế còn lại.
- Nếu chọn 3: Lọc các suất còn ghế và sắp xếp theo giờ tăng dần.
- Nếu chọn 4: In thông báo tạm biệt và kết thúc chương trình.
- Nếu nhập lựa chọn không hợp lệ: In thông báo lỗi và quay lại menu.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

**Ba khóa tuple:**

- Tiêu chí 1: `(s[2], s[3])` – Sắp xếp giờ tăng dần, nếu cùng giờ thì phòng tăng dần.
- Tiêu chí 2: `(-s[4], s[2], s[3])` – Sắp xếp ghế trống giảm dần, nếu bằng nhau thì giờ tăng dần, sau đó phòng tăng dần.
- Tiêu chí 3: `(s[1], s[2])` – Sắp xếp tên phim A-Z, nếu cùng phim thì giờ tăng dần.

**Chạy tay tiêu chí 2:**

Dữ liệu ban đầu:

| Mã suất | Giờ | Phòng | Ghế trống |
|---|---|---|---|
| S01 | 19:30 | 3 | 42 |
| S02 | 09:15 | 1 | 120 |
| S03 | 09:15 | 2 | 42 |
| S04 | 21:50 | 1 | 0 |
| S05 | 14:00 | 2 | 80 |
| S06 | 19:30 | 1 | 42 |

Khóa sắp xếp:

| Mã suất | Khóa tuple |
|---|---|
| S01 | (-42, 19:30, 3) |
| S02 | (-120, 09:15, 1) |
| S03 | (-42, 09:15, 2) |
| S04 | (0, 21:50, 1) |
| S05 | (-80, 14:00, 2) |
| S06 | (-42, 19:30, 1) |

Kết quả sau khi sắp xếp:

| Thứ tự | Mã suất | Ghế trống |
|---|---|---|
| 1 | S02 | 120 |
| 2 | S05 | 80 |
| 3 | S03 | 42 |
| 4 | S06 | 42 |
| 5 | S01 | 42 |
| 6 | S04 | 0 |

Giải thích: Dấu âm trước số ghế giúp sắp xếp ghế trống theo thứ tự giảm dần. Khi số ghế bằng nhau, chương trình tiếp tục so sánh giờ và phòng theo thứ tự tăng dần.

## 4. Vì sao reverse=True sai

- `reverse=True` đảo ngược toàn bộ thứ tự sắp xếp của các khóa.
- Trong tiêu chí 2, chỉ số ghế trống cần giảm dần, còn giờ và phòng vẫn phải tăng dần.
- Nếu sử dụng `reverse=True`, giờ và phòng cũng bị đảo thành giảm dần, không đúng yêu cầu.
- Vì vậy, sử dụng dấu âm `-s[4]` trong khóa tuple để chỉ đảo chiều tiêu chí ghế trống.

## 5. Big-O, sorted và list.sort()

- `sorted()` có độ phức tạp thời gian trung bình và trường hợp xấu nhất là O(n log n), tạo ra một list mới và không làm thay đổi list ban đầu.
- `list.sort()` cũng có độ phức tạp O(n log n), nhưng sắp xếp trực tiếp trên list ban đầu và không tạo list mới.
- Trong bài này, sử dụng `sorted()` vì yêu cầu giữ nguyên danh sách lịch chiếu gốc.
- Khóa tuple kết hợp `lambda` giúp sắp xếp theo nhiều điều kiện trong một lần gọi hàm.