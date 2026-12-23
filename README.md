# ESP32-C3 四色墨水屏徽章（ESP32-E-ink-screen）

基于 **ESP32-C3** 的四色墨水屏电子徽章，屏幕为 **GDEY042Z98**（4.2 英寸，黑/白/红/黄四色），支持图片轮播、网页文件管理、文字画布、日历和备份恢复。硬件接线与 3D 外壳文件全部开源。

> 介绍视频：B 站搜索 UP 主 **「我の芙宁娜」**。

## 固件版本

| 方式 | 特点 | 获取位置 |
| --- | --- | --- |
| **C / ESP-IDF（推荐）** | 网页加载、上传文件比 Python 版快约 10 倍，稳定性更高；最新为 **v5.4.11** | [Releases](https://github.com/Furina-main/ESP32-E-ink-screen/releases) |
| MicroPython | 基于 MicroPython 1.24.1（LOLIN_C3_MINI 底包）运行本仓库 `ESP32 - c3/` 下的 Python 代码 | 仓库 `ESP32 - c3/` 目录，或 Release 的 `esp32-python.zip` |

**最新发布 v5.4.11**（Flash / NOFlash 两个完整整包，烧录地址均为 `0x0`）：

- **强制门户（Captive Portal）修复**：v5.4.2 起手机连上热点后自动弹出 `http://192.168.4.1/` 后台页面；v5.4.3 修复手机打开后台页面无样式 / 刷新失败（httpd socket 耗尽）的问题。
- **WiFi 与外挂 Flash 稳定性**：v5.4.5–v5.4.9 修复共享 SPI 总线上外挂 Flash 的采样偏移问题（先改 GPIO bit-bang，再切回硬件 SPI2 + 弱驱动），图库缩略图不再花屏，外挂读取速度提升约 6–7 倍；图库缩略图改为设备端 1/4 缩略图 + ETag 缓存（v5.4.7），外挂下载增加 ETag 缓存。
- **不同外挂 Flash 兼容性**（v5.4.10）：未知 JEDEC 厂商 ID / 容量码不再直接拒收，修正 JEDEC 容量表（Zbit 16 MB 芯片正确识别为 16.0 MB），3 字节寻址 16 MB 上限；支持标准 SPI NOR（4 KB 扇区擦除），大小可通过 `hardware.json` 的 `ext_size_mb` 配置。
- **文件管理器精简与自动化**（v5.4.11）：删除与自动机制重复的手动按钮（立即备份 / 重建外挂目录 / 恢复配置 / 恢复内置图片 / 覆盖已有 / 显示内置存储 / 内外切换），打开页面自动刷新、自动初始化与重建外挂目录、自动校验图片，上传默认按扩展名自动选择位置；所有失败提示都带服务器返回的具体原因。
- 板上有外挂 SPI NOR 芯片选 **Flash** 版；没焊外挂选 **NOFlash** 版（省约 36 KB Flash、约 66 KB 运行内存）。

历史版本（v2.0.0 – v5.4.11）与 3D 外壳文件见 [Releases](https://github.com/Furina-main/ESP32-E-ink-screen/releases)；仓库根目录的 `esp32c3-badge-merged.bin` 为早期 V2.0.0 合并固件备份。

## 烧录

1. 下载 Release 中的完整整包 `.bin`，**烧录地址填 `0x0`**。
2. 工具任选：
   - 网页版：<https://espressif.github.io/esptool-js/>
   - 官方 Flash Download Tool：<https://www.espressif.com.cn/zh-hans/tools-type/flash-download-tools>
   - 命令行：`python -m esptool --chip esp32c3 -p COM3 -b 460800 write-flash 0x0 esp32c3-idf-v5.4.11-Flash.bin`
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
| `LICENSE` | 开源协议 |
| `README.md` | 本文件 |

ESP-IDF（C 固件）工程仍在优化中，暂未上传源码；固件以 [Releases](https://github.com/Furina-main/ESP32-E-ink-screen/releases) 附件形式发布。

## 接线图

<img width="3560" height="2940" alt="接线图" src="https://github.com/user-attachments/assets/3a549706-2cf3-4350-976a-055be0cea19a" />

## 实物与界面预览

<img width="1920" height="1080" alt="实物" src="https://github.com/user-attachments/assets/f938cabe-5b21-4635-8c15-dc4e11c9668e" />
<img width="2538" height="1263" alt="界面预览" src="https://github.com/user-attachments/assets/84316837-d7ed-48d2-9f54-e7ebc0cae201" />
<img width="2557" height="1276" alt="界面预览" src="https://github.com/user-attachments/assets/7f3c3d3e-1242-4fea-a5f0-92245fa57694" />
<img width="2539" height="1252" alt="界面预览" src="https://github.com/user-attachments/assets/38beb718-7e71-4240-b24e-c84de526d020" />

## 反馈与联系

- 邮箱：**loveFurinaO@outlook.com**
- B 站：UP 主 **「我の芙宁娜」**
- 代码完全开源，欢迎自行修改；有好的建议或需求也欢迎联系。
