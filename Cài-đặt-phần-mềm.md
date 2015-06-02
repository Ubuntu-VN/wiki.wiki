## Dùng Ubuntu Software Center

Ubuntu Software Center (USC) là một Trung tâm ứng dụng (kho ứng dụng) của Ubuntu, tương tự như Apple Apps Store trên iOS hay Google Play Store (CH Play) trên Android. Hầu hết các phần mềm trên Ubuntu đều có thể cài đặt dễ dàng thông qua USC theo các bước sau:
```
Bước 1: Mở USC.
```
# Click vào Dashboard trên thanh Laucher bên trái.
# Gõ vào ô tìm kiếm: Ubuntu Software Center.
# Click vào biểu tượng USC hình cái túi màu vàng cam xuất hiện trên Dashboard.
```
Bước 2: Tìm ứng dụng cần cài đặt.
```
# Trong cửa sổ của USC bạn có thể tìm kiếm ứng dụng bằng cách gõ tên ứng dụng vào ô tìm kiếm.
# Hoặc có thể tìm ứng dụng theo các mục phân loại ở cột bên trái. Ví dụ:
Bạn chọn mục: Education để tìm và cài đặt các ứng dụng về Giáo dục.
```
Bước 3: Cài ứng dụng.
```
# Sau khi tìm thấy ứng dụng cần cài đặt, bạn click vào nút Install để cài đặt
# Bạn cũng có thể click vào More Info để xem thêm thông tin về ứng dụng.
# Sau khi click Install, sẽ có một cửa sổ nhỏ hiện lên yêu cầu bạn nhập mật khẩu của bạn để cài đặt ứng dụng. Gõ đúng mật khẩu và click Authenticate.
# Đợi quá trình download và cài đặt kết thúc.
```
Lưu ý:
```
# Trong quá trình USC đang cài đặt một ứng dụng, bạn có thể tiếp tục chọn cài đặt các ứng dụng khác. Các ứng dụng bạn chọn sẽ được thêm vào hàng chờ và được cài đặt lần lượt.
# Để hủy bỏ ứng dụng đang chờ cài đặt, bạn click vào nút x màu đỏ cạnh tiến trình cài đặt ứng dụng.
```

## Hệ thống gói phần mềm

Hệ thống ứng dụng của Ubuntu gọi là repository (kho phần mềm, hay gọi tắt là repo). Ở đây, phần mềm được phân ra làm các gói (package), lưu trên các server đảm bảo của Canonical. Các gói này nói chung là an toàn vì đã được kiểm duyệt bởi cộng đồng và được ký điện tử bởi các thành viên chủ chốt nên yên tâm là không bao giờ có virus. Dưới đây là một số lệnh cơ bản để làm việc với package:

> Xem trang [[Dòng lệnh]] nếu bạn chưa biết dùng lệnh.

```bash
# Cập nhật danh sách gói từ server. Nên chạy trước các thao tác khác.
sudo apt-get update

# Cập nhật các phần mềm đã cài trên máy
sudo apt-get upgrade

# Cài đặt Firefox
sudo apt-get install firefox

# Gỡ cài đặt
sudo apt-get remove firefox
```

Nếu bạn không biết chính xác tên gói thì có thể dùng `apt-cache search` để tìm kiếm:

```bash
# chú ý là không cần dùng sudo
apt-cache search <từ khóa>
```

Liệt kê danh sách file của một gói đã cài:

```
dpkg -L firefox | less
```

## Một số vấn đề với apt

```
TODO To be written
```

## Tham khảo thêm

- https://help.ubuntu.com/community/InstallingSoftware