# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Sau lần thêm TK101, head và tail cùng trỏ tới nút TK101.

Sau lần thêm TK102, TK102 được nối sau TK101. Tuy nhiên, tail vẫn trỏ tới TK101 vì mã cũ chưa cập nhật tail.

Sau lần thêm TK103, mã lại nối TK103 vào sau TK101. Liên kết tới TK102 bị ghi đè nên TK102 không còn truy cập được từ head. Lúc này head trỏ tới TK101, tail vẫn trỏ tới TK101, và TK103 nằm sau TK101.

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

Sau khi nối node mới vào tail.next, phải chuyển tail sang node mới. Nếu không cập nhật tail thì lần enqueue kế tiếp vẫn nối vào nút cũ và ghi đè đường dẫn tới đơn vừa thêm.

Khi enqueue đã đúng, tail trỏ tới đơn mới nhất ở cuối hàng. Vì vậy peek lấy tail.value sẽ hiện đơn vào sau cùng, không phải đơn được đóng gói tiếp theo. Đơn tiếp theo nằm ở đầu hàng nên peek phải trả về head.value.

## 3. Hàng rỗng rồi thêm 2 đơn

Sau khi đã sửa enqueue và peek, thao tác dequeue TK101 rồi TK102 chỉ dời head sang nút kế tiếp. Khi lấy TK103 là nút cuối cùng, head trở thành None. Nếu không cập nhật tail, tail vẫn trỏ vào node TK103 đã lấy ra. Lúc enqueue TK104, điều kiện tail is None không nhận ra hàng đang rỗng; TK104 bị nối sau node cũ, còn head vẫn None.

| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
| Trước khi lấy TK103 | TK103 | TK103 | TK103 |
| Lấy TK103, nếu dequeue chưa sửa | None | TK103 cũ | Hàng không còn head trỏ tới node nào |
| Thêm TK104, nếu dequeue chưa sửa | None | TK103 cũ | TK103 cũ → TK104, nhưng head vẫn None |
| Lấy TK103, sau khi dequeue được sửa | None | None | Rỗng |
| Thêm TK104 rồi TK105 | TK104 | TK105 | TK104, sau đó TK105 |

## 4. Sửa dequeue; tail is None

Sau khi dequeue dời head, nếu head trở thành None thì phải đặt tail về None. Như vậy hai đầu đều biểu diễn đúng trạng thái hàng rỗng. Enqueue dựa vào tail is None để biết có cần khởi tạo cả head lẫn tail cho node đầu tiên hay nối node sau tail hiện tại. Nếu tail cũ không được xóa, node mới sẽ gắn vào một node đã bị lấy khỏi hàng và head không thể tới được node mới.

## 5. Big-O; nếu không có tail

enqueue là O(1) vì nối node mới trực tiếp sau tail. dequeue là O(1) vì dời head sang nút kế tiếp. peek là O(1) vì đọc trực tiếp giá trị tại head. size là O(1) vì đọc biến _size. Nếu không lưu tail, enqueue phải đi từ head qua từng node để tìm node cuối, nên mất O(n).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng có một đơn A; xem đầu, lấy đơn, kiểm tra size | peek trả A; dequeue trả A; size bằng 0 và head, tail đều None | Đạt |
| Hàng có A; lấy hết; thêm X, Y; lấy tiếp | dequeue lần lượt trả X rồi Y; hàng rỗng sau đó | Đạt |
| Hàng rỗng; gọi peek | Báo IndexError("hàng đợi rỗng") | Đạt |
| Thêm A, B; lấy A; thêm C; lấy tiếp | peek trước khi lấy là A; dequeue lần lượt trả A, B, C | Đạt |

Test có sẵn kiểm tra q.tail is None sau khi lấy hết vì giá trị dequeue đúng chưa đủ chứng minh cấu trúc hàng đợi đúng. Tail còn trỏ tới node cũ có thể khiến lần enqueue sau nối vào một node đã bị lấy ra, làm các đơn mới không tới được từ head.
