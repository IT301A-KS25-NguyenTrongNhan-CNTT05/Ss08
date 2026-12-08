# Phân tích lỗi tính năng "Phát ngay" (Zing MP3)

## 1. Số bài tăng lên 5 sau lần gọi đầu tiên (`ZM003`)
* **Dòng lệnh làm `size` tăng:** `playlist.add_first(code)` ở cuối hàm `play_now` tự động cộng `1` vào `playlist.size`.
* **Dòng lệnh bị thiếu:** Khi ngắt liên kết node ở giữa (`prev.next = prev.next.next`), mã nguồn chưa giảm kích thước danh sách. Cần thêm `playlist.size -= 1` trước khi gọi `add_first`.

## 2. Con trỏ `tail` sau khi gỡ node cuối (`ZM004`)
* **Trạng thái của `tail`:** Khi `ZM004` đang ở cuối, `prev` đứng ở `ZM002` và gán `prev.next = None` (`prev.next.next`). Lúc này `playlist.tail` vẫn đang trỏ vào node `ZM004` cũ (đã bị tách khỏi chuỗi liên kết từ `head`).
* **Lệnh cần thêm:** Ngay sau khi nối `prev.next = prev.next.next`, kiểm tra nếu `prev.next is None` (tức node vừa gỡ là node cuối) thì cập nhật `playlist.tail = prev`.

## 3. Lỗi nhân bản khi gọi `play_now` với bài đang ở đầu (`ZM004` lần nữa)
* **Vòng `while` có xét `head` không?** Không. Vòng lặp khởi tạo `prev = playlist.head` và chỉ kiểm tra `prev.next.value == code`, tức chỉ duyệt từ node thứ hai trở đi.
* **Vì sao xuất hiện hai bài `ZM004`?** Vòng lặp chạy hết danh sách mà không tìm thấy `ZM004` ở phía sau nên không gỡ node đầu tiên, sau đó vẫn chạy tiếp xuống `playlist.add_first("ZM004")`, chèn thêm một node `ZM004` thứ hai vào đầu.

## 4. Lỗi với bài không tồn tại (`ZM999`)
* **Vòng `while` kết thúc thế nào?** `prev` chạy tới node cuối cùng, điều kiện `prev.next is not None` sai nên vòng lặp thoát bình thường mà không hề biết là có tìm thấy `code` hay không.
* **Vì sao `ZM999` vẫn được thêm và trả về `True`?** Không có biến cờ đánh dấu (`found`) hoặc câu lệnh `return False` khi duyệt hết danh sách, nên hàm mặc định chạy tiếp `playlist.add_first("ZM999")` và `return True`.

## 5. Vì sao `ZM005` không hiện ra khi duyệt từ `head`?
* Do ở bước 2, `playlist.tail` vẫn trỏ nhầm vào node `ZM004` cũ (node đã bị ngắt khỏi chuỗi từ `head`). Khi gọi `playlist.add_last("ZM005")`, `ZM005` được nối vào sau node `ZM004` bị tách rời đó (`ZM004 (cũ) -> ZM005 -> None`), hoàn toàn không nối vào sau `ZM002` của danh sách chính bắt đầu từ `head`.

## 6. Nguyên nhân lỗi `AttributeError` trên danh sách rỗng
* Trên danh sách mới (`empty`), `playlist.head` có giá trị là `None`, dẫn đến `prev = None`.
* Ngay dòng tiếp theo, biểu thức `while prev.next is not None:` cố truy cập thuộc tính `.next` của `None`, gây ra ngoại lệ `AttributeError: 'NoneType' object has no attribute 'next'`.

## 7. Thứ tự các trường hợp cần kiểm tra trong `play_now`
1. **Danh sách rỗng (`playlist.head is None`):** Không làm gì, trả về `False`.
2. **Bài cần phát đã nằm sẵn ở đầu (`playlist.head.value == code`):** Giữ nguyên danh sách, trả về `True`.
3. **Duyệt tìm node đứng trước bài cần phát (`prev.next.value == code`):**
   * Nếu tìm thấy: ngắt node (`prev.next = prev.next.next`), cập nhật `playlist.tail = prev` nếu `prev.next is None`, giảm `playlist.size -= 1`, gọi `playlist.add_first(code)` và trả về `True`.
   * Nếu duyệt hết vòng lặp mà không tìm thấy: trả về `False`.

## 8. Độ phức tạp thời gian (Big-O)
* **Big-O:** $O(n)$ trong trường hợp xấu nhất (bài nằm ở cuối danh sách hoặc không có trong danh sách).
* **Phần quyết định chi phí:** Vòng lặp `while` duyệt tuần tự từ `head` đến gần cuối danh sách để tìm node có `value == code` (mất tối đa $n - 1$ bước). Các thao tác đổi liên kết, cập nhật `tail`, và `add_first` đều chạy trong $O(1)$.