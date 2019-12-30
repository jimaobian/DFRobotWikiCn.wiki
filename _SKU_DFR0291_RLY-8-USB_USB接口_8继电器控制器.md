## 概述

RLY-8是一款基于USB继电器控制模块，通过本模块可以实现通过USB线网控制继电器模块，从而实现远程控制电器开关实现电源集中管理的目的，模块通过一根USB线来实现通信。适用于：家居装修、酒店宾馆、商场厂房、网吧、卡拉oK定时管理、日常办公、实体店铺监控、物连网、工控设备、测试设备电源控制，无人值守、地下管道、矿山设备，船舶，机站机房，路灯管理、智能管理，集中管理。

## 产品基本参数

  - 数据通信：TCP/UDP
  - 模块功耗：7.5V DC 2A Max
  - 最大控制：277V AC 10A
  - 控制方式：基于USB，来控制模块。

## 操作说明

### 硬件操作

1）硬件清单

1x RLY-8-USB

1x 方头USB线

2）硬件连接 ![12343.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/12343.png "12343.png")

### 软件操作

1）下载上位机软件

[上位机下载](http://pan.baidu.com/s/1bnhdl3h)

2）上位机控制POE继电器

A、打开上位机软件

![DFR0291_1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0291_1.png "DFR0291_1.png")

B、选择“Serial port control relay” ![DFR0291_9.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0291_9.png "DFR0291_9.png")

C、配置串口号、波特率 ![DFR0291_10.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0291_10.png "DFR0291_10.png") 注：RLY-8-USB是波特率自适应

3）恢复出厂设置

在设备上有一个复位按钮，按下2s，之后出现指示灯闪，表示恢复出厂成功。

## 通信格式

  - 命令格式：

1）继电器按钮控制命令格式：

|         |      |           |          |         |           |           |          |  |
| ------- | ---- | --------- | -------- | ------- | --------- | --------- | -------- |  |
| 帧头（2字节） |      | 目的地址（1字节） | 包长度（1字节） | 命令（1字节） | 继电器号（1字节） | 继电器值（1字节） | 校验和（1字节） |  |
| 0x55    | 0xAA | addr      | 0x08     | 0x00    | 继电器值      | 继电器号      | 0x00     |  |

例如：主机发送给设备地址为0x01的设备的1号继电器，控制其闭合：

0x55 0xAA 0x01 0x08 0x00 0x01 0x01 0x00

注：1）addr：每个继电器的地址 2)继电器号：为0x01-0x08。 2)继电器值：0x01表示闭合，0x00表示断开。

2）读取继电器状态命令格式：

|         |      |           |          |         |             |          |          |
| ------- | ---- | --------- | -------- | ------- | ----------- | -------- | -------- |
| 帧头（2字节） |      | 目的地址（1字节） | 包长度（1字节） | 命令（1字节） | 波特率设置值（1字节） | 固定值（1字节） | 校验和（1字节） |
| 0x55    | 0xAA | addr      | 0x08     | 0x04    | 0x00        | 0x00     | 0x00     |

例如：读取0x01设备的工作状态：

0x55 0xAA 0x01 0x08 0x04 0x00 0x00 0x00

返回：0x08（八位代表板子的继电器的号，每一位的0表示打开，1表示关闭）

## 上位机源代码

[上位机源代码](http://www.dfrobot.com.cn/community/forum.php?mod=attachment&aid=ODMxOHw3NmZlOTZkNHwxNDE1MDgxNzc2fDE5MjB8MjMyMA%3D%3D)

[USB接口 8继电器控制器](http://www.dfrobot.com.cn/community/forum.php?mod=attachment&aid=ODMxN3wwNmIxNDlkMHwxNDE1MDgxNzc2fDE5MjB8MjMyMA%3D%3D)