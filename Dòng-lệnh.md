Đặc trưng của các hệ điều hành dòng Unix như Ubuntu là giao diện dòng lệnh hết sức linh hoạt. Nếu bạn dùng Ubuntu mà chỉ dùng giao diện đồ họa thì đã bỏ qua rất nhiều rồi.

Để bắt đầu dùng dòng lệnh, bạn bật ứng dụng Terminal lên bằng cách ấn nút biểu tượng Ubuntu ở góc trên bên trái, gõ vào Terminal, hoặc nhấn tổ hợp phím tắt <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>T</kbd>. Ngoài ra cũng có thể xem cách bật console bên dưới.

Ở đây bạn sẽ thấy xuất hiện một cửa sổ màu tím đậm, một dòng chữ nhắc và một con trỏ nhấp nháy. Gõ `ls` (list - lệnh liệt kê file trong thư mục hiện tại) và nhấn Enter, bạn sẽ thấy hiện ra danh sách các tập tin và thư mục ở vị trí hiện tại (thư mục nhà riêng Home, `~/`).

[[/img/terminal.png]]

### Cấu trúc cây thư mục

> **TODO:** To be written

### Permission của tập tin

> **TODO:** To be written

### Chạy lệnh với quyền root bằng sudo

Mặc định khi cài đặt bình thường thì Ubuntu có hệ thống phân quyền khá chặt. Bạn là người dùng bình thường và chỉ có thể chỉnh sửa các tập tin và thiết lập của chính mình thôi, không chỉnh được của cả hệ thống. Có một người dùng có quyền cao nhất là người dùng root có thể làm được tất cả mọi thứ. Khi cài đặt phần mềm hay thiết lập hệ thống thì ta thỉnh thoảng phải mượn quyền root bằng cách thêm `sudo` vào đầu lệnh như sau:

```bash
# Lệnh này sẽ báo Permission denied vì bạn không có quyền
# xem các file của root
ls /root

# Nhưng thêm sudo thì được.
sudo ls /root
```

Khi dùng sudo, bạn sẽ được hỏi mật khẩu, cứ gõ vào rồi nhấn Enter. Mật khẩu sẽ không hiển thị theo kiểu dấu sao như thông thường.

Nếu bạn đang tinh chỉnh nhiều thứ một lúc và không muốn phải gõ `sudo` liên tục thì có thể dùng `sudo -i` một lần để trở thành root cho cả session:

```bash
# Sau khi chạy lệnh này thì shell của bạn sẽ trở thành shell của root
sudo -i

# Lệnh này sẽ tự động chạy với quyền root
gedit /etc/default/grub
```

### Phím tắt

Shell mặc định của Ubuntu là Bash, sử dụng các phím tắt giống với của Emacs:


Phím tắt | Ý nghĩa
--- | ---
<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>C</kbd>| Copy
<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>V</kbd>| Paste
<kbd>Ctrl</kbd> + <kbd>C</kbd>| Dừng lệnh đang chạy
<kbd>Ctrl</kbd> + <kbd>D</kbd>| Thoát terminal (literally là nó gửi một ký tự EOF, nếu bạn học lập trình sẽ hiểu)
<kbd>Ctrl</kbd> + <kbd>A</kbd> hoặc <kbd>Home</kbd>| Về đầu dòng
<kbd>Ctrl</kbd> + <kbd>E</kbd> hoặc <kbd>End</kbd>| Về cuối dòng
<kbd>Alt</kbd> + <kbd>B</kbd>| Nhảy con trỏ 1 từ về phía trước (từ là các đoạn text phân cách bằng dấu cách), rất tiện để nhảy qua các option của một lệnh dài
<kbd>Alt</kbd> + <kbd>F</kbd>| Nhảy con trỏ 1 từ về phía sau
<kbd>Alt</kbd> + <kbd>D</kbd>| Xóa 1 từ đằng sau con trỏ
<kbd>Alt</kbd> + <kbd>Backspace</kbd>| Xóa 1 từ đằng trước con trỏ
<kbd>Ctrl</kbd> + <kbd>R</kbd>| Tìm kiếm trong history. Chỉ cần gõ một vài ký tự của một lệnh đã dùng, nhấn <kbd>Ctrl</kbd> + <kbd>R</kbd> liên tục đến khi tìm thấy đúng lệnh đó rồi Enter để chạy nó.

```
TODO Viết về console và phân biệt vs terminal
```
