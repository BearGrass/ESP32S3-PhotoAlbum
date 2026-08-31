# PhotoPainter 硬件实测记录

对**手上这块实物**（不是 wiki 抄录）测出来的结论。所有条目都有获取方式，可复现。
本文件**取代** [tech-background.md](tech-background.md) 里第三节那份基于 wiki 的推测性规格。

测试时间：2026-08-31　连接方式：USB-C 直插 Mac，走 ESP32-S3 原生 USB

---

## 一、芯片与存储（esptool 读 eFuse / Flash ID）

| 项 | 实测值 |
|---|---|
| 芯片 | ESP32-S3 **(QFN56)**，revision **v0.2** |
| Features | WiFi, BLE, **Embedded PSRAM 8MB (AP_3v3)** |
| Flash | **16MB**（Manufacturer `0x46`，Device `0x4018`） |
| 晶振 | 40MHz |
| MAC | `A4:CB:8F:DF:89:38`（OUI 属 Espressif） |
| 出厂固件 | **`App version: 2.0.1`** |

**PSRAM 8MB 是本文件最重要的结论。** 帧缓冲 800×480 @4bpp = 192000 B，加上 JPEG 解码工作区和
双 OTA 槽，8MB PSRAM 意味着**设备端自己做解码+抖动完全宽松**，不需要为省 RAM 把出图推到服务端。

### USB 枚举形态

```
Espressif 0x303A:0x1001  "USB JTAG/serial debug unit"   serial = MAC
→ /dev/cu.usbmodem14301
```

没有 CH34x/CP210x UART 桥。**烧录和监控都用这一个口，不需要额外 USB-UART 线，也不需要按 BOOT 进下载模式**
—— esptool v4.7 通过 USB-Serial-JTAG 协议直接连上并读写（本次全程未碰按键，`chip_id`/`flash_id`/`read_flash` 均成功）。

### ⚠️ 一个抓日志时会踩的坑

**ROM / 二级 bootloader 的日志走 UART0，不走 USB-Serial-JTAG。** 只有 app 阶段（`esp_log`）才出现在 USB 上。
所以通过 USB 抓不到完整启动日志，最多抓到一行 `ESP-ROM:esp32s3-20210327`。要看完整 boot 日志必须接 UART0。

另外复位瞬间 USB-JTAG 会断开重新枚举，`cat` 的文件句柄会失效 —— 抓重启日志必须用"端口消失后自动重开"的循环。

---

## 二、分区表（读 0x8000 处原始表并解码）

| type | subtype | offset | size | label |
|---|---|---|---|---|
| data | nvs | `0x9000` | 16 KiB | `nvs` |
| data | otadata | `0xd000` | 8 KiB | `otadata` |
| data | phy | `0xf000` | 4 KiB | `phy_init` |
| app | ota_0 | `0x20000` | 4032 KiB | `ota_0` |
| app | ota_1 | `0x410000` | 4032 KiB | `ota_1` |
| data | spiffs | `0x800000` | **8192 KiB** | `assets` |

- 已用 15.90 / 16 MiB，**几乎没有空闲余量**，自己改分区布局前要先想清楚动哪个
- 双 OTA 槽各 4MB → 支持 A/B 回滚，自定义固件建议保留这个特性（刷坏了能自动回退）
- `assets` 是 8MB SPIFFS，xiaozhi 系固件用它放模型/表情/拼音资源
- **没有 coredump 分区** —— 自己开发时如果想看崩溃现场，需要重排分区表

---

## 三、引脚表（取自官方 Arduino BSP `bsp_config.h`）

### 墨水屏（硬件 SPI，`spi_device_handle_t` / `SPI3_HOST`）

```
EPD_DC   GPIO8
EPD_CS   GPIO9
EPD_SCK  GPIO10
EPD_MOSI GPIO11
EPD_RST  GPIO12
EPD_BUSY GPIO13
```

对比 `eInkPhotoAlbum`：那边是 **13/14/15/26/27/25 的软件模拟 SPI**，这里是硬件 SPI。
移植时驱动骨架能用，SPI 收发层要重写成 `spi_master` 事务。

### TF 卡 —— **SDMMC 4-bit，不是 SPI**

```
SDMMC_D0  GPIO40
SDMMC_D1  GPIO1
SDMMC_D2  GPIO2
SDMMC_D3  GPIO38
SDMMC_CLK GPIO39
SDMMC_CMD GPIO41
```

这条值得单列：SD 走 4-bit SDMMC，读取带宽远高于 SPI 模式，**大图解码时不需要为省引脚降级成 1-bit**。

### 电源与指示

```
AXP2101_IRQ  GPIO21      ← PMU 中断线，证实 AXP2101 真实存在
LED_PIN_Red   GPIO45     （ACT 指示灯）
LED_PIN_Green GPIO42     （PWR 指示灯）
```

注意只有红/绿两颗 LED，**没有参考项目里那种背光 LED 灯带**。想做背光得另接，`eInkPhotoAlbum` 的
LED 方案不能照搬。AXP2101 挂在 I2C 上（SDA/SCL 未在这份 `bsp_config.h` 里，需从 `display_bsp` 或原理图取）。

---

## 四、墨水屏控制器

### 判据：初始化命令集与 `eInkPhotoAlbum` 的 `EPD_5IN65F` 属**同一控制器家族**

两边共有的命令：

```
0xAA 0x00 0x01 0x02 0x03 0x06 0x08 0x22 0x30 0x50 0x60 0x61 0xE3
```

其中 `0xAA` + 数据 `49 55 20 08 09 18` 是这类 E Ink 彩色面板特有的解锁/面板设定序列，
`0x61` 设分辨率、`0xE3` 省电、`0x50` OD、`0x22`+`0x20` 更新序列 —— 属 UC8xxx/SSD16xx 一代的命令风格。

PhotoPainter 的 `EPD_Init()` 里 `0x61` 写入 `0x03 0x20 | 0x01 0xE0` = **800 × 480**，与规格一致。

**但具体 data 字节两边不同**（5IN65F 还用了 `0x1d 0x23 0x37 0x3c 0x41 0x58 0xc0 0xc7 0xef`，
PhotoPainter 用了 `0x04 0x05 0x10 0x84`）。所以：**参考结构和时序，不要抄初始化参数表**。

### 帧缓冲格式（从 `display_bsp.cpp` 直接读到）

```cpp
void ePaperPort::EPD_DispClear(uint8_t color) {
    for (int j = 0; j < DisplayLen; j++) buffer[j] = (color << 4) | color;
}
void ePaperPort::EPD_Display() {
    EPD_PixelRotate();
    EPD_SendCommand(0x10);
    EPD_Sendbuffera(RotationBuffer, DisplayLen);
    EPD_TurnOnDisplay();
}
```

三个结论：

1. **4bpp 打包，一字节两像素**，`DisplayLen = 800*480/2 = 192000` —— 和 `eInkPhotoAlbum` 的
   `buffImg()` 及 TodooCard 的 nibble 打包完全同构，这套打包代码三家通用
2. **单平面写入**（只发 `0x10`，不是 SSD16xx 黑白双平面 `0x10`+`0x13`），与色索引面板一致
3. **发送前必须 `EPD_PixelRotate()`** —— 这块屏同样需要像素重映射，跟 TodooCard 的
   `se0368_transform()` 是同一类问题。自己写驱动时漏掉这步会表现为图像旋转/镜像错误
4. 附带一条：官方 `EPD_Init()` 末尾**确实做了 `EPD_DispClear(ColorWhite)` 白屏清洗** —— 
   即 `eInkPhotoAlbum` README 里标 TODO 没实现的那步，这里是有现成做法的

---

## 五、设备端解码管线（证实了架构选型）

`display_bsp.cpp` 里的实际调用链：

```
ImgDecode_TFOneJPGPicture(path, ...)      → 解码 JPEG 到 RGB888
ImgDecode_DitherRgb888(buf, floyd_buffer) → Floyd–Steinberg 抖动
ImgDecode_EncodingBmpToSdcard(...)        → 把结果缓存成 BMP 写回 SD 卡
```

PNG 走 `ImgDecode_TFOnePNGPicture` 同样的链路。

结合官方仓库 README 的 v1.2.0 记录（原生支持 JPG/PNG/BMP，Mode1/3 上限 1350×1350，
JPG 仅 Baseline DCT），可以确定：

> **不需要自建 Python 出图服务。** `eInkPhotoAlbum` 那套"服务端 PIL 抖动 → 推裸字节"
> 的架构对这块板子是多余的一层。设备能吃普通 JPEG，还会把解码结果缓存在 SD 卡上避免重复解码。

要做的是**把图送进去 + 排期**，而不是做像素级预处理。

---

## 六、按键（实测三键：`KEY` / `BOOT` / `PWR`，无 RST）

| 键 | 出厂固件 v1.4.0+ 语义 |
|---|---|
| `BOOT` 单击 | Mode 3 下任何时候进入配网；Mode 2 下 STA 配置失败时（等 PWR 灯亮后）单击切回 AP |
| `BOOT` 双击 | **显示电池信息** |
| `BOOT` 长按 | 进入睡眠，三个模式都生效 |
| `PWR` | v1.4.0 起**只管开机/关机，不再触发低功耗** |
| `KEY` | 睡眠唤醒 + 模式切换 |

进下载模式的姿势（没有 RST 键）：按住 `BOOT` → 拔插 USB → 松开。
但如上所述走 USB-Serial-JTAG 时**通常并不需要这一步**，esptool 能直接连。

---

## 七、当前电源状态（⚠️ 需要处理）

出厂固件每 20 秒打印一次 `axp2101`，实测稳定输出：

```
I (40320) axp2101: isCharging: NO
I (40320) axp2101: Charger Status: not charge
I (40320) axp2101: getBattVoltage: 0mV
I (40320) axp2101: getBatteryPercent: -1%
```

`0mV` + `-1%` 是**电池引脚开路**的典型读数，不是"电池放光了"。当前是纯 USB 供电、**没接锂电池
（或电池排线没插到位）**。

影响：所有续航相关的判断现在都无法验证；AXP2101 的充电/电量计逻辑也没法测。
可以**双击 BOOT** 在屏幕上复核这个读数。

---

## 八、官方仓库结构（`waveshareteam/ESP32-S3-PhotoPainter`，52★，2026-05-19 更新）

```
01_Example/            → 就是一个 xiaozhi-esp32 工程（出厂固件基座）
02_SDCARD/             → 纯 SD 卡看图模式
03_Firmware/           → 预编译固件（所以出厂固件丢了能下回来）
04_PowerConsumptionTest/ → Arduino 源码 + 一张实测功耗图（PowerConsumptionTest.png）
05_ArduinoExample/     → Arduino 示例（含音频播放/录音，v1.3.1+）
```

两点要注意：

- **wiki 说的"ESP-IDF + CMake"不是唯一路线**，官方明确给了 `05_ArduinoExample`。选型时可以把 Arduino
  作为一个真实选项（虽然 xiaozhi 基座本身是 IDF）
- **仓库没有 LICENSE 文件**。法律上它的例程代码不允许复制进你自己的仓库，只能照语义自己实现。
  上面引用的片段仅作技术调研记录，不要直接粘贴进 `src/`
- 变体有 **三个**：`PhotoPainter`、`PhotoPainter_B`、`ESP32-S3-PhotoPainter`。确认板子丝印，别配错驱动

### 现成的第三方生态（比参考那两个外部仓库更贴这块板子）

| 仓库 | 说明 |
|---|---|
| `ibisette/Ibis_Dash_Esp32s3_PhotoPainter` | 102★，Strava 仪表盘，最活跃的自制固件 |
| `t3ste/esp32-photoframe-tlg` | 带 RESTful API + webapp 的相册固件（上游为 aitjcize） |
| `FloThinksPi/PhotoPainter-ESP32` | 脑洞向：**从 SD 卡槽取 2 根线走 I2C** 外挂一颗 ESP32 联网，靠 RTC 唤醒 |
| `nomak1980-alt/esp32-photopainter-weather` | 纯离线气象站，Open-Meteo + SwitchBot 传感器 + deep sleep |
| `cnrowley/ha-photopainter-ui` | Home Assistant 插件 |
| `edwardtoday/photoframe` | 个人相册 app，2026-07 仍在更新 |

---

## 九、本次装上的工具

```
python3 -m pip install --user esptool pyserial
→ esptool.py v4.7.0，装在 ~/Library/Python/3.9/bin（不在默认 PATH，需 export）
```

系统 Python 是 `/usr/bin/python3` 3.9.6。ESP-IDF **仍未安装**。
