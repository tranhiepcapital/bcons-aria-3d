# Bcons Aria 3D — Mô hình tương tác chọn tầng & tầm nhìn ban công

Phiên bản tái dựng mã nguồn mở phục vụ nghiên cứu và học tập của câu lạc bộ **Vibecoding Opensource**.

## Tính năng
- **Mô hình 3D tương tác (Three.js r170):** Xoay quỹ đạo, thu phóng, di chuyển quanh tòa tháp 37 tầng cùng không gian đô thị xung quanh.
- **Thước chọn tầng 1 – 37 & Mặt bằng 2D:** Xem nhanh công năng từng tầng, chọn từng căn hộ (`A01–A19`, `B01–B19`, 6 mẫu căn A–F) trên sơ đồ mặt bằng.
- **Chế độ đứng tại ban công:** Xem tầm nhìn 3D đúng cao độ từng tầng, xoay góc nhìn, so sánh độ thoáng `80°` và các công trình lân cận.
- **6 góc nhìn & 3 chế độ ánh sáng:** Toàn cảnh, Bcons City, Hạ tầng, Làng Đại học, Hồ bơi nội khu, Ảnh phối cảnh; chuyển đổi ánh sáng `Ngày` / `Hoàng hôn` / `Đêm`.
- **Đo khoảng cách & Bảng ước tính giá tham khảo:** Xem lộ trình 3D đến các tiện ích xung quanh và ước tính dòng tiền minh họa (đã gỡ bỏ toàn bộ thông tin liên hệ cá nhân, mã theo dõi và khóa tên miền gốc).

## Chạy cục bộ
```bash
python3 -m http.server 8080
```
Mở trình duyệt tại `http://localhost:8080`.
