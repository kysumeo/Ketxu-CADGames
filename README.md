# Ketxu's Tools - kCADGames (DINO for AutoCAD)

[![Download Latest](https://img.shields.io/github/v/release/kysumeo/Ketxu-CADGames?label=Download%20Latest&color=00d28c&style=for-the-badge)](https://github.com/kysumeo/Ketxu-CADGames/releases/latest)
[![AutoCAD](https://img.shields.io/badge/AutoCAD-.NET%204.8%20%7C%208.0%20%7C%2010.0-0696D7?style=for-the-badge)](https://github.com/kysumeo/Ketxu-CADGames)
[![License](https://img.shields.io/badge/License-Freeware%20(Non--Commercial)-f59e0b?style=for-the-badge)](./LICENSE)

> 📥 **Tải bản mới nhất (.VLX):** [**Download Latest Release**](https://github.com/kysumeo/Ketxu-CADGames/releases/latest) &nbsp;|&nbsp; 📦 [**Tất cả phiên bản**](https://github.com/kysumeo/Ketxu-CADGames/releases) &nbsp;|&nbsp; 💻 [**GitHub Repository**](https://github.com/kysumeo/Ketxu-CADGames)

**kCADGames** là bộ trò chơi giải trí tích hợp trực tiếp trong môi trường **AutoCAD**, phát triển bởi **@Kỹ sư Méo (Nguyễn Sơn Tùng / Ketxu)**. Trò chơi đầu tiên trong bộ là **DINO** — phiên bản làm mới hoàn toàn dựa trên cảm hứng Chrome T-Rex Runner, bổ sung cơ chế địa hình dị biến, vật phẩm sức mạnh, Zoom kiểu CAD và Bảng Phong Thần Online.

---

## 1. So sánh nâng cấp so với Chrome Dino gốc

| Tính năng | Chrome Dino gốc | kCADGames - DINO |
| :--- | :--- | :--- |
| **Môi trường chạy** | Trình duyệt khi mất mạng | Chạy trực tiếp bên trong **AutoCAD** (hỗ trợ đa đời `.NET 4.8 / 8.0 / 10.0` trong duy nhất 1 file `.VLX`). |
| **Ngụy trang & Boss Key** | Không có | Tự đồng bộ **màu nền Model/Layout AutoCAD**; nhấn phím `` ` `` để ẩn/hiện tức thì và tự tạm dừng game, trả focus sạch về vùng vẽ CAD. |
| **Camera Zoom & Cỡ Form** | Cố định | **Cuộn chuột** để Zoom vào/ra real-time như thao tác trên CAD (`0.6x – 1.8x`), Zoom càng sát hệ số nhân điểm càng cao; **`Ctrl + Cuộn`** co giãn cỡ cửa sổ Form. |
| **Giao diện & Bảng màu** | Đơn sắc (Ngày/Đêm) | **5 bộ màu** đổi nhanh bằng phím `Tab` (`MONO`, `MÀU`, `NEON`, `CAD`, `RETRO`) kết hợp chu kỳ Ngày/Đêm và đồng hồ đếm thời gian chơi thực. |
| **Địa hình dị biến (từ 30s)** | Chỉ có mặt đất phẳng | Xuất hiện **Hố vực** (gồm cả vực rộng thử thách), **Bệ nhảy tầng 2**, **Bẫy nước** (trượt tăng tốc bất ngờ, giữ nguyên sức bật), **Bãi cát vàng** (làm chậm & giảm sức bật). |
| **Vật phẩm Power-Up** | Không có | 4 loại vật phẩm: **Tàng hình 8s (`S`)**, **Đạn bắn phá chướng ngại (`F`)**, **Tia Laser rực lửa 10s (`L`)**, **Nhân đôi điểm 8s (`2x`)**. |
| **Chướng ngại vật nâng cao** | Xương rồng & Chim bay thẳng | Bổ sung **Chim bay lượn sóng**, **Thùng gỗ kiên cố** (chặn đạn), **Thiên thạch rơi chéo** và sự kiện **FATAL ERROR RUSH** định kỳ thưởng lớn khi sống sót. |
| **Điều khiển linh hoạt** | `Space`, `↑`, `↓` | Hỗ trợ đủ cả **WASD + Mũi tên + Chuột phải nhảy + `→ / D` tăng tốc chủ động + `F` bắn đạn** kèm *Jump Buffering* phản hồi nhạy. |
| **Bảng Phong Thần Online** | Chỉ lưu điểm cao nhất trên máy | **Top 10 Online** phong cách Cyber/Hacker hiển thị Huy chương Top 3, Vương miện hạng 1, **Địa phương theo IP** (Tỉnh/TP, Quốc gia), thời gian và phiên bản. |
| **Tự động cập nhật** | Không | Kiểm tra & tải ngầm bản `.VLX` mới nhất vào thư mục `Downloads` mà không làm chậm quá trình khởi động AutoCAD. |

---

## 2. Phím điều khiển & Lệnh AutoCAD

### Lệnh trong AutoCAD
* `DINO` — Mở (hoặc hiện lại) cửa sổ game DINO.
* `DINOSIZE` — Thiết lập tỉ lệ kích thước cửa sổ game so với màn hình AutoCAD (`30% – 98%`).
* `DINOOFF` — Tắt hẳn phiên game hiện tại và hủy phím nóng.

### Điều khiển trong game
| Phím / Thao tác | Tác dụng |
| :--- | :--- |
| `SPACE` / `↑` / `W` / `Chuột phải` | Bắt đầu, Nhảy, Chơi lại |
| `Ctrl` / `↓` / `S` | Cúi người (hoặc rơi nhanh khi đang trên không) |
| `→` / `D` | Tăng tốc chủ động |
| `F` | Bắn đạn phá chướng ngại vật (khi có đạn) |
| `Cuộn chuột` | Phóng to / thu nhỏ thế giới game (nhân hệ số điểm theo mức Zoom) |
| `Ctrl + Cuộn chuột` | Co giãn kích thước cửa sổ game |
| `Tab` | Chuyển đổi 5 bộ màu (`MONO`, `MÀU`, `NEON`, `CAD`, `RETRO`) |
| `M` | Bật / tắt âm thanh |
| `F1` | Ẩn / hiện bảng hướng dẫn phím khi đang chơi |
| `B` | Mở Bảng Phong Thần Online (khi Game Over) |
| `` ` `` (dưới phím `ESC`) | Ẩn/hiện nhanh game (tự tạm dừng & quay về AutoCAD) |
| `ESC` | Đóng game và trả focus về AutoCAD |

---

## 3. Cài đặt nhanh
1. Tải file **`kCADGames <Ver>.VLX`** mới nhất tại trang [**Releases**](https://github.com/kysumeo/Ketxu-CADGames/releases/latest).
2. Kéo thả file `.VLX` trực tiếp vào màn hình AutoCAD (hoặc thêm vào `APPLOAD` -> *Startup Suite* để tự nạp mỗi khi mở CAD).
3. Gõ lệnh **`DINO`** và nhấn `SPACE` để chơi ngay.

---

## 4. Lịch sử phiên bản (Changelog)

| Phiên bản | Ngày phát hành | Nội dung cập nhật |
| :--- | :--- | :--- |
| **v1.3** | 13/12/2026 | Tách kiến trúc Dino, bẫy nước, cát, vực rộng, chuột phải, vị trí Tỉnh Thành |
| **v1.2** | 13/12/2026 | Zoom CAD real-time, giãn nhịp dị biến, BXH Popup |
| **v1.1** | 13/12/2026 | Nâng cấp vật lý, 4 Boost, địa hình & FATAL Rush |
| **v1.0** | 13/12/2026 | Ban dau tien - Dino Run |

---

## 5. Ghi nhận bản quyền & Giấy phép
* Toàn bộ mã nguồn, kiến trúc đa game, đồ họa giao diện, cơ chế nâng cấp và hệ thống Bảng Phong Thần thuộc bản quyền **© 2026 @Kỹ sư Méo (Nguyễn Sơn Tùng / Ketxu)**, phân phối theo giấy phép **Freeware Phi thương mại — Cấm dịch ngược & sửa mã nguồn** (chi tiết xem file [`LICENSE`](./LICENSE)).
* Phần hiệu ứng âm thanh gốc và cảm hứng tạo hình T-Rex Runner được ghi nhận bản quyền thuộc về **The Chromium Authors (2014)** theo giấy phép **BSD 3-Clause**. Trò chơi này là dự án cộng đồng độc lập dành cho người dùng AutoCAD, không liên kết hoặc đại diện cho Google / Chrome.
