## 基于Tang Primer 25K的单板迷你计算机
[CUBE](https://github.com/AnterCreeper/CUBE)

#### Probably Lowest Price
- 核心板: CNY 99
- 视频输出板(pdaltmode): PCB CNY 6; Components CNY 42;
- 核心板载板: PCB CNY 6; Components CNY 46;
- microSD 内存卡(64GBytes): CNY 36

#### Features
- 1080p 60fps 视频与数字音频输出，通过 DisplayPort over Type-C, 并具备USB功能
- 立体声音频输出与数字硅麦克风
- 32MB(256Mbit) HYPERRAM(R) DRAM 内存
- microSD 存储
- EEPROM, 用于记录固件
- 可编程电平通用IO，支持1.2V, 1.5V, 1.8V, 2.5V, 3.3V等电平，可用于各种电平的设备
- USB HID 主机，支持鼠标键盘等
- USB 12Mbps 全速设备，可用于模拟声卡、CDC串口、大容量存储等
- MIPI PHY TX/RX 4 lanes

#### Gadget
##### 1. Bottom Ethernet HAT
- 双路千兆位以太网

##### 2. Bottom Video HAT
- 视频与数字音频输出，通过 DisplayPort over Type-C

##### 3. Top HAT, at 3.3 volts
- FT2232H USB 2.0 FIFO & Jtag Debugger
- Stereo Audio Headphone Output
- Digital MEMS Microphone
- USB HID to I2C HID

##### 4. Camera
- Option 1: OV5640 DVP Camera
- Option 2: CSI-2 to DVP Converter Module, supporting Raspberrypi CAM pinout

##### 5. Others (T.B.D)
- NAND Flash
- ADC/DAC
- USB 2.0 ULPI PHY
