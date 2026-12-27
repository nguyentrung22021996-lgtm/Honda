# Honda Vario 2017 — VarioMap & ESP32-S3 Smart Dashboard

Hệ thống đồng hồ phụ thông minh **ESP32-S3 (2.8" ST7789)** + ứng dụng Android **VarioMap** cho xe máy **Honda Vario 2017**.

## Tải trực tiếp bản mới nhất
- **App Android VarioMap (`v2.1`, build 11):** [VarioMap.apk](https://raw.githubusercontent.com/nguyentrung22021996-lgtm/Honda/main/VarioMap.apk) | [update.json](https://raw.githubusercontent.com/nguyentrung22021996-lgtm/Honda/main/update.json)
- **Firmware ESP32-S3 OTA (`v2.2`, build 4):** [firmware.bin](https://raw.githubusercontent.com/nguyentrung22021996-lgtm/Honda/main/firmware.bin) | [fw_update.json](https://raw.githubusercontent.com/nguyentrung22021996-lgtm/Honda/main/fw_update.json)

## Tính năng nổi bật
- **Tiếng Việt có dấu sắc nét (UTF-8 Smooth Font):** toàn bộ giao diện ESP32-S3, tên người gọi, tin nhắn Zalo/Messenger/Telegram/SMS, tên bài nhạc và tên đường dẫn đường hiển thị đầy đủ dấu tiếng Việt; cho phép **đổi tên xe** hiển thị trên đồng hồ trực tiếp từ app điện thoại.
- **Bản đồ chạy ngầm mượt 0ms (Google Maps + kẹt xe / Tự động Ngày-Đêm / Vệ tinh / OSM):** tắt màn hình điện thoại bỏ túi vẫn chạy mượt, trượt cục bộ trên PSRAM 0ms độ trễ + Frame-ACK chống dồn hàng đợi TCP, tự bám lại GPS sau 8 giây, hiện ETA quãng đường & thời gian đến.
- **Nhắc bảo dưỡng (`Bão Dưỡng Ní Ơi!`):** tự cộng ODO/Trip bền vững vào Flash, nhắc thay **Nhớt máy / Nước mát / Nhớt láp**.
- **Cuộc gọi, Tin nhắn & Điều khiển Nhạc:** 4 tab chính (`DASH | Bản đồ | Gọi/Tin | Cài đặt`), nghe/từ chối/tắt cuộc gọi SIM & Zalo/Mess/Tele, đọc 8 tin nhắn gần nhất, điều khiển Spotify / YouTube Music / Zing MP3.
- **Tự động cập nhật không dây (OTA) từ GitHub:** cả App Android lẫn Firmware ESP32-S3 đều tự tải và cập nhật trực tiếp qua Wi-Fi không cần cắm cáp.
