# DF Loot Assistant

Ứng dụng Android mẫu dành cho OnePlus Ace 3, giao diện tối.

## Cấu hình hiện tại
- Nhận diện cơ bản bằng ML Kit Text Recognition (OCR).
- Bộ lọc mặc định: Nhặt tất cả (bản hiện tại hiển thị nội dung OCR, không tự nhặt trong game).
- Danh sách ghi chú vật phẩm dự kiến bán sau trận.
- Không root, không tự chạm hoặc điều khiển game.

## Mở và build APK
1. Cài Android Studio bản ổn định có hỗ trợ Android Gradle Plugin 8.7.x.
2. Giải nén dự án, chọn **Open** và mở thư mục `DFLootAssistant`.
3. Chờ Gradle Sync hoàn tất; cần JDK 17.
4. Chọn **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. APK debug thường nằm tại `app/build/outputs/apk/debug/app-debug.apk`.

## Lưu ý
Đây là mã nguồn khởi đầu, chưa phải APK đã biên dịch hoặc kiểm thử trên thiết bị. OCR chỉ đọc chữ trong ảnh; nhận diện chính xác tên/giá trị vật phẩm cần bổ sung bộ dữ liệu và kiểm thử với ảnh thực tế. Không có tính năng tự động thao tác trong game hoặc tự đăng bán.


## Build APK tự động trên GitHub
Dự án có workflow `.github/workflows/build-apk.yml`.
1. Tạo repository GitHub và tải toàn bộ nội dung thư mục dự án lên nhánh `main`.
2. Mở tab **Actions** và chọn **Build Android APK**.
3. Chọn **Run workflow** (hoặc chờ workflow chạy sau khi push).
4. Khi chạy thành công, tải artifact `DF-Loot-Assistant-debug`; bên trong có `app-debug.apk`.
