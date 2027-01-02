# Honda Vario 2017 — VarioMap & ESP32-S3 Smart Dashboard

Hệ thống đồng hồ phụ thông minh **ESP32-S3 (2.8" ST7789)** + ứng dụng Android **VarioMap** cho xe máy **Honda Vario 2017**.

## Tải trực tiếp bản mới nhất
- **App Android VarioMap (`v2.4`, build 14):** [VarioMap.apk](https://raw.githubusercontent.com/nguyentrung22021996-lgtm/Honda/main/VarioMap.apk) | [update.json](https://raw.githubusercontent.com/nguyentrung22021996-lgtm/Honda/main/update.json)
- **Firmware ESP32-S3 OTA (`v2.8`, build 10):** [firmware.bin](https://raw.githubusercontent.com/nguyentrung22021996-lgtm/Honda/main/firmware.bin) | [fw_update.json](https://raw.githubusercontent.com/nguyentrung22021996-lgtm/Honda/main/fw_update.json)

## Tính năng nổi bật
- **Dẫn đường Xe máy tắt màn hình (Valhalla Scooter + Google Maps ngầm):** Share link Google Maps bắt chuẩn tọa độ 99%, dẫn đường Xe máy biết đi hẻm / tránh cao tốc (tự vẽ lại đường sau 6 giây nếu rẽ nhầm), HOẶC chạy song song Google Maps thật tắt màn hình để hiện biển rẽ đồ họa 2 dòng (`Rẽ trái / Rẽ phải / Quay đầu / Đích` + số mét + tên đường tiếng Việt có dấu) ngay trên nền Google Maps + kẹt xe!
- **Tiếng Việt có dấu sắc nét (UTF-8 Smooth Font):** toàn bộ giao diện ESP32-S3, tên người gọi, tin nhắn Zalo/Messenger/Telegram/SMS, tên bài nhạc và tên đường dẫn đường; cho phép **đổi tên xe** hiển thị trên đồng hồ trực tiếp từ điện thoại.
- **Bản đồ kéo mượt 0ms:** trượt cục bộ trên PSRAM 0ms độ trễ + Frame-ACK chống dồn hàng đợi TCP, tự bám lại GPS sau 8 giây, hiện ETA quãng đường & thời gian đến.
- **Nhắc bảo dưỡng (`Bão Dưỡng Ní Ơi!`):** tự cộng ODO/Trip bền vững vào Flash, nhắc thay **Nhớt máy / Nước mát / Nhớt láp**.
- **Tự động cập nhật không dây (OTA) từ GitHub:** cả App Android lẫn Firmware ESP32-S3 đều tự tải và cập nhật trực tiếp qua Wi-Fi không cần cắm cáp.
