# ESP32---
专门为华为墨水屏做到一个徽章，包含外壳3df文件，使用的是micropython固件，或者可以选择我提供的BIN文件，bin固件烧录后比起Python速度快10倍以上，另外同时支持A0和A1固件

固件下载地址https://www.micropython.org/download/LOLIN_C3_MINI/


Flash Download Tool下载地址https://www.espressif.com.cn/zh-hans/tools-type/flash-download-tools配合bin文件一起使用


代码完全开源，可以选择自己进行更改，接线图也会放在这里

ESP32 引脚 (丝印)	对应模块	                模块引脚名称	功能说明
3V3	              墨水屏 & 外挂Flash	      VCC / 3.3V	电源正极（两者共用）


GND	              墨水屏 & 外挂Flash	      GND	电源地（两者共用）




GPIO 4 (IO4)	    墨水屏 & 外挂Flash	      SCK / CLK	SPI 时钟线（两者并联共用）



GPIO 6 (IO6)	    墨水屏 & 外挂Flash	      MOSI / DIN / SDI	SPI 数据输入（两者并联共用）


GPIO 5 (IO5)	    墨水屏 & 外挂Flash	      MISO / DOUT / SDO	SPI 数据输出（两者并联共用）


GPIO 10 (IO10)	  墨水屏	CS / CSB	        屏幕片选（低电平有效）


GPIO 3 (IO3)	    墨水屏	DC / D/C	        屏幕数据/命令切换


GPIO 20 (IO20)	  墨水屏	RST / RES	        屏幕复位引脚


GPIO 21 (IO21)	  墨水屏	BUSY	            屏幕忙状态检测（输入）


GPIO 7 (IO7)	    外挂 SPI Flash	CS / CSB	Flash 片选（低电平有效）



<img width="918" height="730" alt="屏幕截图 2026-11-18 192017" src="https://github.com/user-attachments/assets/6c248b88-0e12-4e3a-bb55-ae326f4fa996" />



另外python代码其实很极限了，如果加功能的话可能会崩溃哦


下附实际做好后的实际图片

<img width="1920" height="1080" alt="微信图片_20261118192647_85_77" src="https://github.com/user-attachments/assets/f938cabe-5b21-4635-8c15-dc4e11c9668e" />
<img width="1920" height="1080" alt="微信图片_20261118192654_86_77" src="https://github.com/user-attachments/assets/0ef50225-e816-4afe-91ab-5a9fa0956b76" />
<img width="2557" height="1315" alt="image" src="https://github.com/user-attachments/assets/2c71a266-8271-4df5-aae4-4fc04d777613" />
<img width="2538" height="1263" alt="image" src="https://github.com/user-attachments/assets/84316837-d7ed-48d2-9f54-e7ebc0cae201" />
<img width="2557" height="1276" alt="image" src="https://github.com/user-attachments/assets/7f3c3d3e-1242-4fea-a5f0-92245fa57694" />
<img width="2539" height="1252" alt="image" src="https://github.com/user-attachments/assets/38beb718-7e71-4240-b24e-c84de526d020" />







