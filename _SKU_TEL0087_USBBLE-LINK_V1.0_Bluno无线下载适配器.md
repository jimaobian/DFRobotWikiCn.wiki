![USBBLE-LINK V1.0 Bluno无线下载适配器(SKU:TEL0087)](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Bluno_adapter.jpg "USBBLE-LINK V1.0 Bluno无线下载适配器(SKU:TEL0087)")

## 产品简介

Bluno系列是DFRobot开发的一款具有革命性的产品，它不但完全兼容传统的Arduino以外，还具有无线下载程序的功能，也就是说可以摆脱USB线的束缚，远距离更新内部应用程序。

不过Bluno采用的是蓝牙4.0无线技术，目前具备蓝牙4.0的电脑不多，所以DFRobot研发了一款适用于Bluno系列下载程序的适配器USBBLE-LINK，专用于各种台式机、笔记本。

USBBLE-LINK是基于蓝牙4.0的通讯模块，它采用U盘造型设计，体积尺寸紧凑，可直接插到电脑是USB口上，安装Arduino uno的USB驱动，默认为主机模式，和Bluno系列产品配对后即可无线烧录程序。 
 


## 技术规格

  - 蓝牙芯片： TI CC2540
  - 工作频率： 2.4GHz
  - 数据速率-最大值： 1Mbps GFSK
  - 调制或协议： 蓝牙低功耗，V4.0
  - 功耗： 工作时：平均10.6mA；待机：8.7mA
  - 灵敏度： -93dBm
  - 接口： 标准USB
  - 工作温度范围： -0 ℃ \~ +70 ℃
  - 有效传输距离： 5-20m左右（视产品不同而距离也所不同）
  - 尺寸： 32\*16mm

<!-- end list -->

  - 支持通过AT指令调试BLE
  - 支持主从机切换
  - 支持串口透�
  - 支持蓝牙远程更新Arduino程序（即蓝牙4.0无线编程，仅限于DFRobot的Bluno系列产品）
  - 支持通过usb更新固件


 


## 通过USBBLE-Link进行无线编程

在这个章节里，您将学会如何使用BLE进行无线下载程序。

### 准备材料

  - USBBLE-Link x1
  - Bluno x1

### 详细步骤

将USBBLE-link插到电脑USB口上，如果没有安装过驱动，需要安装USB驱动，驱动的安装请参考这篇文章，[这是链接](http://wiki.dfrobot.com.cn/index.php/Arduino驱动的安装)。

然后将Bluno系列产品接上外接电源（注意可以不用插接USB线），打开Arduino IDE，选择一个例程，硬件选择相应的主板，端口选择USBBLE-link对应的COM口，离USBBLE-link一定距离，

等待Bluno系列产品上的link指示灯亮起后，就可以无线下载程序了，当然距离越近连接速度越快，下载成功率也越高。 
 


## 升级USBBLE-Link上的BLE固件

USBBLE-link升级固件的方法和Bluno相似,不过USBBLE-link的BOOT按钮在外壳内，需要使用一根回形针从小孔中捅进去按住BOOT按钮，其他步骤请参考Bluno的Wiki中"升级Bluno上的BLE固件"章节([这是链接](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno蓝牙4.0控制器_兼容Arduino#.E5.8D.87.E7.BA.A7BLUNO.E4.B8.8A.E7.9A.84BLE.E5.9B.BA.E4.BB.B6.EF.BC.88AT.2BVERSION.E6.9F.A5.E8.AF.A2.E7.89.88.E6.9C.AC.EF.BC.89)) USBBLE-Link的固件与BLE-Link相同，可以直接升级BLE-Link固件。 
 


## 通过AT指令配置BLE设备

USBBLE-link通过AT指令配置BLE设备的方法和Bluno相同, 请参考Bluno的wiki中"通过AT指令配置BLE设备"章节([这是链接](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno蓝牙4.0控制器_兼容Arduino#.E9.80.9A.E8.BF.87AT.E6.8C.87.E4.BB.A4.E9.85.8D.E7.BD.AEBLE.E8.AE.BE.E5.A4.87_2)) 
 


## 相关资料

  - [BLE-LINK和Bluno共享的资源](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno蓝牙4.0控制器_兼容Arduino#.E7.9B.B8.E5.85.B3.E8.B5.84.E6.96.99)




![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")Go Shopping [USBBLE-LINK V1.0 Bluno无线下载适配器 SKU:TEL0087](http://www.dfrobot.com.cn/goods-1065.html) 

 [category: Product Manual](category__Product_Manual "wikilink") [category: MicroControllers](category__MicroControllers "wikilink") [category: Wireless](category__Wireless "wikilink") \<\!--Hidden Categories--\!\>

[category: Diagram](category__Diagram "wikilink") [category: DFRobot](category__DFRobot "wikilink")