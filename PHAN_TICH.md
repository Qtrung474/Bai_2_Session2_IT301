# Phân tích lỗi: báo cáo khách hàng chi tiêu cao

## 1. Mức trung bình tính bằng / và bằng //; hai lỗi làm KH03 bị chọn

Tổng chi tiêu của 4 khách là 1.000.000 + 2.000.000 + 1.500.000 + 1.500.001 = 6.000.001.
- Tính bằng /: 6.000.001 / 4 = 1.500.000,25
- Tính bằng //: 6.000.001 // 4 = 1.500.000

KH03 bị chọn nhầm do hai lỗi cùng lúc:
1. Dùng phép chia lấy nguyên // làm mất phần lẻ 0,25 nên mức trung bình bị giảm xuống còn 1.500.000, đúng bằng tiền chi của KH03.
2. Dùng điều kiện >= thay vì > nên khách chi bằng mức trung bình như KH03 vẫn bị chọn vào danh sách.

## 2. Số lần cộng của mã hiện tại

f(n) = n^2 ; Big-O: O(n^2)

Với mỗi khách ở vòng lặp ngoài (n lượt), vòng lặp trong lại cộng toàn bộ chi tiêu của cả n khách nên tổng cộng có n x n = n^2 lần cộng.
Lặp lại việc tính tổng ở mỗi khách là không cần thiết vì danh sách khách không thay đổi trong lúc chạy, tổng chi tiêu của gian hàng chỉ có một giá trị nên chỉ cần tính đúng 1 lần trước khi lọc khách.

## 3. Hai vòng lặp nối tiếp

| Vòng | Việc làm | Số lần cộng |
|---|---|---|
| 1 | Duyệt danh sách khách để tính tổng chi tiêu và đếm số lần cộng | n |
| 2 | Duyệt lại danh sách để so sánh spent > average và lưu mã khách đạt vào result | 0 |

Tổng số lần cộng sau khi sửa là n.
Big-O sau khi sửa: O(n) (hai vòng lặp n lượt chạy nối tiếp là n + n = 2n, bỏ hằng số còn O(n)).

## 4. Gian hàng chưa có khách

Sau khi tách vòng lặp, nếu danh sách rỗng (len(customers) == 0) mà không kiểm tra trước thì tới dòng average = total / len(customers) chương trình sẽ bị lỗi chia cho 0 (ZeroDivisionError).

Cách xử lý: kiểm tra ngay đầu hàm, nếu len(customers) == 0 thì trả về ([], 0) luôn.

## 5. Tỉ lệ tăng khi n tăng 10 lần

| | 100 khách | 1.000 khách | Tăng |
|---|---|---|---|
| Mã cũ | 10.000 | 1.000.000 | 100 lần |
| Mã mới | 100 | 1.000 | 10 lần |

## 6. Ước lượng với 200.000 khách

- Mã cũ: 200.000 x 200.000 = 40.000.000.000 (40 tỷ lần cộng).
- Mã mới: 200.000 lần cộng.

Báo cáo chạy cả đêm là vì mã cũ phải thực hiện tới 40 tỷ lượt lặp kèm cộng số và đọc từ điển trong Python, mất rất nhiều giờ mới xong; còn với mã mới 200.000 lần cộng chỉ mất chưa tới 1 giây.

## 7. Tri ân khách chi lớn hơn 1,5 lần mức trung bình

Chỉ cần đổi dòng so sánh trong vòng lặp thứ hai từ `if c["spent"] > average:` thành `if c["spent"] > 1.5 * average:`.

Số lần cộng (vẫn là n) và Big-O (vẫn là O(n)) đều không thay đổi, vì số vòng lặp và cách tính tổng vẫn giữ nguyên.
