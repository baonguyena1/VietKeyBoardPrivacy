# Chính sách quyền riêng tư — VietKeyBoard
# Privacy Policy — VietKeyBoard

**Ứng dụng / App:** VietKeyBoard
**Định danh gói / Package:** com.baon.vietkeyboard
**Nhà phát triển / Developer:** Bao Nguyen
**Liên hệ / Contact:** dev.baon@gmail.com
**Cập nhật lần cuối / Last updated:** 2026-07-07

---

## Tiếng Việt

### 1. Tóm tắt
VietKeyBoard là bàn phím tiếng Việt/English cho HarmonyOS. Chúng tôi **không thu thập, không lưu trữ trên máy chủ và không truyền đi** nội dung bạn gõ. Mọi xử lý gõ phím, gợi ý từ và (tuỳ chọn) nhận dạng giọng nói đều diễn ra **hoàn toàn trên thiết bị của bạn**. Chúng tôi không có máy chủ thu thập dữ liệu, không có tài khoản người dùng, không quảng cáo và không chia sẻ dữ liệu với bên thứ ba.

### 2. Dữ liệu chúng tôi KHÔNG thu thập
- Nội dung bạn nhập (văn bản, mật khẩu, tin nhắn) — được xử lý tạm thời trong bộ nhớ để tạo ký tự/gợi ý rồi bỏ đi; **không** ghi log, **không** gửi đi.
- Danh bạ, vị trí, hình ảnh, lịch sử duyệt web, mã định danh thiết bị dùng cho quảng cáo.
- Bất kỳ thông tin nào nhận dạng cá nhân bạn.

### 3. Dữ liệu lưu trên thiết bị (không rời khỏi máy)
Các dữ liệu sau chỉ được lưu cục bộ trong vùng lưu trữ riêng của ứng dụng và không được gửi đi:
- **Cài đặt:** kiểu gõ (Telex/VNI…), bật/tắt rung, âm thanh, gợi ý, hàng số, nhập bằng giọng nói.
- **Emoji dùng gần đây:** để hiển thị lại cho tiện.
- **Model giọng nói đã tải (tuỳ chọn):** tệp model nhận dạng giọng nói tải về theo yêu cầu của bạn.

Bạn có thể xoá toàn bộ dữ liệu này bất cứ lúc nào bằng cách gỡ ứng dụng hoặc xoá dữ liệu ứng dụng trong Cài đặt hệ thống.

### 4. Quyền và mục đích sử dụng
- **Micro (`ohos.permission.MICROPHONE`)** — *tuỳ chọn.* Chỉ được yêu cầu khi bạn **tự bật** tính năng “Nhập bằng giọng nói”. Âm thanh được chuyển thành văn bản **ngay trên thiết bị** (mô hình offline) và **không** được ghi lại hay gửi đi. Không bật tính năng này thì ứng dụng không truy cập micro.
- **Internet (`ohos.permission.INTERNET`)** — *tuỳ chọn.* Chỉ dùng để **tải về model nhận dạng giọng nói** khi bạn chủ động nhấn “Tải xuống”. Ứng dụng **không** gửi nội dung bạn gõ hay bất kỳ dữ liệu cá nhân nào qua Internet. Nếu bạn không dùng nhập bằng giọng nói, ứng dụng không cần kết nối mạng.
- **Rung (`ohos.permission.VIBRATE`)** — tạo phản hồi rung khi gõ phím (có thể tắt trong Cài đặt).

### 5. Trẻ em
Ứng dụng phù hợp với mọi lứa tuổi và không thu thập dữ liệu từ bất kỳ ai, kể cả trẻ em.

### 6. Bên thứ ba
Ứng dụng không tích hợp SDK quảng cáo hay phân tích. Model giọng nói (tuỳ chọn) được tải từ kho lưu trữ công khai của bên cung cấp mô hình; quá trình tải chỉ truyền yêu cầu tải tệp, không kèm dữ liệu cá nhân của bạn.

### 7. Bảo mật
Vì dữ liệu không rời khỏi thiết bị, rủi ro lộ dữ liệu qua mạng gần như không có. Dữ liệu cục bộ được bảo vệ bởi cơ chế cách ly ứng dụng (sandbox) của HarmonyOS.

### 8. Thay đổi chính sách
Khi có thay đổi, bản cập nhật sẽ được đăng tại trang này kèm ngày cập nhật mới.

### 9. Liên hệ
Mọi thắc mắc về quyền riêng tư, vui lòng gửi email: **dev.baon@gmail.com**

---

## English

### 1. Summary
VietKeyBoard is a Vietnamese/English keyboard for HarmonyOS. We **do not collect, store on any server, or transmit** what you type. All keystroke processing, word suggestions, and (optional) speech recognition happen **entirely on your device**. We operate no data-collection servers, have no user accounts, show no ads, and share no data with third parties.

### 2. Data we do NOT collect
- Text you type (messages, passwords, content) — processed transiently in memory to produce characters/suggestions, then discarded; never logged, never transmitted.
- Contacts, location, photos, browsing history, advertising identifiers.
- Any information that personally identifies you.

### 3. Data stored on your device (never leaves it)
Stored only in the app's private storage and never uploaded:
- **Settings:** typing method (Telex/VNI…), haptics, sound, suggestions, number row, voice-input toggles.
- **Recently used emoji:** for quick re-access.
- **Downloaded voice models (optional):** speech-recognition model files you choose to download.

You can erase all of this at any time by uninstalling the app or clearing its data in system Settings.

### 4. Permissions and their purposes
- **Microphone (`ohos.permission.MICROPHONE`)** — *optional.* Requested only when you explicitly enable “Voice input.” Audio is converted to text **on-device** (offline model) and is **never** recorded or transmitted. If you don't enable this feature, the app never accesses the microphone.
- **Internet (`ohos.permission.INTERNET`)** — *optional.* Used only to **download speech-recognition models** when you tap “Download.” The app **never** sends your typed content or any personal data over the network. If you don't use voice input, no network connection is needed.
- **Vibrate (`ohos.permission.VIBRATE`)** — provides key-press haptic feedback (can be turned off in Settings).

### 5. Children
The app is suitable for all ages and collects no data from anyone, including children.

### 6. Third parties
The app integrates no advertising or analytics SDKs. Optional voice models are fetched from the model provider's public repository; the download transmits only the file request, with none of your personal data.

### 7. Security
Because data never leaves the device, network exposure is effectively nil. Local data is protected by HarmonyOS app sandboxing.

### 8. Changes
Updates will be posted on this page with a new "Last updated" date.

### 9. Contact
For any privacy questions, email: **dev.baon@gmail.com**
