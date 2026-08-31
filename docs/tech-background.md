# 技术背景调研

本项目规划前的参考资料：两个已有仓库的技术方案 + 目标硬件规格。

> 参考仓库位于本机 `~/code/eInkPhotoAlbum`、`~/code/TodooCard_Skills_Minis`。

---

## 一、eInkPhotoAlbum —— WiFi 拉取式 7 色墨水屏相册

- 原始仓库：<https://github.com/Debatrix/eInkPhotoAlbum>（派生自 westqzy 的 eInk-calendar）
- 定位：ESP32 + 7 色墨水屏电子相册/日历，NAS 供图，Python 服务器负责出图

### 硬件

| 项目 | 规格 |
|------|------|
| 屏幕 | Waveshare 5.65inch e-Paper Module (F)，600×448，7 色（黑/白/绿/蓝/红/黄/橙） |
| 主控 | Waveshare E-Paper ESP32 Driver Board |
| 接口 | 软件模拟 SPI：SCK 13 / MOSI 14 / CS 15 / RST 26 / DC 27 / BUSY 25 |
| 交互 | 按钮 GPIO33（ext0 唤醒）、LED 灯带 GPIO23（背光） |
| 供电 | 5600mAh 锂电池 + 充电模块，实测续航 1 个月以上（加背光前） |

### 软件栈

- **固件**：C++ Arduino sketch（`ESP32/`），仅用 `WiFi.h`、`HTTPClient.h`、`esp_sleep.h`；墨水屏驱动自研于 `EInk.h/.cpp`，无 PlatformIO/CMake
- **服务端**：Python 3.8 标准库 `ThreadingHTTPServer` + `BaseHTTPRequestHandler`，无 web 框架
- **依赖**：`Pillow==10.0.1`（出图核心）、`Requests`、`schedule`、`beautifulsoup4`

### 图片管线（服务端，`server/image_processing.py`）

1. 主图 resize 至 448px，贴三块 150×150 信息砖（日期/节假日倒计时 + 今日天气 + 后天预报）
2. 信息砖配色取自主图**主色调** `get_dominant_color()`
3. `dithering()`：PIL `quantize` 做 Floyd–Steinberg 抖动量化到 7 色
4. `buffImg()`：竖图旋转 → **4bpp 打包**（3bit 色号 + 1bit 补 0，一字节两像素）→ 固定 134400 字节
5. 落盘 `vars/next.png`，MD5 作为 `/hash` 返回值

### 固件显示流程（`ESP32.ino` → `updateEInk()`）

1. `GET /hash` 与 `RTC_DATA_ATTR lastHash` 比对，未变则跳过（省一次刷屏）
2. `GET /bytes` 拉原始字节流，校验长度 == 134400
3. **流式刷屏**（关键）：一次性发送整帧会打崩 ESP32，因此走
   `Display_begin()` → 从 `WiFiClient* stream` 按 `TEMP_BUFF_SIZE=2048` 分块读 → 逐字节 `SendData()` → `Display_end()` → `Sleep()`
4. `GET /info?info=EinkUpdated` 回报服务端

### 通信协议

设备用：`/hash`、`/bytes`、`/next`（按钮强制换图）、`/wakeup`、`/info`
服务端另有：`/`（HTML 上传表单，上传图入队首）、`/show`（预览不推进）、`/[name].png`（历史图）
外部：QWeather `devapi.qweather.com/v7/weather/3d` + `/v7/air/5d`

### 照片队列

`vault.json`（全量，按横竖分类）→ 每周日 00:00 `reset_queue()` 采样 14 张未看图进 `cabin.json` → `img_dequeue()` 弹出并出图 → 归档。按 `config.schedules` 定时生成（默认 03:45 / 14:45）。

### 功耗策略

- 全部逻辑在 `setup()`，`loop()` 空；结束后 `WiFi.disconnect()` → `esp_sleep_enable_timer_wakeup()` → `esp_deep_sleep_start()`
- **唤醒源**：定时器 + `esp_sleep_enable_ext0_wakeup(ButtonPin, 1)` 按钮
- **唤醒时长由服务端决定**：`/wakeup` 返回"距下次排图秒数 + 15min"，任何环节失败 fallback `DEFAULT_TIME_TO_SLEEP=3600`
- 每次刷完 `EPD_5IN65F_Sleep()`（0x07 0xA5 + RST 拉低），刷屏期间才供电
- 状态用 `RTC_DATA_ATTR` 跨深睡保留

### 墨水屏硬性约束（README 记录）

- 两次刷新间隔最少 **180 秒**
- 至少每 **24 小时**做一次全刷（残影）
- 长期静置前需白屏清洗（原仓库标记为 TODO，未实现）
- ext0 唤醒只能使用有 RTC 功能的 GPIO

---

## 二、TodooCard_Skills_Minis —— BLE 推送式六色卡片

- 原始仓库：<https://github.com/jiqimaooo/TodooCard_Skills_Minis>
- 定位：**非设备固件**。Minis（iOS 端 agent runtime）的 Skill 包，通过 BLE 把图片推给"土豆卡"墨水屏，只含发送端

### 硬件

| 项目 | 规格 |
|------|------|
| 屏幕 | TodooCard / 土豆片（NEWSTONE），6 色墨水屏 528×792，target id `t3` |
| 色板 | 黑/白/黄/红/蓝/绿，palette code `0,1,2,3,5,6` |
| 控制器 | **SE0368** |
| BLE SoC | 未明说，protocol 判定为 Telink 系 OTA 指纹 |

### 软件栈

- Python 3（Pillow 出图 + `apple-bluetooth` CLI 子进程）
- 可选 Swift 原生发送端（CoreBluetooth，macOS）
- 构建：`swiftc -O -framework CoreBluetooth -framework Foundation native_sender.swift -o native_sender`
- 依赖靠 `apk add py3-pillow font-noto-cjk`，无 requirements.txt
- **Skill 格式**：目录 + `SKILL.md`（YAML frontmatter：name/version/description/compatibility）+ `scripts/` + `references/`。父 skill 持有 config 与传输层，子 skill 用 `sys.path.insert(0, PARENT_SCRIPTS)` 复用，禁止复制传输代码

### BLE GATT

| UUID | 用途 |
|------|------|
| `FEF0` | service（图片），扫描时以此过滤 |
| `FEF1` | control：`01` 请求块大小 → notify `01 F4 00`；`02` 声明长度 u32le + flags；`03` start；`05` ACK/end |
| `FEF2` | data：`[index u32le][≤240B]`，ATT 总长 ≤244B |
| `FEF3` | 固件 build timestamp |
| flags | `0x01` = QuickLZ 压缩帧；`0x03` = 标准 raw |

### 图片管线（`image_to_payload.py`）

cover-resize 到 528×792 → 6 色 Floyd–Steinberg 抖动 → 方向变换（rotate-180 + horizontal flip）→ nibble 打包（209088 字节 `.bin`）→ **`se0368_transform()`**（官方 Swift `rotatedClockwiseMirroredForSE0368` 的等价移植：顺时针旋转 + 镜像像素重映射）→ QuickLZ "stored" framing（header `00000000`，重复 `74 43 40` + 64 raw 字节 → `.protocol.qlz`）→ 输出预览 PNG + `validate_qlz()` 完整性校验

### 传输策略（最有价值的工程教训）

- **full-frame-only, no-resume**（`config.send_policy`）：任何 write 失败立即 `SystemExit(2)` 中止，**绝不从中途续传**——续传会产生横纹/花屏
- `safe_send.py`：connect →（可选）并发 notify/write 线程探测块大小 → HS01/HS02/HS03 握手 → 分块 stream
- `fast_send.py`：`ThreadPoolExecutor` 让图片转换与 BLE connect 重叠，压缩握手 sleep，输出每块耗时 JSON（ms、KiB/s）
- `native_sender.swift`：`writeWithoutResponse` + `canSendWriteWithoutResponse` / `peripheralIsReadyToSendWriteWithoutResponse` 回压泵；控制响应超时重试；等最终 refresh ACK（status `08` transfer end，最长 90s）
- 性能：原生 ~20s/帧 vs CLI 子进程逐块 ~60–90s/帧
- 连接优化：直连失败后才按 `FEF0` 扫描（每次扫描都加延迟）

### 低功耗交互模型

设备侧无代码，但协议体现：卡片空闲睡眠、scan 唤醒；单次会话短暂突发（connect → 整帧 → `wait_refresh` → 显式 disconnect），不保持长连接以便回睡。`wait_refresh` 默认 8s（面板刷新），`safe_send.py` 里 40s 也是等刷新而非 BLE 速率。

---

## 三、Waveshare ESP32-S3-PhotoPainter（目标硬件）

> **⚠️ 本节仅为 wiki 抄录，已作废。** 手上实物的实测规格（芯片 revision / PSRAM / Flash /
> 分区表 / 完整引脚表 / 控制器判据 / 按键语义）见 **[hardware-measured.md](hardware-measured.md)**。
> 实测纠正了本节两处：开发方式**不止** ESP-IDF（官方提供 `05_ArduinoExample`），且板上还有
> wiki 完全未列的 **AXP2101 PMU + 8MB 嵌入式 PSRAM + 16MB Flash**。

- Wiki：<https://www.waveshare.com/wiki/ESP32-S3-PhotoPainter>

| 项目 | 规格 |
|------|------|
| 屏幕 | 800×480，**6 色**墨水屏（黑/白/绿/蓝/红/黄），160.0×96.0mm 显示区域 |
| 整机尺寸 | 154 × 214 × 32 mm |
| 主控 | Espressif **ESP32-S3**，WiFi |
| 存储 | microSD 卡槽 |
| 供电 | USB-C 5V，带锂电池充电电路；睡眠电流 ≤ 1mA |
| 音频 | 板载麦克风 + 扬声器 |

### 三种工作模式

1. 基础看图（本地 SD 卡相册）
2. 本地 Web Server（局域网访问上传/配置）
3. AI 语音助手："你好，小智"唤醒，接云端文生图 + 4 日天气预报

### 开发方式

- **C/C++ SDK，基于 ESP-IDF，CMake 构建，VSCode 开发**
- 官方在线例程；第三方参考仓库 **Tintenklecks**

### 与参考项目的关键差异

| 维度 | eInkPhotoAlbum | TodooCard | PhotoPainter |
|------|---------------|-----------|--------------|
| 通信 | WiFi HTTP 拉取 | BLE 推送 | WiFi（本地 Web Server / 云端） |
| 分辨率 | 600×448 | 528×792 | **800×480** |
| 色数 | 7 | 6 | 6 |
| 构建 | Arduino IDE | Python/Swift 脚本 | **ESP-IDF + CMake** |
| 出图位置 | 服务端 Python | 发送端 Python | 待定（服务端 or 设备端） |
| 存储 | 无 | 无 | **microSD** |

---

## 四、可直接复用的技术结论

1. **7/6 色抖动方案通用**：PIL `quantize` + Floyd–Steinberg 两个项目都验证过；换分辨率只需替换目标尺寸和打包函数，色板 code 需按实际屏重新标定（eInkPhotoAlbum 里保留了一份标定过的美化 palette 被注释掉，可复用）
2. **nibble 打包省一半带宽**：两个项目都用 4bpp（一字节两像素）。800×480 @ 4bpp = **192000 字节**
3. **流式/分块传输是必须的**：整帧一次性给 ESP32 会崩；eInkPhotoAlbum 的"HTTP stream → 2048 分块 → 逐字节送屏"模式在 PhotoPainter 上同样需要
4. **hash 比对去重**：`RTC_DATA_ATTR` 存上一帧 MD5，未变则不刷，既省电又减少残影次数
5. **墨水屏约束会决定产品形态**：180s 刷新间隔、24h 全刷、白屏清洗——意味着电子相册天然是"低频刷新"设备，深睡 + 定时唤醒才是正确架构，不适合做连续动画
6. **失败不续传**：TodooCard 用血泪换来的原则，适用于一切墨水屏传输（半帧续传 = 花屏），重试应从整帧重新开始
7. **服务端决定刷新节奏**：把排图逻辑和唤醒时间下发放到服务端，设备端只拉取+显示，固件保持极薄（eInkPhotoAlbum 固件只有一个 `.ino` + 驱动）
8. **microSD 是新变量**：两个参考项目都没有本地存储。PhotoPainter 有 SD 卡，可以选择把图片预处理结果落在 SD 上，从而放宽 WiFi 依赖
9. **待确认项**：PhotoPainter 的墨水屏具体型号与驱动 IC（决定刷新命令序列和是否需要类似 SE0368 的像素重映射）；ESP-IDF 与 Arduino 生态的差异会让 eInkPhotoAlbum 的 `EInk.cpp` 无法直接搬过来

---

## 五、已知坑与风险备忘

- eInkPhotoAlbum 的 `server.py` 中 `log_message`/`log_error` 覆盖被误缩进到 `do_POST` 内部，是死代码（其日志其实没生效）
- eInkPhotoAlbum `config_demo.h` 模板有 typo：`"[YPOUR_WIFI_PASSWORD]"`
- eInkPhotoAlbum `save_img()` 先算好索引路径又被时间戳名覆盖，循环结果实际未使用
- eInkPhotoAlbum 服务端**无任何鉴权**，README 明确要求不要暴露公网
- TodooCard 的仓库无设备 UUID/token；`.gitignore` 屏蔽 `config.json`、`*.bin`、`*.qlz`、`native_sender` 编译产物
