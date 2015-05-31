Đặc trưng của các hệ điều hành dòng Unix như Ubuntu là giao diện dòng lệnh hết sức linh hoạt. Nếu bạn dùng Ubuntu mà chỉ dùng giao diện đồ họa thì đã bỏ qua rất nhiều rồi.

Để bắt đầu dùng dòng lệnh, bạn bật ứng dụng Terminal lên bằng cách ấn nút biểu tượng Ubuntu ở góc trên bên phải, gõ vào Terminal, hoặc nhấn tổ hợp phím tắt <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>T</kbd>. Ngoài ra cũng có thể xem cách bật console bên dưới.

Ở đây bạn sẽ thấy xuất hiện một cửa sổ màu tím đậm, một dòng chữ nhắc và một con trỏ nhấp nháy. Gõ `ls` (list - lệnh liệt kê file trong thư mục hiện tại) và nhấn Enter, bạn sẽ thấy hiện ra danh sách các tập tin và thư mục ở vị trí hiện tại (thư mục nhà riêng Home, `~/`).

### Chạy lệnh với quyền root bằng sudo

Mặc định khi cài đặt bình thường thì Ubuntu có hệ thống phân quyền khá chặt. Bạn là người dùng bình thường và chỉ có thể chỉnh sửa các tập tin và thiết lập của chính mình thôi, không chỉnh được của cả hệ thống. Có một người dùng có quyền cao nhất là người dùng root có thể làm được tất cả mọi thứ. Khi cài đặt phần mềm hay thiết lập hệ thống thì ta thỉnh thoảng phải mượn quyền root bằng cách thêm `sudo` vào đầu lệnh như sau:

```bash
# Lệnh này sẽ báo Permission denied vì bạn không có quyền xem các file của root
ls /root

# Nhưng thêm sudo thì được
sudo ls /root
```

Nếu bạn đang tinh chỉnh nhiều thứ một lúc và không muốn phải gõ sudo liên tục thì có thể dùng `sudo -i` một lần để trở thành root cho cả session:

```bash
# Sau khi chạy lệnh này thì shell của bạn sẽ trở thành shell của root
sudo -i

# Lệnh này sẽ tự động chạy với quyền root
gedit /etc/default/grub
```

### Phím tắt

Shell mặc định của Ubuntu là Bash, sử dụng các phím tắt giống với của Emacs:

- Ctrl + A: về đầu dòng
- Ctrl + A: về cuối dòng
- Alt + D: xóa 1 từ đằng sau con trỏ
- Alt + Backspace: xóa 1 từ đằng trước con trỏ

```
TODO Viết về console và phân biệt vs terminal
```