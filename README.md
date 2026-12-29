# AuraKey

Bộ gõ tiếng Việt của [AuraScale](https://www.aurascale.io) cho Mac và Linux: gõ Telex lẫn tiếng Anh trong cùng một dòng, không cần chuyển chế độ. Miễn phí, không thu thập dữ liệu.

| Bạn gõ | Hiện ra |
|---|---|
| `tooi caanf fix bug nayf truwowcs khi deploy` | tôi cần fix bug này trước khi deploy |
| `minhf dungf iPhone vaf macOS nhes` | mình dùng iPhone và macOS nhé |
| `toi khong biet ban dang lam gi` | toi khong biet ban dang lam gi |

## Tải về

- **Mac** (macOS 14 trở lên, chip Apple và Intel): [AuraKey.dmg](../../releases/latest/download/AuraKey.dmg)
- **Ubuntu 22.04, Debian 12 trở lên**: [máy Intel/AMD](../../releases/latest/download/aurakey_amd64.deb), [máy ARM](../../releases/latest/download/aurakey_arm64.deb)

## Cài trên Mac

1. Mở `AuraKey.dmg`, bấm đúp vào AuraKey, bấm **Cài đặt**.
2. Bấm nút AuraKey đưa ra để mở Cài đặt Bàn phím. Ở mục Nguồn đầu vào (Input Sources), bấm **Sửa…** (Edit…).
3. Bấm **+**, chọn Tiếng Việt (Vietnamese), chọn AuraKey, bấm **Thêm** (Add).

Sau khi cài, AuraKey mở phần học cách gõ gồm năm bài ngắn. Mở lại ở menu AuraKey › **Hướng dẫn cách gõ…**

## Cài trên Linux

1. Chạy `sudo apt install ./aurakey_amd64.deb` (máy ARM: `./aurakey_arm64.deb`) trong thư mục vừa tải.
2. Đăng xuất rồi đăng nhập lại.
3. Vào Settings › Keyboard › Input Sources, bấm **+**, chọn Vietnamese, chọn AuraKey.

## Bản mới và dữ liệu

Trên Mac, mỗi ngày một lần AuraKey hỏi GitHub số của bản mới nhất. Nó không gửi gì về bạn hay chữ bạn gõ. Khi có bản mới, menu AuraKey hiện dòng để tải về; mở file vừa tải là cập nhật. Tắt ở menu AuraKey › **Báo khi có bản mới**.

Trên Linux, AuraKey không tự kiểm tra: xem bản mới ở trang này.

## Mã nguồn và giấy phép

AuraKey theo giấy phép [GPL-3.0](LICENSE). Repo này chỉ chứa bản tải về; mã nguồn của mỗi bản nằm ngay trong [bản phát hành đó](../../releases/latest), file `aurakey-source.tar.gz`.

Phần xử lý Telex là của [Vikey](https://github.com/tonyminibot/Vikey) (Tony Dinh), dựa trên [OpenKey](https://github.com/tuyenvm/OpenKey) (Tuyen Mai). Cảm ơn hai tác giả.

## Báo lỗi

Mở một [issue](../../issues), ghi đúng các phím bạn đã gõ và chữ hiện ra. Đừng gửi mật khẩu thật.
