# PawSense SmartBox — Dự án Build App Android (.APK)

Đây là mã nguồn hoàn chỉnh (React + Tailwind CSS + Recharts + Capacitor) để đóng gói ứng dụng **PawSense SmartBox** thành file `.apk` cài đặt trực tiếp lên điện thoại Android.

---

## Cách 1: Xuất file `.apk` tự động trên mây bằng GitHub (Khuyên dùng — KHÔNG cần cài Android Studio)

1. Tạo một repository mới trên [GitHub](https://github.com/new) (ví dụ tên `pawsense-smartbox`).
2. Giải nén file `.zip` này và đẩy toàn bộ thư mục bên trong lên repository đó (đảm bảo có thư mục ẩn `.github/workflows/build-apk.yml`).
3. Trên GitHub, bấm vào tab **Actions** → chọn workflow **Build PawSense Android APK**.
4. Chờ khoảng 3–4 phút cho đến khi hiện dấu tick xanh lá ✅.
5. Bấm vào lượt chạy thành công đó → cuộn xuống mục **Artifacts** → tải về **PawSense-SmartBox-APK**, giải nén sẽ có file `PawSense-SmartBox.apk`.
6. Gửi file `PawSense-SmartBox.apk` sang điện thoại Android và mở để cài đặt!

---

## Cách 2: Tự build file `.apk` trên máy tính (Windows / macOS)

### Yêu cầu cài sẵn:
- **Node.js** (bản 18 hoặc 20)
- **Java JDK 17** và **Android Studio** (có cài Android SDK)

### Chạy lệnh nhanh:
- **Trên Windows:** Nhấp đúp file `build-apk.bat`.
- **Trên macOS / Linux:** Mở Terminal trong thư mục dự án và chạy:
  ```bash
  chmod +x build-apk.sh
  ./build-apk.sh
  ```
- Hoặc mở bằng Android Studio để ký bản phát hành:
  ```bash
  npm install
  npm run android:init
  npm run android:open
  ```
  Sau đó trong Android Studio chọn **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

File `.apk` tạo ra nằm tại:
`android/app/build/outputs/apk/debug/app-debug.apk`
