# ESP32-C3 四色墨水屏徽章（ESP32-E-ink-screen）

基于 **ESP32-C3** 的四色墨水屏电子徽章，屏幕为 **GDEY042Z98**（4.2 英寸，黑/白/红/黄四色），支持图片轮播、网页文件管理、文字画布、日历和备份恢复。硬件接线与 3D 外壳文件全部开源。

> 介绍视频：B 站搜索 UP 主 **「我の芙宁娜」**。

## 固件版本

| 方式 | 特点 | 获取位置 |
| --- | --- | --- |
| **C / ESP-IDF（推荐）** | 网页加载、上传文件比 Python 版快约 10 倍，稳定性更高；最新为 **v5.4.16** | [Releases](https://github.com/Furina-main/ESP32-E-ink-screen/releases) |
| MicroPython | 基于 MicroPython 1.24.1（LOLIN_C3_MINI 底包）运行本仓库 `ESP32 - c3/` 下的 Python 代码 | 仓库 `ESP32 - c3/` 目录，或 Release 的 `esp32-python.zip` |

**最新发布 v5.4.16**（Flash / NOFlash 两个完整整包，烧录地址均为 `0x0`）：

- **刷图卡顿 / 假死修复**（v5.4.12）：刷屏状态接口返回耗时与失败原因；面板 BUSY 等待与初始化重试收紧，连续失败进入快速探测；网页端真实轮询直到刷新结束，失败时显示设备返回的原因。
- **Wi-Fi 断线重连与连接稳定性**（v5.4.13 → v5.4.15）：手机中途离开热点留下的半开连接会自动回收并重建 AP；v5.4.15 把 TCP 发送/接收缓冲从 23040 降回 5760，并让低堆看门狗只在空闲（3 秒无 HTTP 请求且无上传/刷屏）时计时，电脑浏览器正常浏览不会再被误踢下线。
- **EPD 硬件 SPI 恢复最优速率**（v5.4.16）：去掉 v5.4.14 的 4 MHz 试验钳制，恢复按 `hardware.spi_baud` 运行（默认 10 MHz，硬件 SPI2 + 弱驱动）。
- **接线图修正**（v5.4.16）：墨水屏只写，只有 VCC、GND、SCK、SDI、CS、DC、RST、BUSY 八个引脚，**没有 DO/SDO/MISO 引脚**；GPIO5 (MISO) 只接外挂 Flash 的 DO。仓库 `docs/接线图.png` / `docs/接线图.svg` 已更新。
- 此前 v5.4.2–v5.4.11 的更新（强制门户、WiFi 吞吐、共享 SPI 采样/弱驱动、图库缩略图与 ETag、外挂 Flash 兼容、文件资源管理器精简自动化）继续保留。
- 板上有外挂 SPI NOR 芯片选 **Flash** 版；没焊外挂选 **NOFlash** 版（省约 36 KB Flash、约 66 KB 运行内存）。

历史版本（v2.0.0 – v5.4.16）与 3D 外壳文件见 [Releases](https://github.com/Furina-main/ESP32-E-ink-screen/releases)；仓库根目录的 `esp32c3-badge-merged.bin` 为早期 V2.0.0 合并固件备份。

## 烧录

1. 下载 Release 中的完整整包 `.bin`，**烧录地址填 `0x0`**。
2. 工具任选：
   - 网页版：<https://espressif.github.io/esptool-js/>
   - 官方 Flash Download Tool：<https://www.espressif.com.cn/zh-hans/tools-type/flash-download-tools>
   - 命令行：`python -m esptool --chip esp32c3 -p COM3 -b 460800 write-flash 0x0 esp32c3-idf-v5.4.16-Flash.bin`
3. 端口注意：板子通过 ESP32-C3 自带的 USB-JTAG/串口连接电脑；如果端口列表里有多个串口，选 “USB JTAG/serial debug unit” 这一项，选成 CH340 / WebUSB 可能识别不到设备。
4. MicroPython 版：先刷 [LOLIN_C3_MINI 的 MicroPython 1.24.1 底包](https://www.micropython.org/download/LOLIN_C3_MINI/)（该下载页已停止更新），再 `pip install mpremote`，用 mpremote 把 `ESP32 - c3/` 或 `esp32-python.zip` 里的文件上传到板子。

## 使用说明

- 热点名称：**「芙宁娜的徽章」**，浏览器访问 **`http://192.168.4.1/`**（v5.4.2 起手机连上热点会自动弹出强制门户登录页）。
- 进入 Web 服务器模式：常驻模式下点按 BOOT 键，一次不行再按一次，直到蓝色 LED 亮起；睡眠模式下重启后在 5 秒内点按 BOOT；网页 30 秒无操作会自动关闭服务器以省电。
- 屏幕批次支持 A0 / A1（默认 A0，可在 `www/screen_config.json` 的 `hardware.epd_revision` 中切换）；若屏幕上下错位，换另一个批次即可。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `ESP32 - c3/` | MicroPython 源码：`boot.py`、`main.py`、`server.py`、`hardware.py`、`webedit.py`、`extmem.py`、`microdot.py`、`www/`、`说明文档.txt` |
| `esp32c3-badge-merged.bin` | 早期 V2.0.0 合并固件备份（烧录地址 `0x0`） |
| `docs/接线图.png` / `docs/接线图.svg` | 接线图位图与矢量源文件（v5.4.16 修正：墨水屏无 DO/SDO 引脚） |
| `LICENSE` | 开源协议 |
| `README.md` | 本文件 |

ESP-IDF（C 固件）工程仍在优化中，暂未上传源码；固件以 [Releases](https://github.com/Furina-main/ESP32-E-ink-screen/releases) 附件形式发布。

## 接线图

<img width="3560" height="2940" alt="接线图" src="docs/接线图.png" />

矢量源文件：[docs/接线图.svg](docs/接线图.svg)。墨水瓶为只写接口，没有 DO/SDO/MISO 引脚（GPIO5 仅接外挂 Flash 的 DO）。

## 实物与界面预览

<img width="1920" height="1080" alt="实物" src="https://github.com/user-attachments/assets/f938cabe-5b21-4635-8c15-dc4e11c9668e" />
<img width="2538" height="1263" alt="界面预览" src="https://github.com/user-attachments/assets/84316837-d7ed-48d2-9f54-e7ebc0cae201" />
<img width="2557" height="1276" alt="界面预览" src="https://github.com/user-attachments/assets/7f3c3d3e-1242-4fea-a5f0-92245fa57694" />
<img width="2539" height="1252" alt="界面预览" src="https://github.com/user-attachments/assets/38beb718-7e71-4240-b24e-c84de526d020" />

## 反馈与联系

- 邮箱：**loveFurinaO@outlook.com**
- B 站：UP 主 **「我の芙宁娜」**
- 代码完全开源，欢迎自行修改；有好的建议或需求也欢迎联系。
