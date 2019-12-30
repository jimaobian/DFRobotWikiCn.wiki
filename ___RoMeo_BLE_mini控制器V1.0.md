## 概 述

RoMeo BLE mini控制器是RoMeo BLE控制器的缩小版。当前Romeo主板深受机器人爱好者的欢迎，Romeo本身具备 两路电机驱动，多路数字接口和模拟量接口，用于舵机控制，数字量的输出输入，

模拟传感器的采集，蓝牙4.0等满足了一个完整的机器人项目的需求。但是标准的romeo 体积比较大，不能应用到微型 轮式小车、虫虫机器人等项目，

为此开发一款RoMeo BLE mini 来满足客户微型化机器人的搭建需求。 


## 性能描述

  - BLE芯片: TI CC2540
  - 传输距离： 空旷地带70m以�
  - 支持蓝牙远程更新Arduino程序
  - 支持蓝牙HID
  - 支持iBeacons
  - 支持AT指令配置BLE
  - 支持串口透�
  - 支持主从机切换
  - 支持通过usb更新BLE芯片程序
  - 微处理器:ATmega328P
  - 引导装载程序：Arduino UNO
  - 8 通道数字 I/O
  - 2 PWM 通道 (Pin11,Pin10)
  - 4通道模拟输入
  - USB接口
  - 自动切换输入电源
  - ICSP下载程序接口
  - 串行接口TTL电平
  - 具有I2C接口
  - 2路1.5A电流的H桥电机驱动接口
  - 尺寸：45x38.5mm




## 控制器丝印说明

|                                                                    |                                                                   |
| ------------------------------------------------------------------ | ----------------------------------------------------------------- |
| ![Romeo BLE mini正面示意图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Romeo_BLE_mini_1.png "Romeo BLE mini正面示意图") | ![Romeo BLE mini反面示意图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Romeo_BLE_mini2.png "Romeo BLE mini反面示意图") |

|                 |                                                                                                                        |
| --------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 丝印              | 说明                                                                                                                     |
| \+VIN—          | 电机驱动外接电源和控制器外接电源；+（正极）5\~10V；-（负极）接地                                                                                   |
| \+Servo—        | 数字口电源输入5\~20V                                                                                                          |
| MA1 MA2/MB1 MB2 | 2路电机控制端；MA1(PIN3) MA2(PIN5) MB1(PIN9) MB2(PIN6)                                                                        |
| I2C             | I2C接口：SDA SCL GND 5V                                                                                                   |
| A 5V GND        | 标准模拟接口；A(蓝色）模拟口0,1,2,3；5V（红色）电源正极；GND(黑色)电源负极                                                                          |
| D VCC GND       | 标准数字接口；D（绿色）数字口2,4,7,8,10（pwm）,11（pwm）,12,13；VCC(红色)电源正极（当Servo端口未接电源时VCC为5V，当Servo端口接上电源时VCC为Servo端的输入电源）；GND(黑色)电源负极 |
| LED指示灯          | PWR 电源指示灯；TX 发送数据指示灯；RX 接收数据指示灯；L D13信号指示灯；LINK 蓝牙连接指示灯；PAIR 蓝牙配对指示灯；WARN 电机驱动芯片警告指示灯（当温度过高或电流过大亮，未接电机时微亮）             |
| RESET           | 控制器复位按键                                                                                                                |
| BOOT            | 蓝牙固件更新按键                                                                                                               |




## RoMeo BLE mini手机连接示例

RoMeo BLE mini的手机连接示例请参考[Bluno 手机连接示例](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno%E8%93%9D%E7%89%994.0%E6%8E%A7%E5%88%B6%E5%99%A8_%E5%85%BC%E5%AE%B9Arduino#BLUNO.E5.9F.BA.E7.A1.80.E7.A4.BA.E4.BE.8B)





## 通过BLE进行无线编程

RoMeo BLE mini 无线编程下载请参考[Bluno 无线编程下载](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno%E8%93%9D%E7%89%994.0%E6%8E%A7%E5%88%B6%E5%99%A8_%E5%85%BC%E5%AE%B9Arduino#.E9.80.9A.E8.BF.87BLE.E8.BF.9B.E8.A1.8C.E6.97.A0.E7.BA.BF.E7.BC.96.E7.A8.8B)





## 通过AT指令配置BLE设备

RoMeo BLE mini AT 命令的配置方式也与Bluno相同，请参考[Bluno AT 命令表](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno%E8%93%9D%E7%89%994.0%E6%8E%A7%E5%88%B6%E5%99%A8_%E5%85%BC%E5%AE%B9Arduino#.E9.80.9A.E8.BF.87AT.E6.8C.87.E4.BB.A4.E9.85.8D.E7.BD.AEBLE.E8.AE.BE.E5.A4.87_2)





## 升级RoMeo BLE mini上的BLE固件（AT+VERSION查询版本）

RoMeo BLE mini升级固件的方法和BLUNO相似, 请参考BLUNO的Wiki中"[升级BLUNO上的BLE固件](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno蓝牙4.0控制器_兼容Arduino#.E5.8D.87.E7.BA.A7BLUNO.E4.B8.8A.E7.9A.84BLE.E5.9B.BA.E4.BB.B6.EF.BC.88AT.2BVERSION.E6.9F.A5.E8.AF.A2.E7.89.88.E6.9C.AC.EF.BC.89)"章节

## ICSP接口说明

ICSP接口说明如图：![Bluno Beetle-ICSP接口](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/ICSP.png "Bluno Beetle-ICSP接口")

  - ICSP1 Atmega328p
  - ICSP2 CC2540