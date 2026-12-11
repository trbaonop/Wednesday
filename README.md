# Wednesday — Bo mạch phần cứng ESP32-S3 chạy Local AI hoàn toàn Offline

**Wednesday** là dự án thiết kế phần cứng mở (Open-Source Hardware) xây dựng trên **KiCad 10** (PCB **4 lớp**, kích thước nhỏ gọn **86 × 50 mm**), phát triển tương thích với firmware trợ lý giọng nói offline **[iamankushpandit/esp_ai](https://github.com/iamankushpandit/esp_ai)** (*Ivy AI*).

Thiết bị có khả năng **nghe – suy nghĩ – trả lời hoàn toàn cục bộ trên vi điều khiển ESP32-S3** mà không cần kết nối Cloud hay máy chủ ngoài:
- **Wake Word:** Espressif WakeNet9 (*"Hey Ivy"*)
- **Speech-to-Text (STT):** Conformer CTC stream trực tiếp từ thẻ nhớ MicroSD
- **Tiny LLM:** Mô hình ngôn ngữ lượng tử 4-bit (~20M tham số / GGUF)
- **Text-to-Speech (TTS):** SVOX Pico

---

## Hình ảnh phần cứng

### Mô hình 3D PCB (`86 × 50 mm`)

| Mặt trên (Top 3D) | Mặt dưới (Bottom 3D) |
| :---: | :---: |
| ![3D Top View](docs/images/frond-3d-pcb.png) | ![3D Bottom View](docs/images/back-3d-pcb.png) |

### Sơ đồ nguyên lý (Schematic)

![Schematic](docs/images/schematic.png)

### Layout 4 lớp đồng (`Signal – GND/GNDA – Power – Signal`)

| Lớp 1 — `F.Cu` (Tín hiệu mặt trên) | Lớp 2 — `In1.Cu` (`GND` & đảo `GNDA`) |
| :---: | :---: |
| ![F.Cu](docs/images/F.Cu.png) | ![In1.Cu](docs/images/In1.Cu.png) |
| **Lớp 3 — `In2.Cu` (Mặt phẳng nguồn `+3.3V / +5V`)** | **Lớp 4 — `B.Cu` (Tín hiệu phụ & `GND`)** |
| ![In2.Cu](docs/images/In2.Cu.png) | ![B.Cu](docs/images/B.Cu.png) |

---

## Thông số phần cứng nổi bật

| Khối chức năng | Linh kiện chính | Đặc điểm kỹ thuật |
| :--- | :--- | :--- |
| **Vi điều khiển (MCU)** | `ESP32-S3-WROOM-1-N16R8` | Dual-core Xtensa LX7 240 MHz + tập lệnh Vector PIE, **16 MB Flash**, **8 MB Octal PSRAM** |
| **Audio Codec** | `ES8311` (QFN-20) | Full-Duplex I2S + I2C (`0x18`), tách vùng mass analog `GNDA` nối 1 điểm qua trở `0Ω` |
| **Khuếch đại loa & Mic** | `PAM8403D` + Mic Electret 2 chân | Ampli Class-D 3W, điều khiển bật/tắt chống bụp loa qua `PA_EN` (`IO3`), nguồn riêng `+5V` |
| **Lưu trữ Model AI** | Khe `MicroSD` (SDMMC 1-bit) | Đọc tốc độ cao (`CLK=IO9, DAT0=IO39, CMD=IO40`), stream trực tiếp trọng số STT & LLM |
| **Màn hình & Cảm ứng** | Header 14 chân (`2.54 mm`) | Khớp vừa khít module **2.8" TFT SPI `ILI9341` (240×320)** + cảm ứng `XPT2046` dùng chung bus SPI |
| **Nguồn & Sạc Pin LiPo** | `BQ24090DGQ` + Power-Path (`AO3401A`, `SS34`) | Sạc LiPo 1S (~540 mA), **chạy ổn định cả khi có pin lẫn không cắm pin** |
| **Chuyển đổi điện áp** | Boost `TPS61022` (→ `5V`) + Buck `TLV62569DBV` (→ `3.3V`, `2A`) | Cấp nguồn 5V khỏe cho loa `PAM8403D` và 3.3V dòng cao không sụt áp khi chạy AI |
| **Giao tiếp & Nạp code** | `USB-C` (USB Native `IO19/20`) + `USBLC6-2SC6` | Nạp code & debug trực tiếp qua USB Serial/JTAG tích hợp, có bảo vệ ESD |

---

## Cấu trúc PCB 4 lớp (`86 × 50 mm`)

Thiết kế theo stackup tiêu chuẩn **`Signal – GND – Power – Signal`** (độ dày `1.6 mm`, lỗ Via `0.5 / 0.3 mm`, tương thích chuẩn gia công JLCPCB):

- **Lớp 1 (`F.Cu`):** Linh kiện chính + tín hiệu tốc độ cao (`USB, SDMMC, SPI, I2S, I2C`).
- **Lớp 2 (`In1.Cu`):** Mặt phẳng `GND` nguyên khối + tách vùng `GNDA` riêng cho khối Audio `ES8311` & Mic.
- **Lớp 3 (`In2.Cu`):** Mặt phẳng nguồn chia vùng (`+3.3V`, `+5V`, `V_SYS / +5V USB`).
- **Lớp 4 (`B.Cu`):** Tín hiệu phụ + phủ đồng `GND`.
- **Anten Wi-Fi:** Chừa vùng Keep-out trên cả 4 lớp dưới anten `ESP32-S3`.

---

## Sơ đồ phân chân (Pinout)

| Chức năng | Tín hiệu | ESP32-S3 GPIO | Ghi chú |
| :--- | :--- | :---: | :--- |
| **Audio I2S (`ES8311`)** | `MCLK / SCLK / ASDOUT / LRCK / DSDIN` | `IO4 / IO5 / IO6 / IO7 / IO8` | Full-duplex I2S |
| **Audio Control (`I2C`)** | `CCLK (SCL) / CDATA (SDA)` | `IO15 / IO16` | Pull-up `4.7kΩ`, địa chỉ `0x18` (`CE = GNDA`) |
| **Ampli Loa (`PAM8403`)** | `PA_EN (~SHDN)` | `IO3` | Pull-down `10kΩ` *(đổi từ `IO1` để tối ưu layout)* |
| **MicroSD (`SDMMC 1-bit`)** | `CLK / DAT0 / CMD` | `IO9 / IO39 / IO40` | Pull-up `10kΩ` trên `DAT0, CMD, DAT3` *(đổi `CLK` từ `IO38` sang `IO9`)* |
| **Màn hình `ILI9341` (SPI)** | `CS / MOSI / SCK / MISO / DC / LED` | `IO10 / IO11 / IO12 / IO13 / IO46 / IO45` | `IO45` có pull-down `10kΩ` |
| **Cảm ứng `XPT2046` (SPI)** | `T_CS / T_IRQ` | `IO21 / IO17` | Dùng chung `SCK/MOSI/MISO`, `T_CS` có pull-up `10kΩ` |
| **USB Native** | `USB_D- / USB_D+` | `IO19 / IO20` | Qua IC bảo vệ ESD `USBLC6-2SC6` |
| **Nút bấm** | `BOOT / RESET` | `IO0 / EN` | — |

> **Lưu ý:** Các chân `IO35, IO36, IO37` được dành riêng nội bộ cho **8 MB Octal PSRAM** và không được sử dụng.

---

## Cấu trúc thư mục

```text
Wednesday/
├── javit.kicad_pro     # File dự án KiCad 10
├── javit.kicad_sch     # Sơ đồ nguyên lý (Schematic)
├── javit.kicad_pcb     # Thiết kế PCB 4 lớp (86 × 50 mm)
├── production/         # File xuất sản xuất (Gerber.zip, BOM.csv, CPL.csv)
├── docs/
│   └── images/         # Ảnh 3D PCB, Schematic và 4 lớp đồng (F.Cu, In1.Cu, In2.Cu, B.Cu)
├── .gitignore
└── README.md
```

---

## Nạp Firmware (`esp_ai`)

1. Tải mã nguồn firmware từ **[iamankushpandit/esp_ai](https://github.com/iamankushpandit/esp_ai)**.
2. Cài đặt **ESP-IDF** (phiên bản theo yêu cầu của repo gốc).
3. Cập nhật **2 chân GPIO đã tối ưu cho layout PCB** trong phần cấu hình chân của `esp_ai` trước khi build:
   - `SD_CLK`: **`GPIO 9`** *(thay cho `GPIO 38`)*
   - `PA_EN` (Audio Amp Enable): **`GPIO 3`** *(thay cho `GPIO 1`)*
4. Chép các file model AI (STT Conformer, Tiny LLM GGUF/CRDP, TTS) vào thẻ nhớ **MicroSD** (định dạng FAT32) và cắm vào khe `J1`.
5. Cắm cáp **USB-C** vào bo **Wednesday** (nhấn giữ `BOOT` + bấm `RESET` nếu cần vào chế độ nạp), sau đó chạy:
   ```bash
   idf.py set-target esp32s3
   idf.py build flash monitor
   ```

---

## Tham khảo & Bản quyền

- Firmware & kiến trúc Local AI tham khảo từ **[iamankushpandit/esp_ai](https://github.com/iamankushpandit/esp_ai)** và sơ đồ chân chuẩn **Freenove FNK0104B**.
- Dự án phần cứng **Wednesday** được chia sẻ theo giấy phép **MIT License**.
