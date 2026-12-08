# Phân tích lỗi nút "Bài trước" và "Bài tiếp theo" trên trình phát Zing MP3

## 1. Vị trí `current` và hướng di chuyển sai của `prev_song()`
* **Vị trí hiện tại:** Sau khi gọi `play_first()` (tới `ZM001`) rồi `next_song()`, con trỏ `current` đang trỏ tới node `ZM002`.
* **Hướng dời sai:** Lệnh `self.current = self.current.next` trong `prev_song()` hiện tại dời `current` theo liên kết tiến (`next`), khiến trình phát nhảy tới node `ZM003` thay vì lùi về `ZM001`.

## 2. Dòng lệnh cần sửa trong `prev_song()`
* Sửa dòng `self.current = self.current.next` thành `self.current = self.current.prev` để con trỏ di chuyển ngược về node đứng trước.

## 3. Nguyên nhân lỗi `AttributeError` ở lần bấm "Bài trước" thứ hai
* **Giá trị của `current`:** Khi `current` đang ở node cuối (`ZM003`), `ZM003.next` là `None`. Lệnh gán `self.current = self.current.next` làm `self.current` trở thành `None`.
* **Nguyên nhân ngoại lệ:** Dòng lệnh ngay sau đó cố truy cập `self.current.value` trên đối tượng `None`, gây ra lỗi `AttributeError: 'NoneType' object has no attribute 'value'`.

## 4. Mất dấu bài đang phát và lý do phải kiểm tra biên trước
* **Trạng thái sau lỗi:** Khi `self.current` bị ghi đè thành `None`, trình phát hoàn toàn mất dấu bài hát đang phát hiện tại (không có cách nào quay lại node `ZM003` từ `None`).
* **Tại sao phải kiểm tra biên trước:** Phải kiểm tra `current.next is None` (hoặc `current.prev is None`) **trước** khi gán `self.current = ...` để chặn việc vượt ra ngoài danh sách, đảm bảo khi chạm biên thì giữ nguyên vị trí `current` hiện tại và trả về thông báo biên.

## 5. Điều kiện nhận biết vị trí biên chỉ bằng `current`
* **Đang ở bài cuối:** `self.current.next is None` (không còn node nào đứng sau `current`).
* **Đang ở bài đầu:** `self.current.prev is None` (không còn node nào đứng trước `current`).

## 6. Lỗi trên trình phát mới mở (`new_player`)
* **Giá trị của `current`:** Khi trình phát mới khởi tạo và chưa phát bài nào, `self.current` là `None`.
* **Lỗi của `next_song()` hiện tại:** Dòng `self.current = self.current.next` cố truy cập `.next` của `None` và ném ra ngoại lệ `AttributeError: 'NoneType' object has no attribute 'next'`.

## 7. Lỗi của `play_first()` khi danh sách trống
* **Hành vi hiện tại:** Khi danh sách trống (`self.head` là `None`), `play_first()` gán `self.current = None`, sau đó truy cập `self.current.value` ở dòng `return` và gây ra `AttributeError`.
* **Cách sửa:** Kiểm tra `if self.head is None:` ngay đầu hàm `play_first()`, nếu đúng thì trả về chuỗi `"Danh sách phát đang trống."`.

## 8. Độ phức tạp thời gian (Big-O) của thao tác chuyển bài
* **Danh sách liên kết đôi:** Mỗi lần bấm "Bài tiếp theo" hoặc "Bài trước" chỉ tốn **1 bước** ($O(1)$), bất kể danh sách có 3 bài hay 3.000 bài, vì mỗi node đã lưu sẵn cả hai con trỏ `next` và `prev`.
* **Nếu dùng danh sách liên kết đơn:** Nút "Bài trước" sẽ tốn tới **$n - 1$ bước** ($O(n)$) trong trường hợp xấu nhất (khi đang ở bài cuối), vì node chỉ có con trỏ `next` nên phải duyệt tuần tự lại từ `head` cho đến khi gặp node có `node.next == current`.