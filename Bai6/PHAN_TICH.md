Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

1. Chuỗi nút sau ba lần enqueue (mã hiện tại)
Ban đầu:
- head = None
- tail = None
- Chuỗi nút rỗng.
Sau enqueue("TK101"):
- head và tail cùng trỏ tới nút TK101.
Sau enqueue("TK102"):
- tail.next trỏ tới TK102.
- Nhưng tail vẫn trỏ tới TK101.
Sau enqueue("TK103"):
- Chương trình tiếp tục gán tail.next = node.
- Vì tail vẫn trỏ tới TK101 nên liên kết tới TK102 bị ghi đè bởi TK103.
Chuỗi nút lúc này:
head
 |
 v
TK101 -> TK103 -> None
 ^
 |
tail
TK102 bị mất khỏi chuỗi nút vì liên kết từ TK101 tới TK102 đã bị ghi đè. Nguyên nhân là enqueue() chưa cập nhật tail sau khi thêm nút mới.

2. Sửa enqueue; vì sao peek lỗi; sửa peek
Sửa enqueue():
Sau khi gắn nút mới vào sau tail, cần cập nhật tail trỏ tới nút mới:

    self.tail.next = node
    self.tail = node
Sau khi sửa enqueue(), chuỗi nút đúng là:
head                         tail
 |                             |
 v                             v
TK101 -> TK102 -> TK103 -> None
Tuy nhiên, peek() cũ lại trả về self.tail.value nên kết quả là TK103.
Trong khi đó, đơn được đóng gói tiếp theo nằm ở đầu hàng, tức là head.
Vì vậy sửa peek() thành:
    return self.head.value

3. Hàng rỗng rồi thêm 2 đơn
Sau khi enqueue đủ ba đơn và dequeue lần lượt TK101, TK102, TK103, nếu chưa sửa dequeue() thì trạng thái sẽ như sau:
| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
| Sau khi lấy TK101 | TK102 | TK103 | TK102 -> TK103 |
| Sau khi lấy TK102 | TK103 | TK103 | TK103 |
| Sau khi lấy TK103 | None | TK103 | Rỗng |
Sau lần dequeue lấy TK103:
- head = None.
- tail vẫn trỏ tới nút TK103.
- _size = 0.
Khi enqueue("TK104"), chương trình thấy tail khác None nên gắn TK104 vào sau nút TK103. Tuy nhiên head vẫn là None nên hàng đợi vẫn được xem là rỗng.
Khi enqueue("TK105"), liên kết tiếp theo của TK103 lại bị thay đổi. Vì vậy hai đơn mới không được quản lý đúng trong hàng đợi.
Nguyên nhân là dequeue() chưa cập nhật tail khi lấy hết phần tử cuối cùng.

4. Sửa dequeue; tail is None
Sau khi cập nhật head trong dequeue(), cần kiểm tra xem head có bằng None hay không.
Nếu head bằng None thì hàng đợi đã hết đơn, lúc đó phải đưa tail về None:
    if self.head is None:
        self.tail = None
Khi đó:
- head = None.
- tail = None.
- _size = 0.
Vì sao enqueue() dựa vào tail is None để nhận biết hàng rỗng?
Khi hàng đợi rỗng, cả head và tail đều bằng None.
Khi thêm đơn đầu tiên, nút mới phải vừa là head vừa là tail.
Khi hàng đợi đã có đơn, tail trỏ tới nút cuối cùng. Ta gắn nút mới vào sau tail rồi cập nhật tail.
Do đó, kiểm tra tail is None giúp xác định hàng đợi rỗng để thêm nút đúng cách.

5. Big-O; nếu không có tail
- enqueue(): O(1), thêm nút vào cuối thông qua tail.
- dequeue(): O(1), lấy nút đầu thông qua head.
- peek(): O(1), truy cập trực tiếp nút head.
- size(): O(1), trả về biến _size.
Nếu không có tail, enqueue() phải bắt đầu từ head và duyệt lần lượt đến nút cuối cùng để thêm đơn.
Vì phải duyệt qua n nút nên enqueue() sẽ có độ phức tạp O(n).

6. Bộ dữ liệu thử
| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng có 1 đơn: thêm A, peek, dequeue | peek trả về A, dequeue trả về A, size = 0 | Đúng |
| Lấy hết rồi thêm lại: thêm A, lấy A, thêm X và Y | Lấy tiếp X rồi Y | Đúng |
| Peek khi rỗng: tạo hàng đợi rỗng rồi gọi peek() | IndexError("hàng đợi rỗng") | Đúng |
| Thêm xen kẽ lấy: thêm A, lấy A, thêm B và C, lấy tiếp | Lấy B rồi C | Đúng |
Vì sao test kiểm tra q.tail is None ngay sau khi lấy hết?
Khi lấy hết đơn, dequeue() vẫn có thể trả về đúng giá trị cuối cùng dù tail chưa được cập nhật.
Tuy nhiên, nếu tail vẫn trỏ tới nút cũ thì trạng thái hàng đợi không đúng.
Khi thêm đơn mới, enqueue() có thể gắn nút sai vị trí vì vẫn nghĩ hàng đợi chưa rỗng.
Vì vậy test kiểm tra q.tail is None để bảo đảm hàng đợi thực sự trở về trạng thái rỗng, không chỉ kiểm tra kết quả trả về của dequeue().
