# AuraKey

Bộ gõ tiếng Việt của [AuraScale](https://www.aurascale.io) cho Mac, Linux và Android: gõ Telex lẫn tiếng Anh trong cùng một dòng, không cần chuyển chế độ. Miễn phí, không thu thập dữ liệu.

| Bạn gõ | Hiện ra |
|---|---|
| `tooi caanf fix bug nayf truwowcs khi deploy` | tôi cần fix bug này trước khi deploy |
| `minhf dungf iPhone vaf macOS nhes` | mình dùng iPhone và macOS nhé |
| `toi khong biet ban dang lam gi` | toi khong biet ban dang lam gi |

## Tải về

- **Mac** (macOS 14 trở lên, chip Apple và Intel): [AuraKey.dmg](../../releases/latest/download/AuraKey.dmg)
- **Ubuntu 22.04, Debian 12 trở lên**: [máy Intel/AMD](../../releases/latest/download/aurakey_amd64.deb), [máy ARM](../../releases/latest/download/aurakey_arm64.deb)
- **Android 8 trở lên**: [AuraKey.apk](../../releases/latest/download/AuraKey.apk)

## Cài trên Mac

**1. Mở `AuraKey.dmg`, bấm đúp vào AuraKey.** Nếu macOS hỏi có mở app tải từ Internet không, bấm **Mở** (Open).

<img src="images/mac-1.png" width="480" alt="Cửa sổ ổ đĩa AuraKey trong Finder">

**2. Bấm Cài đặt.** Không cần mật khẩu máy. Ở màn hình kế tiếp, bấm **Mở Cài đặt Bàn phím**.

<img src="images/mac-2.png" width="480" alt="Màn hình Cài AuraKey với nút Cài đặt">

**3. Ở mục Nguồn đầu vào (Input Sources), bấm Sửa… (Edit…).** Trong bảng vừa hiện, bấm **+** ở góc dưới bên trái.

<img src="images/mac-3.png" width="480" alt="Mục Input Sources có nút Edit…">

<img src="images/mac-4.png" width="640" alt="Danh sách nguồn đầu vào, dấu + ở góc dưới bên trái">

**4. Gõ `AuraKey` vào ô tìm, bấm dòng AuraKey bên phải, bấm Thêm (Add).** Không thấy AuraKey? Thoát hẳn Cài đặt hệ thống bằng ⌘Q rồi mở lại.

<img src="images/mac-5.png" width="564" alt="Dòng AuraKey được chọn, nút Add màu xanh">

**5. Xong.** AuraKey tự được chọn. Bấm **Học cách gõ** để thử năm bài ngắn; mở lại ở menu AuraKey › **Hướng dẫn cách gõ…**

<img src="images/mac-6.png" width="480" alt="Màn hình AuraKey đã sẵn sàng">

Muốn gỡ: xoá AuraKey khỏi Nguồn đầu vào, rồi xoá AuraKey trong `~/Library/Input Methods`.

## Cài trên Linux

Ubuntu và Debian dùng IBus. Đã thử với X11, chưa thử với Wayland.

**1. Mở Terminal và cài gói vừa tải.** Máy ARM, như trong ảnh, dùng `aurakey_arm64.deb`. Dòng `N:` ở cuối không phải lỗi. Cài xong, đăng xuất rồi đăng nhập lại.

```
cd ~/Downloads && sudo apt install ./aurakey_amd64.deb
```

<img src="images/linux-1.png" width="700" alt="Terminal Ubuntu sau khi cài xong gói aurakey">

**2. Vào Settings › Keyboard.** Ở mục Input Sources, bấm **Add Input Source…**

<img src="images/linux-2.png" width="700" alt="Trang Keyboard, mục Input Sources có nút Add Input Source…">

**3. Bấm Vietnamese, chọn Vietnamese (AuraKey), bấm Add.**

<img src="images/linux-3.png" width="422" alt="Dòng Vietnamese (AuraKey) được chọn">

Không có dòng Vietnamese? Bấm dấu **⋮**, gõ `aurakey`, bấm **Other**, rồi chọn Vietnamese (AuraKey).

<img src="images/linux-3b.png" width="422" alt="Tìm aurakey, thấy Vietnamese (AuraKey) trong nhóm Other">

**4. Bấm chữ `en` ở góc trên bên phải màn hình, chọn Vietnamese (AuraKey)**, hoặc nhấn Super + dấu cách. Rồi gõ.

<img src="images/linux-4.png" width="240" alt="Menu bàn phím có English (US) và Vietnamese (AuraKey)">

<img src="images/linux-5.png" width="700" alt="Trình soạn thảo có câu: tôi push code rồi, đi ăn cơm nhé">

Muốn gỡ: xoá AuraKey khỏi Input Sources, rồi chạy `sudo apt remove aurakey`.

## Cài trên Android

Android 8 trở lên. Đã thử trên Pixel 8 và OPPO Find X9, chưa thử trên máy tính bảng.

**1. Tải và cài AuraKey.apk.** Mở file vừa tải rồi bấm Cài đặt (Install). Nếu Android chặn, bấm Cài đặt trong thông báo đó, bật Cho phép từ nguồn này (Allow from this source), rồi quay lại.

<img src="images/android-1.png" width="320" alt="Trang Install unknown apps của Chrome, có công tắc Allow from this source">

**2. Mở AuraKey, bấm Mở cài đặt bàn phím.**

<img src="images/android-2.png" width="320" alt="Màn hình AuraKey, Bước 1: bật AuraKey, nút Mở cài đặt bàn phím">

**3. Bật AuraKey.** Gạt công tắc ở dòng AuraKey, rồi bấm OK ở các hộp hiện ra. Android hỏi câu này với mọi bàn phím cài thêm; AuraKey không xin quyền Internet nên không gửi được gì đi.

<img src="images/android-3.png" width="320" alt="Danh sách bàn phím, dòng AuraKey có công tắc đang tắt">

<img src="images/android-3b.png" width="320" alt="Hộp Attention của Android với nút Cancel và OK">

**4. Quay lại AuraKey, bấm Chọn bàn phím.** Bấm dòng Vietnamese ngay dưới chữ AuraKey. Android cũ hơn có thể trình bày khác: cứ chọn dòng có chữ AuraKey.

<img src="images/android-4.png" width="320" alt="Hộp chọn bàn phím, dưới chữ AuraKey có dòng Vietnamese">

**5. Gõ được ngay.** Thử trong ô Gõ thử. Hàng phía trên bàn phím gợi ý từ có dấu; bấm vào từ nào thì từ đó được dùng.

<img src="images/android-5.png" width="320" alt="Ô Gõ thử có câu: Tôi push code rồi, đi ăn cơm nhé, bàn phím AuraKey gợi ý trường, trưởng, trương">

Muốn gỡ: gỡ app AuraKey như mọi app khác, điện thoại tự về bàn phím cũ.

## Bản mới và dữ liệu

Trên Mac, mỗi ngày một lần AuraKey hỏi GitHub số của bản mới nhất. Nó không gửi gì về bạn hay chữ bạn gõ. Khi có bản mới, menu AuraKey hiện dòng để tải về; mở file vừa tải là cập nhật. Tắt ở menu AuraKey › **Báo khi có bản mới**.

Trên Linux và Android, AuraKey không tự kiểm tra: xem bản mới ở trang này. Trên Android, app không xin quyền Internet; cài file mới đè lên bản cũ, danh sách từ của bạn còn nguyên.

## Mã nguồn và giấy phép

AuraKey theo giấy phép [GPL-3.0](LICENSE). Repo này chỉ chứa bản tải về; mã nguồn của mỗi bản nằm ngay trong [bản phát hành đó](../../releases/latest), file `aurakey-source.tar.gz`.

Giấy phép áp dụng cho mã nguồn, không gồm tên và logo. Tên và logo AuraKey là của AuraScale; nếu bạn phát hành bản sửa đổi, hãy dùng tên và logo khác.

Phần xử lý Telex là của [Vikey](https://github.com/tonyminibot/Vikey) (Tony Dinh), dựa trên [OpenKey](https://github.com/tuyenvm/OpenKey) (Tuyen Mai). Cảm ơn hai tác giả.

## Báo lỗi

Mở một [issue](../../issues), ghi đúng các phím bạn đã gõ và chữ hiện ra. Đừng gửi mật khẩu thật.
