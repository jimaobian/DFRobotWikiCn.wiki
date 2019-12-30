## 产品简介

想象一下用Arduino或者IOS结合Arduino开发一款可穿戴的移动设备，比如智能手机、智能手环、智能计步器等等，这些可穿戴设备可以通过蓝牙4.0与你的手机通信。通过低功耗的蓝牙4.0链接成星型的低功耗网络，达成快速的实时通讯，许多的软件工程师或者硬件工程师都希望有这样一个平台来实现以上功能。

BLE-LINK是基于蓝牙4.0的通讯模块，它采用XBEE造型设计，体积尺寸紧凑，兼容XBEE的扩展底座，适用于各种3.3V的单片机系统。它也可以实现两个蓝牙模块之间点对点无线透明传输，主从机设置，无线烧录程序，甚至与PC建立HID连接。

同时我们为开发者提供了极大的自由度和支持准备，用户不仅可以通过AT指令调试BLE-Link，而且可以通过USB更新BLE-Link的芯片程序。

BLE-LinK蓝牙4.0通讯模块可以使用XBEE底座插接到Arduino控制器上，从而实现蓝牙无线控制。

## 技术规格

  - 蓝牙芯片： TI CC2540
  - 工作频率： 2.4GHz
  - 数据速率-最大值： 1Mbps GFSK
  - 调制或协议： 蓝牙低功耗，V4.0
  - 功耗： 工作时：平均10.6mA；待机：8.7mA
  - 灵敏度： -93dBm
  - 电压-电源： 3.3V
  - 工作温度范围： -10 ℃ \~ +65 ℃
  - 最远传输距离： 30m左右（空旷地带）
  - 尺寸： 32\*22mm

<!-- end list -->

  - 支持通过AT指令调试BLE
  - 支持主从机切换
  - 支持串口透�
  - 支持蓝牙远程更新Arduino程序（即蓝牙4.0无线编程，仅限于DFRobot的Bluno系列产品）
  - 支持通过usb更新BLE固件
  - 支持蓝牙HID
  - 配套Android和IOS应用，开放的源码，适合用户二次开发

## Android支持机型

配备蓝牙4.0Android 4.3及以上系统：

  - Nexus 4+
  - 小米2s
  - 三星Galaxy s4
  - 三星Galaxy note 3

## Apple支持机型

IOS 7.0+设备

  - iPhone 4S+
  - iPad 3+
  - iPad Mini
  - iPod 5th Gen

## 引脚分布

![BLE-LINK pinout](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BLE-Link_detail.png "BLE-LINK pinout") 
 
 


## Ble-link基础示例

这个章节里，您将学会如何用BLE-Link连接Apple 或者Android的设备

### 准备材料

  - BLE-LinK x1
  - Micro USB 线x1
  - Android 4.3+ 设备 或者 IOS设备
  - 带有Xbee接口的Arduino设备

### 详细步骤

BLE-link的使用方法基本与BLUNO一致, 请参考BLUNO wiki的BLUNO基础示例章节([这是链接](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno蓝牙4.0控制器_兼容Arduino#BLUNO.E5.9F.BA.E7.A1.80.E7.A4.BA.E4.BE.8B))


 
 


## 通过BLE-Link进行无线编程

在这个章节里，您将学会如何使用BLE进行无线编程。

### 准备材料

  - Ble-link x2
  - Micro USB 线 x2
  - XBee/Bluetooth Bee 适配器 x2

### 详细步骤

BLE-link的使用方法基本与BLUNO一致, 请参考BLUNO的Wiki中的"通过BLE进行无线编程"章节([这是链接](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno蓝牙4.0控制器_兼容Arduino#.E9.80.9A.E8.BF.87BLE.E8.BF.9B.E8.A1.8C.E6.97.A0.E7.BA.BF.E7.BC.96.E7.A8.8B))


 
 


## 升级BLE-Link上的BLE固件

BLE-link升级固件的方法和BLUNO相似, 请参考BLUNO的Wiki中"升级BLUNO上的BLE固件"章节([这是链接](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno蓝牙4.0控制器_兼容Arduino#.E5.8D.87.E7.BA.A7BLUNO.E4.B8.8A.E7.9A.84BLE.E5.9B.BA.E4.BB.B6.EF.BC.88AT.2BVERSION.E6.9F.A5.E8.AF.A2.E7.89.88.E6.9C.AC.EF.BC.89))


 


## 通过AT指令配置BLE设备

BLE-link通过AT指令配置BLE设备的方法和BLUNO相同, 请参考BLUNO的wiki中"通过AT指令配置BLE设备"章节([这是链接](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno蓝牙4.0控制器_兼容Arduino#.E9.80.9A.E8.BF.87AT.E6.8C.87.E4.BB.A4.E9.85.8D.E7.BD.AEBLE.E8.AE.BE.E5.A4.87_2))

请注意：本产品在与IO扩展板配合使用时，无法进行AT指令调试。使用microUSB连接在电脑后，BLE LINK会模拟成UNO，可以使用Arduino IDE 串口监视器进行AT指令调试。


 
 


## 相关资料

  - [BLE-LINK和Bluno共享的资源](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno蓝牙4.0控制器_兼容Arduino#.E7.9B.B8.E5.85.B3.E8.B5.84.E6.96.99)
  - [BLE-LINK原理图 V1.0](http://www.dfrobot.com/image/data/TEL0073/BLE-LINK%20Schematic.pdf)
  - [BLE-LINK原理图 V1.1](http://www.dfrobot.com.cn/images/upload/File/TEL0073/20150506181759vvp94w.pdf)




![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")Go Shopping [BlE-Link_SKU:TEL0073](http://www.dfrobot.com.cn/goods-843.html) 

 [category: Product Manual](category__Product_Manual "wikilink") [category: MicroControllers](category__MicroControllers "wikilink") [category: Wireless](category__Wireless "wikilink") \<\!--Hidden Categories--\!\>

[category: Diagram](category__Diagram "wikilink") [category: DFRobot](category__DFRobot "wikilink")