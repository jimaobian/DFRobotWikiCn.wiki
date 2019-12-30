## 概述

RLY-8是一款基于USB继电器控制模块，通过本模块可以实现通过USB线网控制继电器模块，从而实现远程控制电器开关实现电源集中管理的目的，模块通过一根USB线来实现通信。适用于：家居装修、酒店宾馆、商场厂房、网吧、卡拉oK定时管理、日常办公、实体店铺监控、物连网、工控设备、测试设备电源控制，无人值守、地下管道、矿山设备，船舶，机站机房，路灯管理、智能管理，集中管理。

## 产品基本参数

  - 数据通信：TCP/UDP
  - 模块功耗：7.5V DC 2A Max
  - 最大控制：277V AC 10A
  - 控制方式：基于USB，来控制模块。

## 操作说明

### 硬件操作

**1）硬件清单**

  - RLY-8-USB

<!-- end list -->

  - 方头USB线

**2）硬件连接** ![12343.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/12343.png "12343.png")

### 软件操作

在页面最后有软件及驱动等的下载链接，请点击下载。

#### 1 安装USB虚拟串口驱动

![DFR0291_driver1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0291_driver1.png "DFR0291_driver1.png") ![DFR0291_driver2.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0291_driver2.png "DFR0291_driver2.png") ![DFR0291_driver3.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0291_driver3.png "DFR0291_driver3.png")

#### 2 打开上位机软件

![DFR0291_1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0291_1.png "DFR0291_1.png")

![DFR0291_9.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0291_9.png "DFR0291_9.png")

#### 3 修改串口号、波特率

![DFR0291_10.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0291_10.png "DFR0291_10.png") **注：**RLY-8-USB是波特率自适应。

#### 4 输入继电器地址（默认为：0x11），点击Read读取继电器状态

![DFR0291_read_all_state.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0291_read_all_state.png "DFR0291_read_all_state.png")

#### 5 上位机控制POE继电器

![DFR0291_control_PC.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0291_control_PC.png "DFR0291_control_PC.png")

#### 6 恢复出厂设置

如果有需要，可以进行出厂设置。在设备上有一个复位按钮，按下2s，之后出现指示灯闪，表示恢复出厂成功。

### 应用

这里，我用继电器来控制两个LED灯。 ![DFR0291_10app.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0291_10app.png "DFR0291_10app.png")

## 上位机源代码

[上位机源代码](http://www.dfrobot.com.cn/community/forum.php?mod=attachment&aid=ODMxOHw3NmZlOTZkNHwxNDE1MDgxNzc2fDE5MjB8MjMyMA%3D%3D)

[USB接口 8继电器控制器](http://www.dfrobot.com.cn/community/forum.php?mod=attachment&aid=ODMxN3wwNmIxNDlkMHwxNDE1MDgxNzc2fDE5MjB8MjMyMA%3D%3D)

[USB虚拟串口驱动](https://github.com/Arduinolibrary/DFRobot_Relay_8_resource/blob/master/stm32_usb_driver.rar?raw=true)