# Phân tích và thiết kế: kiểm tra thẻ định dạng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `check_tags` | `text: str` | `None` | Chuỗi mô tả lỗi đầu tiên: thẻ đóng không khớp, thẻ đóng thừa, hoặc thẻ mở còn lại sau cùng chưa đóng |
| `review_message` | `text: str` | `Hợp lệ (N thẻ).` | `Từ chối: <dòng lỗi>` |

## 2. Ngăn xếp lưu gì; chạy tay

| Thẻ (vị trí) | Ngăn xếp sau thẻ |
|---|---|
| `<b>` ở 0 | `[('b', 0)]` |
| `<i>` ở 8 | `[('b', 0), ('i', 8)]` |
| `</b>` ở 14 | Sai vì đỉnh là `i` (8), trả lỗi không khớp; dừng tại thẻ đóng đầu tiên gặp lỗi |
| `</i>` ở vị trí sau | Không chạy tới vì đã dừng ở lỗi đầu tiên |

Ngăn xếp lưu **tên thẻ chữ thường** để so sánh không phân biệt hoa thường và **vị trí dấu `<`** để in dòng lỗi `<tên_mở>`. Còn thẻ tự đóng thì không thêm vào ngăn xếp.

## 3. Ba kiểu sai và ba thông báo

Ba sai tương ứng kiểm tra dấu ngoặc:

1. Không khớp cặp (ngoặc `(` gặp `]`): thẻ đóng không khớp với thẻ mở đang ở đỉnh.
2. Đóng thừa (gặp `)` khi ngăn xếp rỗng): thẻ đóng không có thẻ mở.
3. Thiếu đóng (hết chuỗi còn phần tử): thẻ mở sau cùng trên ngăn xếp chưa đóng.

## 4. Thẻ chưa đóng: báo thẻ nào

Thẻ mở sau cùng là thẻ chưa đóng trong phạm vi lồng trong cùng. Khi còn nhiều thẻ, ví dụ `<b><i>x`, `i` đang bao bọc nội dung gần cuối chuỗi và là nguyên nhân cụ thể cần sửa trước. Đỉnh ngăn xếp chính là thẻ mở sau cùng.

## 5. Bộ dữ liệu thử

| Mô tả | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `<b>Tai nghe</b> <i>chống ồn</i><br/>Pin <b>30 giờ</b>` | `Hợp lệ (7 thẻ).` | `Hợp lệ (7 thẻ).` |
| `<b>Giảm <i>50%</b></i>` | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` |
| `Giá < 100k, </u>bảo hành` | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` |
| `<B>Hàng chính hãng</b>` | `Hợp lệ (2 thẻ).` | `Hợp lệ (2 thẻ).` |
| `<ul><li>Màu đen<li>Màu trắng</ul>` | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` |
| `<br/>` | `Hợp lệ (1 thẻ).` | `Hợp lệ (1 thẻ).` |
| `Không có thẻ nào` | `Hợp lệ (0 thẻ).` | `Hợp lệ (0 thẻ).` |
| `<b>Hàng <i>mới` | `Từ chối: Thẻ <i> ở vị trí 8 chưa đóng` | `Từ chối: Thẻ <i> ở vị trí 8 chưa đóng` |

Ví dụ một đề xuất chỉ đếm số thẻ mở/đóng sai: `<b><i>x</b></i>` có mỗi tên cân bằng (`b: 1 mở/1 đóng`, `i: 1 mở/1 đóng`) nhưng thứ tự đóng sai. Ngăn xếp sẽ chặn tại `</b>` không khớp `<i>`.

Nếu sau này cho phép thuộc tính, ví dụ `<a href="...">`, phần `find_tags` và parser nhận tên thẻ phải đổi để bỏ thuộc tính và lấy tên `a`; phần ngăn xếp lưu `(tên, vị trí)`, quy tắc tự đóng, kiểm tra khớp và chưa đóng giữ nguyên.

## 6. Độ phức tạp

Gọi `find_tags(text)` quét mô tả một lần tới `n` ký tự, sau đó `check_tags` duyệt tối đa `t` thẻ:

- Thời gian `check_tags`: O(n + t), vì `find_tags` O(n) và mỗi thẻ mở/đóng chỉ thực hiện thao tác hằng số với danh sách ngăn xếp.
- Bộ nhớ phụ: O(t) trong trường hợp xấu nhất khi có 20.000 thẻ `<b>` lồng nhau; `find_tags` cũng tạo danh sách t thẻ nên tổng bộ nhớ phụ là O(t). Có thể coi `n` là độ dài mô tả và ký tự mỗi thẻ được lưu trong O(n), vì tên thẻ nhỏ: trường hợp tổng quát bộ nhớ phụ O(n+t).
