# ESP32-S3 PhotoAlbum

基于 Waveshare ESP32-S3 PhotoPainter 的电子相册项目。

## 硬件

- Waveshare ESP32-S3 PhotoPainter
- 6色墨水屏 800x480 (黑/白/绿/蓝/红/黄)
- ESP32-S3 主控，WiFi，USB-C，microSD

## 技术参考

规划前的调研（两个参考仓库的技术方案 + 目标硬件规格 + 可复用结论 + 已知坑）见
[docs/tech-background.md](docs/tech-background.md)。

- [eInkPhotoAlbum](https://github.com/Debatrix/eInkPhotoAlbum) - ESP32 + 7色墨水屏相册，Python 服务器合成图片
- [TodooCard_Skills_Minis](https://github.com/jiqimaooo/TodooCard_Skills_Minis) - BLE 六色电子卡片，图片抖动与传输方案

功能方案待规划。

## 开发环境

- ESP-IDF (CMake)
- VSCode

## License

MIT
