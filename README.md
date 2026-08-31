# ESP32-S3 PhotoAlbum

基于 Waveshare ESP32-S3 PhotoPainter 的电子相册项目。

## 硬件（实测，非 wiki 抄录）

Waveshare ESP32-S3 PhotoPainter，详细依据见 [docs/hardware-measured.md](docs/hardware-measured.md)。

- **ESP32-S3** QFN56 rev **v0.2**，WiFi + BLE
- **8MB 嵌入式 PSRAM** + **16MB Flash**（双 4MB OTA 槽 + 8MB `assets`）
- **7.3" E Ink Spectra 6** 800×480 六色（黑/白/绿/蓝/红/黄），**刷新 25s**
- **AXP2101 PMU**（充电 + 电量计 + IRQ on GPIO21）—— wiki 未列
- microSD 走 **SDMMC 4-bit**（非 SPI）
- USB-C，**原生 USB-Serial-JTAG**：烧录/日志一个口搞定，无需 UART 桥
- 其他板载 IC：PCF85063(RTC)、ES8311 + ES7210(音频)、SHTC3(温湿度)
- 三键 `KEY` / `BOOT` / `PWR`，**无 RST**

## 现状

出厂固件是 **xiaozhi-esp32** fork（读到的 app version `2.0.1`），已自带设备端 JPEG/PNG 解码 +
Floyd–Steinberg 抖动 + Mode 2 内置 web server。所以**不需要自建 Python 出图服务**，
项目性质更接近"投图 + 排期"而非"写驱动"。是否要刷掉出厂固件，待功能规划时定。

## 技术参考

- [docs/hardware-measured.md](docs/hardware-measured.md) — 实物实测：芯片/分区/引脚/控制器/按键
- [docs/tech-background.md](docs/tech-background.md) — 两个参考仓库的技术方案 + 可复用结论 + 已知坑

- [waveshareteam/ESP32-S3-PhotoPainter](https://github.com/waveshareteam/ESP32-S3-PhotoPainter) — 官方（**无 LICENSE**，代码不可复制）
- [eInkPhotoAlbum](https://github.com/Debatrix/eInkPhotoAlbum) — ESP32 + 7色屏，服务端出图；驱动与本品同控制器家族
- [TodooCard_Skills_Minis](https://github.com/jiqimaooo/TodooCard_Skills_Minis) — BLE 六色卡片，抖动与全帧传输策略

功能方案待规划。

## 开发环境

- 已装：`esptool.py` v4.7.0 + pyserial（`pip install --user`，在 `~/Library/Python/3.9/bin`）
- 未装：ESP-IDF
- 官方给了两条路线：ESP-IDF (CMake) 与 `05_ArduinoExample`

## License

MIT
