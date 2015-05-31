Trên Ubuntu có một vài bộ gõ tiếng Việt khác nhau nhưng thông dụng nhất là **IBus Unikey**.

## IBus Unikey

IBus là một phần mềm quản lý các bộ gõ, ngoài Unikey ra thì còn có thể cài các plugin gõ tiếng Nhật, tiếng Trung, tiếng Hàn,... Trong các bản Ubuntu hiện đại thì IBus đều đã được cài sẵn, chỉ cần cài thêm plugin Unikey.

```
sudo apt-get install ibus-unikey
```

Logout và login một lần để IBus nhận plugin mới cài. Sau đó vào **System Settings > Text Entry**, nhấn dấu cộng và chọn Unikey để thêm vào danh sách các bộ gõ active. Mỗi khi muốn gõ tiếng Việt, nhấn tổ hợp phím <kbd>Super</kbd> + <kbd>Space</kbd> (<kbd>Super</kbd> thông thường là phím có logo Windows ở giữa phím <kbd>Alt</kbd> và <kbd>Ctrl</kbd>).

[[/img/text_entry.png]]
[[/img/text_entry_add_unikey.png]]

### Bàn phím Dvorak hay Colemak

Từ bản 1.5 trở đi, IBus quản lý cả bộ gõ lẫn layout bàn phím. Vậy nên nếu bạn đang gõ Dvorak rồi bật Unikey thì layout bàn phím lại bị đổi ngược lại thành US Standard. Để tạm giải quyết thì có thể sửa file metadata của Unikey như sau:

Chạy lệnh sau, lưu output của nó:

```
/usr/lib/ibus-unikey/ibus-engine-unikey --xml
```

Sửa file `/usr/share/ibus/component/unikey.xml`, thay thế tag `<engines></engines>` bằng nội dung vừa lưu ở lệnh trên và thay thế dòng:

```xml
<layout>us</layout>
```

bằng 

```xml
<layout>default</layout>
```

Kết quả cuối cùng như ở link sau: https://gist.github.com/lewtds/14ca841f7331126ad66b.
Restart IBus hoặc logout/login.

## AVIM

Nếu tất cả các phương án trên đều không được thì có thể cài tạm bộ gõ AVIM dưới dạng extension có thể chạy trên Firefox, Chrome, Thunderbird và một số ứng dụng khác của Mozilla.

- Firefox: https://addons.mozilla.org/en-US/firefox/addon/avim/
- Chrome: https://chrome.google.com/webstore/detail/avim-vietnamese-input-met/opgbbffpdglhkpglnlkiclakjlpiedoh?hl=en
- Thunderbird: https://addons.mozilla.org/en-us/thunderbird/addon/avim/
- Trang chủ AVIM: http://avim.1ec5.org/