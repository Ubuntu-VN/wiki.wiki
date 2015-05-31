Trên Ubuntu có một vài bộ gõ tiếng Việt khác nhau nhưng thông dụng nhất là **IBus Unikey**.

## IBus Unikey

IBus là một phần mềm quản lý các bộ gõ, ngoài Unikey ra thì còn có thể cài các plugin gõ tiếng Nhật, tiếng Trung, tiếng Hàn,... Trong các bản Ubuntu hiện đại thì IBus đều đã được cài sẵn, chỉ cần cài thêm plugin Unikey.

```
sudo apt-get install ibus-unikey
```

Logout và login một lần để IBus nhận plugin mới cài. Sau đó vào **System Settings > Text Entry**, nhấn dấu cộng và chọn Unikey để thêm vào danh sách các bộ gõ active. Mỗi khi muốn gõ tiếng Việt, nhấn tổ hợp phím <kbd>Super</kbd> + <kbd>Space</kbd> (<kbd>Super</kbd> thông thường là phím có logo Windows ở giữa phím <kbd>Alt</kbd> và <kbd>Ctrl</kbd>).

[[/img/text_entry.png]]
[[/img/text_entry_add_unikey.png]]

## AVIM

Nếu tất cả các phương án trên đều không được thì có thể cài tạm bộ gõ AVIM dưới dạng extension có thể chạy trên Firefox, Chrome, Thunderbird và một số ứng dụng khác của Mozilla.

- Firefox: https://addons.mozilla.org/en-US/firefox/addon/avim/
- Chrome: https://chrome.google.com/webstore/detail/avim-vietnamese-input-met/opgbbffpdglhkpglnlkiclakjlpiedoh?hl=en
- Thunderbird: https://addons.mozilla.org/en-us/thunderbird/addon/avim/
- Trang chủ AVIM: http://avim.1ec5.org/