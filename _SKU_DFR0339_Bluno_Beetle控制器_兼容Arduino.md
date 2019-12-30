![Bluno Beetle控制(SKU:DFR0339)](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0339_front.jpg "Bluno Beetle控制(SKU:DFR0339)")

## 概 述

Bluno Beetle是可穿戴电子应用的又一突破，让DIY用户在项目设计中有了更多选择。它可以与Bluno系列完全兼容，可以通过Micro USB接口可直接下载、调试程序，无需编程器，同时也支持蓝牙远程更新Arduino程序。V形大尺寸镀金IO口，体积小巧，可将将导线拧于其上，缝制在衣服上，不焊接也可以使用。是可穿戴设备的不二之选。 对于Bluno Beetle的介绍可以参考DFRobot [Bluno介绍](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno%E8%93%9D%E7%89%994.0%E6%8E%A7%E5%88%B6%E5%99%A8_%E5%85%BC%E5%AE%B9Arduino#.E4.BA.A7.E5.93.81.E7.AE.80.E4.BB.8B)。




## 规格描述

|              |           |
| ------------ | --------- |
| 微控制器:        | ATmega328 |
| 时钟频率:        | 16 MHz    |
| 工作电压:        | 5V DC     |
| 数字口数量：       | 4个        |
| 模拟输入口数量：     | 4个        |
| PWM口数量：      | 2个        |
| UART端口：      | 1组        |
| I2C端口：       | 1组        |
| Micro USB接口： | 1个        |
| 电源端口：        | 2组        |




## 引脚定义

|                                                  |                                                  |
| ------------------------------------------------ | ------------------------------------------------ |
| ![Bluno Beetle正面示意图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/正面.png "Bluno Beetle正面示意图") | ![Bluno Beetle反面示意图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/反面.png "Bluno Beetle反面示意图") |

  - 单板上IO端口丝印（单板上印刷的标识）与Arduino端口对应关系：

|     |      |       |      |         |       |
| --- | ---- | ----- | ---- | ------- | ----- |
| 丝印  | 数字端口 | PWM端口 | 模拟端口 | 串口      | I2C端口 |
| RX  | 0    |       |      | Serial0 |       |
| TX  | 1    |       |      | Serial0 |       |
| SDA | A4   |       |      |         | SDA   |
| SCL | A5   |       |      |         | SCL   |
| D2  | 2    |       |      |         |       |
| D3  | 3    | 3     |      |         |       |
| D4  | 4    |       |      |         |       |
| D5  | 5    | 5     |      |         |       |
| A0  | A0   |       | A0   |         |       |
| A1  | A1   |       | A1   |         |       |
| A2  | A2   |       | A2   |         |       |
| A3  | A3   |       | A3   |         |       |

  - 单板上电源端口丝印说明：

|     |            |
| --- | ---------- |
| 丝印  | 说明         |
| VIN | 外接电源正极\<8V |
| 5V  | 5V电源正极     |
| GND | 电源负极       |




## 供电方式

  - 使用USB线缆供电 5V
  - 外接电源 \<8V




## Bluno Beetle手机连接示例

Bluno Beetle的手机连接示例请参考[Bluno 手机连接示例](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno%E8%93%9D%E7%89%994.0%E6%8E%A7%E5%88%B6%E5%99%A8_%E5%85%BC%E5%AE%B9Arduino#BLUNO.E5.9F.BA.E7.A1.80.E7.A4.BA.E4.BE.8B)


 


## 通过BLE进行无线编程

Bluno Beetle 无线编程下载请参考[Bluno 无线编程下载](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno%E8%93%9D%E7%89%994.0%E6%8E%A7%E5%88%B6%E5%99%A8_%E5%85%BC%E5%AE%B9Arduino#.E9.80.9A.E8.BF.87BLE.E8.BF.9B.E8.A1.8C.E6.97.A0.E7.BA.BF.E7.BC.96.E7.A8.8B)


 


## 通过AT指令配置BLE设备

Bluno Beetle AT 命令的配置方式也与Bluno相同，请参考[Bluno AT 命令表](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno%E8%93%9D%E7%89%994.0%E6%8E%A7%E5%88%B6%E5%99%A8_%E5%85%BC%E5%AE%B9Arduino#.E9.80.9A.E8.BF.87AT.E6.8C.87.E4.BB.A4.E9.85.8D.E7.BD.AEBLE.E8.AE.BE.E5.A4.87_2)


 


## 升级Bluno Beetle上的BLE固件（AT+VERSION查询版本）

Bluno Beetle升级固件的方法和BLUNO相似, 请参考BLUNO的Wiki中"[升级BLUNO上的BLE固件](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno蓝牙4.0控制器_兼容Arduino#.E5.8D.87.E7.BA.A7BLUNO.E4.B8.8A.E7.9A.84BLE.E5.9B.BA.E4.BB.B6.EF.BC.88AT.2BVERSION.E6.9F.A5.E8.AF.A2.E7.89.88.E6.9C.AC.EF.BC.89)"章节

## ICSP接口说明

ICSP接口说明如图：![Bluno Beetle-ICSP接口](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/ICSP.png "Bluno Beetle-ICSP接口")

  - ICSP1 Atmega328p
  - ICSP2 CC2540

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 [Bluno Beetle控制器 兼容Arduino (SKU:DFR0339)](http://www.dfrobot.com.cn/goods-1097.html)