[[_TOC_]]

## Dùng Software Center

```
TODO To be written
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