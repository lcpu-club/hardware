## 基于Tang Primer 25K的单板迷你计算机
[CUBE](https://github.com/AnterCreeper/CUBE)

#### Probably Lowest Price
- 核心板: CNY 99
- 视频输出板(pdaltmode): PCB CNY 6; Components CNY 42;
- 核心板载板: PCB CNY 6; Components CNY 46;
- microSD 内存卡(64GBytes): CNY 36

#### Features
- 1080p 60fps 视频与数字音频输出，通过 DisplayPort over Type-C, 并具备USB功能
- 立体声音频输出(via Top HAT)
- 32MB(256Mbit) HYPERRAM(R) DRAM 内存
- microSD 存储
- EEPROM, 用于记录固件
- 可编程电平通用IO，支持1.2V, 1.5V, 1.8V, 2.5V, 3.3V等电平，可用于各种电平的设备
- USB HID 主机，支持鼠标键盘等(via Top HAT)
- USB 12Mbps 全速设备，可用于模拟声卡、CDC串口、大容量存储等
- MIPI PHY TX/RX 4 lanes

#### HAT
##### 1. Top HAT
- USB HID to I2C HID Converter
- 立体声音频输出
- 音频高精度参考时钟芯片

##### 2. Top-Top HAT
- Option 1: 视频输入扩展板, 来自 HDMI、CSI-2、DVP、USB(Convert by MPU) 等
- Option 2(*): eMMC 扩展板; 或 NAND Flash 板
- Option 3(*): 蓝牙音频扩展板, 搭载蓝牙音频发射与接受功能
- Option 4(*): ADC/DAC 扩展板

##### 3. Bottom HAT (Replace Video Output HAT)
- Option 1: 双路 RTL8211 千兆以太网, 26 pins
- Option 2(*): FT245 USB2.0 FIFO, 用于和主机进行通讯; 或 USB2.0 UTMI PHY; 或 USB3.0
