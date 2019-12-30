![FEZ Domino (SKU:DFR0102)](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0102.jpg "FEZ Domino (SKU:DFR0102)")

## 概述

FEZ是一块运行Microsoft .NET Micro 架构的微型开源板。这意味着,你可以在免费的Microsoft Visual C\# express下用更加高效的编程语言C\#进行编程。搭建你的下一个项目通过连接FEZ Domino和任一扩展板或其他可用元器件,包括USB电缆。
 你会发现FEZ Domino的外观和Arduino Duemilanove的外观相似。兼容性好的原因是现存很多arduino可用的扩展板。TinyCLR.com提供的几种扩展板（以太网,显示,马达驱动等）完全能够支持。这使得FEZ Domino依然简单却有很多功能。所以,它是嵌入式市场中最好用的设备。开发者,专家,兴趣爱好者能够设计出大量可插拔原件的作品。很多库像FAT文件系统,线程,UART, SPI, I2C, GPIO, PWM, ADC, DAC, CAN 等都包括在内。要开始使用FEZ,请到www.tinyclr.com参考FEZ教程和 .NET Micro Micro Framework 初学者指导。
 FEZ Domino和Arduino的兼容性说明
 FEZ Domino和Arduino的类似特性使得开发者能够使用大部分Arduino的扩展板。同一块扩展板,FEZ提供了更好的灵活性和更多功能。不要忘记FEZ Domino有8个额外的IOs在UEXT连接器并且USB host,USB设备,SD卡都直接连到处理器。因此,使用它们不会减少你的可用IO数量。（我们使用的SD卡的SD模块需要6个端口）
 **注意事项：所有的数字/模拟端口,PWM,COM0和SPI(和Arduino Uno一致)在同一位置,其他接口有所不同。**
 例如,FEZ Domino提供3个串行端口供开发者使用。Arduino Uno则只提供了一个串行接口。

## FEZ Domino and Arduino 兼容性

The similar form factor between FEZ Domino and Arduino allows developers to use almost any of the available Arduino shields. While using the same shields, FEZ offers greater flexibility and far more features. Starting with Microsoft Visual C\# Express and the possibility for debugging and ending with high-end libraries like USB host, USB device, threading, XML and many others.

Not to forget that FEZ Domino has extra 8 IOs at the UEXT connector and the USB host, USB device, SD card are all connected directly to the processor and so using those will not reduce your free IO count. (we use SD in real SD mode which requires 6 pins).

Note that all digital/analog pins, PWM, COM1 and SPI are in the same place, other peripherals can be different. For example FEZ Domino provides three serial ports that are available for developers. Arduino only has one and it is used for debugging\!

## 技术规格

  - 72Mhz 32位 ARM
  - USBizi-144 芯片
  - 可用FLASH :148KB
  - 可用RAM: 62 KB
  - 可编程 IO:36
  - 6 PWM 通道
  - 6 模拟输入
  - 1 模拟输出
  - 3 TTL UART(COM)
  - 2 SPI
  - 支持 I2C
  - 支持 CAN Bus
  - USB 主机: HUB, 摇杆, 键盘, 鼠标, 打印机, CDC, 虚拟 serial and custom
  - SD/MMC 卡:内置 4-bit Micro SD 连接器
  - 时钟模块(RTC):内置
  - 电池 RAM:2KB
  - 工作功耗:110mA
  - 理想功耗: 65mA
  - 睡眠:12.5mA
  - 工作温度:-40° to +85°
  - RoHS 认证: Yes

## 安装步骤

  - 第0步：我们使用的版本更新固件和升级固件[1](http://www.ghielectronics.com/downloads/general/teraterm_utf8-4.53.zip下载)
  - 第1步：安装Microsoft Visual C＃速成[2](http://www.microsoft.com/express/Downloads/＃2010视觉CS下载)
  - 步骤2：安装微软NETMF 4.1 SDK [3](http://www.ghielectronics.com/downloads/NETMF/GHI％20NETMF％20v4.1％20SDK.zip下载)
  - 步骤3：安装GHI的NETMF USB驱动32-Bit/64-Bit自动安装（可选）[20NETMF％％20USB％20Drivers％的2032-Bit.zip 32位](http://ghielectronics.com/downloads/NETMF/GHI) \[％http://ghielectronics.com/downloads/NETMF/GHI 20NETMF％20USB％20Drivers％2064-Bit.zip 64位\]

## 相关文档

  - [Domino 官网](http://www.tinyclr.com/hardware/1/fez-domino/)
  - [设计文件](http://www.tinyclr.com/downloads/Domino/FEZDomino%20Design.zip)
  - [原理图](http://www.tinyclr.com/downloads/Domino/FEZDomino_sch.pdf)

`   <br><br><br>`

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 [FEZ Domino](http://www.dfrobot.com.cn/index.php?route=product/product&filter_description=true&filter_sub_category=true&product_id=148) 

 [category: Product Manual](category__Product_Manual "wikilink") [category: DFR Series](category__DFR_Series "wikilink") [category: MicroControllers](category__MicroControllers "wikilink")