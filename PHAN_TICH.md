# Phân tích và thiết kế: hàng chờ phát nhạc Zing MP3

## 1. Input / Output

| Chức năng | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add_song(code, title)` | `code`, `title`: chuỗi | Chuẩn hóa mã thành chữ hoa, bỏ khoảng trắng ở hai đầu mã và tên; thêm chuỗi `MÃ - TÊN` vào cuối, tăng `size`, trả về `Đã thêm: MÃ - TÊN`. | Mã đã tồn tại: không thêm, không đổi `size`, trả về `Bài MÃ đã có trong hàng chờ.` |
| `play_next()` | Không có | Lấy node đầu, giảm `size`, trả về `Đang phát: MÃ - TÊN`. | Hàng chờ rỗng: trả về `Hàng chờ đang trống, không có bài để phát.`; nếu lấy node cuối thì đặt cả `head` và `tail` thành `None`. |
| `remove_song(code)` | `code`: chuỗi | Chuẩn hóa mã, gỡ node có mã tương ứng, giảm `size`, trả về `Đã bỏ: MÃ - TÊN`. | Không tìm thấy: giữ nguyên danh sách và `size`, trả về `Không tìm thấy bài MÃ trong hàng chờ.` |
| `to_lines()` | Không có | Trả về list chuỗi đánh số từ 1 theo thứ tự phát. | Hàng chờ rỗng: trả về `[` `Hàng chờ đang trống.` `]`. |

## 2. Giải pháp cho remove_song

Khi duyệt, giữ `current` (node đang xét) và `previous` (node đứng trước nó). Ban đầu `previous = None`, `current = head`; mỗi bước đi tiếp cập nhật `previous = current`, `current = current.next`.

```text
Bỏ bài đầu:
Trước: head -> [A] -> [B] -> [C] -> None
Sau:   head --------> [B] -> [C] -> None
       previous là None nên cập nhật head = current.next.

Bỏ bài giữa:
Trước: head -> [A] -> [B] -> [C] -> None
Sau:   head -> [A] ------> [C] -> None
       Cập nhật previous.next = current.next.

Bỏ bài cuối:
Trước: head -> [A] -> [B] -> [C] -> None, tail = [C]
Sau:   head -> [A] -> [B] -> None, tail = [B]
       Cập nhật previous.next = None và tail = previous.
```

Nếu node bị bỏ là node duy nhất, sau khi gỡ cần đặt cả `head` và `tail` thành `None`. Mọi trường hợp tìm thấy đều giảm `size` đúng một đơn vị.

## 3. Mã giả

### add_song

1. Bỏ khoảng trắng hai đầu `code`, đổi `code` thành chữ hoa; bỏ khoảng trắng hai đầu `title`.
2. Duyệt danh sách để kiểm tra mã đã có chưa. Nếu có, trả thông báo trùng và không sửa hàng chờ.
3. Tạo node chứa `code - title`.
4. Nếu hàng chờ rỗng, gán cả `head` và `tail` vào node mới; nếu không, nối `tail.next` đến node mới rồi cập nhật `tail`.
5. Tăng `size` và trả thông báo đã thêm.

### remove_song

1. Chuẩn hóa mã đầu vào; đặt `previous = None`, `current = head`.
2. Duyệt cho đến khi hết danh sách hoặc tìm thấy node có mã trùng.
3. Nếu không tìm thấy, trả thông báo và giữ nguyên trạng thái.
4. Nếu tìm thấy ở đầu, cập nhật `head`; nếu ở giữa/cuối, nối `previous.next` với `current.next`.
5. Nếu node bị gỡ là `tail`, cập nhật `tail = previous`. Nếu danh sách trở thành rỗng, đặt cả `head` và `tail` thành `None`.
6. Giảm `size` và trả thông báo chứa giá trị của node vừa gỡ.

## 4. Big-O thời gian (n là số bài đang chờ)

| Chức năng | Big-O | Lý do |
|---|---|---|
| `add_song` | O(n) tổng thể; thao tác nối cuối O(1) | Cần duyệt danh sách để phát hiện mã trùng; sau đó thêm node qua `tail` trong O(1). Nếu không cần kiểm tra trùng, riêng thao tác thêm cuối là O(1). |
| `play_next` | O(1) | Chỉ gỡ node đầu và cập nhật `head`, có thể cập nhật `tail`. |
| `remove_song` | O(n) | Trong trường hợp xấu nhất phải duyệt hết danh sách để tìm mã. |
| `to_lines` | O(n) | Duyệt mỗi node một lần để tạo dòng hiển thị. |
