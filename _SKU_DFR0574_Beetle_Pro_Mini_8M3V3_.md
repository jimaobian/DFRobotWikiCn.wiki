![Beetle](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Beetle_face45_pic.jpg "Beetle")

## 简介

Beetle Pro Mini(8M3V3)是DFRduino Pro Mini (8M3.3V328)极简版本，引出了4个模拟口和6个数字口以及UART和I2C接口，板载下载电路，无需外接下载器，你可以直接使用USB烧录程序，它是专门为电子制作爱好者和工作坊设计的微型Arduino控制器。更小的尺寸将满足你更多的创意。 其特点是：

  - 27mm X 29mm小巧尺寸
  - 通过Micro USB接口可直接下载、调试程序，无需编程器
  - 大尺寸镀金IO口，方便将导线拧于其上，也易于用导电线缝制在衣服上，不焊接也可以使用
  - 一组蜂窝形镀金电源接口，方便使用

Beetle与Arduino环境兼容，板类型选择Arduino Pro or Pro Mini,处理器选择ATmega328P(3.3V,8MHz)

## 产品参数

![Beetle Pro Mini尺寸图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0574_SIZE.jpg "Beetle Pro Mini尺寸图")

  - 微控制器：ATmega328P
  - 时钟频率：8 MHz
  - VIN供电电压：DC 3.5V-16V DC
  - 数字口数量：8个(D0,D1复用串口)
  - PWM接口数量：3个
  - 模拟输入口数量：6个(A4,A5复用IIC)
  - UART端口：1组
  - I2C端口：1组
  - Micro USB接口： 1个
  - 电源端口： 1组
  - Flash空间：32 KB (2K已用于bootloader)
  - SRAM空间：2KB
  - EEPROM空间：1 KB
  - 尺寸：27mm\*29mm




## 引脚定义

|                                                                    |                                                                    |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| ![Beetle Pro Mini正面示意图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0574_TOP_01.jpg "Beetle Pro Mini正面示意图") | ![Beetle Pro Mini反面示意图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0574_BOTTOM.jpg "Beetle Pro Mini反面示意图") |

  - 单板上IO端口丝印（单板上印刷的标识）与Arduino端口对应关系：

|            |             |             |             |
| ---------- | ----------- | ----------- | ----------- |
| ''' 丝印 ''' | ''' 数字口 ''' | ''' 模拟口 ''' | ''' 功能口 ''' |
| D2         | 2           |             |             |
| D3         | 3           |             |             |
| D4         | 4           |             |             |
| D11        | 11          |             |             |
| D12        | 12          |             |             |
| D13        | 13          |             |             |
| A0         |             | A0          |             |
| A1         |             | A1          |             |
| A2         |             | A2          |             |
| A3         |             | A3          |             |
| TX         | 1           |             | Serial-TX   |
| RX         | 0           |             | Serial-RX   |
| SDA        |             | A4          | IIC-SDA     |
| SCL        |             | A5          | IIC-SDC     |




  - 单板上电源端口丝印说明：

|            |              |
| ---------- | ------------ |
| ''' 丝印 ''' | ''' 功能描述 ''' |
| VIN        | 电源正极         |
| 3V3        | 电源正极3.3V     |
| \-         | GND          |

## 使用教程

### 供电方式

使用USB线缆供电 或 连接电源到Beetle Pro Mini（8M3V3）的电源接口。

### 程序加载

Beetle Pro Mini兼容Arduino Mini or Pro Mini，板类型选择Arduino Pro or Pro Mini,处理器选择ATmega328P(3.3V,8MHz)

### 样例代码

在Beetle Pro Mini端口范围内，Arduino Pro or Pro Mini(ATmega328P 3.3V,8MHz)已有代码都可以使用。

    注意：对于大负载应用（比如控制电机），需要将该负载的VCC和GND直接和供电电源连接，同时在Beetle Pro Mini的电源端口上并联10uF以上电容，以防止大负载启动瞬间导致Beetle Pro Mini重启或程序跑飞。

## 疑难解答

更多问题及有趣的应用，[请访问论坛](http://www.dfrobot.com.cn/community/forum.php)

## 更多

[库安装](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=1854&page=1&extra=#pid6805) 
 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买[Beetle 控制器 (SKU:DFR0282)](http://www.dfrobot.com.cn/goods-839.html)