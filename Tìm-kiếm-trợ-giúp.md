## Offline

### Help

Nhấn <kbd>F1</kbd> khi đang ở desktop để mở ra chương trình Help của Ubuntu. Nó sẽ hướng dẫn bạn về các tính năng cơ bản nhất của Ubuntu (cụ thể là giao diện Unity).

### Man page

```
TODO Tách ra một trang riêng
```

Ubuntu cũng như các hệ điều hành thuộc dòng Unix khác có một hệ thống tài liệu hướng dẫn sử dụng ngay trong máy khá chi tiết gọi là **man page** (manual page). Để xem một trang man thì bạn mở terminal, gõ `man <tên của manpage bạn muốn xem>`, VD:

```bash
man intro

# Xem hướng dẫn cách dùng lệnh cp (copy)
man cp

# Hướng dẫn về chính lệnh man
man man
```

Để navigate lệnh man thì có một số phím tắt sau:
- <kbd>Up</kbd>/<kbd>Down</kbd>, <kbd>Page Down</kbd> (hoặc <kbd>Space</kbd>)/<kbd>Page Up</kbd> để cuộn lên xuống
- <kbd>/</kbd> sau đó gõ từ khóa để tìm trong trang, một khi đã bắt đầu tìm kiếm thì nhấn <kbd>n</kbd> liên tục để đi tới chỗ match tiếp theo
- <kbd>q</kbd> để thoát
- <kbd>h</kbd> để xem hướng dẫn chi tiết hơn

Các man page được chia thành các section giống như sách hướng dẫn thì được chia thành các chương như sau:

1.   Các lệnh thường dùng
2.   Các hàm hệ thống (của kernel)
3.   Các hàm thư viện (của chương trình bình thường)
4.   Các tập tin đặc biệt (thường thấy trong thư mục `/dev`)
5.   Các định dạng tập tin và quy chuẩn khác (vd như giải thích nội dung của /etc/passwd)
6.   Các trò chơi
7.   Tổng hợp (thường là các quy chuẩn hoặc những thứ xếp nhóm được)
8.   Các lệnh quản trị hệ thống (thường dành cho tài khoản root)

Thường thì không cần phải nêu section khi dùng man nhưng nếu có 2 trang man trùng tên nhưng thuộc 2 section khác nhau thì có thể viết chèn số section để chỉ rõ ra:

```bash
# 2 lệnh sau sẽ ra 2 trang khác nhau
man 1 dirname
man 3 dirname
```

Nếu bạn không biết chính xác trang muốn xem thì có thể dùng `man -k` (tương đương với lệnh `appropos`) để tìm kiếm trong kho dữ liệu của man:

```bash
man -k copy
```

Một vài trang man đáng chú ý:

- `1 intro`, `2 intro`, etc.
- `hier`
- `cp`, `ls`, `mv`

## Online

- Dịch vụ hỏi đáp cộng đồng trực tuyến của Canonical: http://askubuntu.com/
- Dịch vụ tương tự của Ubuntu-VN: http://ask.ubuntu-vn.org/
- Nhóm Facebook của Ubuntu-VN: https://www.facebook.com/groups/foss.vn/
- Chat trực tiếp thông qua IRC: kênh **#ubuntu-vn** trên mạng **Freenode**, https://kiwiirc.com/client/irc.freenode.net/#ubuntu-vn.
