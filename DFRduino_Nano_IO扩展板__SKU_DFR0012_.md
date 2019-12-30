![DFRduino Nano IO扩展板(SKU: DFR0012)](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Arduino_Nano_IO_Shield.jpg "DFRduino Nano IO扩展板(SKU: DFR0012)")

## 概述

DFRduino Nano(兼容Arduino NANO)是一款开源的控制板，非常适合爱好电子制作的朋友制作互动作品，但对于一些不熟悉电子技术的人，要在Arduino上添加电路是一个比较麻烦是事，所以我们设计了一个传感器扩展板，能使大部分传感器轻松地和Arduino Nano控制板连接。
 这款Arduino Nano的扩展板, 使用这款扩展板可以为您的Arduino Nano控制器扩展所有的传感器硬件连线接口。Nano扩展板为你扩展了多个I2C的通讯接口，同时为了便于用户扩展无线模块，扩展板还包含一个兼容Bluetooth V3和APC220的硬件接口。所有的数字口供电，也可以通过接线柱接入，便于用户为私服舵机提供大电流外部供电。

## 技术规格

  - 模块电源：+5V
  - 舵机接线柱供电：+5V
  - 扩展14个数字IO口（14个舵机接口）及电源
  - 8个模拟IO口及电源
  - 6个PWM接口
  - 1个舵机外接电源接线柱
  - 1个外接电源输入插针
  - 5个I2C总线扩展接口
  - 提供AREF输出
  - 提供3.3V输出
  - 兼容APC220/DFRduino Bluetooth V3无线模块接口
  - 模块尺寸：69x54mm

## 链接示意图

![Arduino_Shield11.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Arduino_Shield11.png "Arduino_Shield11.png")





## 示例代码

Not available

## 兼容表

|                    |           |             |      |      |       |
| ------------------ | --------- | ----------- | ---- | ---- | ----- |
|                    | Diecimila | Duemilanove | Mega | Nano | Romeo |
| IO Shield          | Yes       | Yes         | Yes  | No   | No    |
| Motor Shield       | Yes       | Yes         | Yes  | No   | No    |
| Ethernet Shield    | No        | Yes         | No   | No   | Yes   |
| LCD\&Keypad Shield | Yes       | Yes         | Yes  | No   | No    |
| Input Shield       | Yes       | Yes         | Yes  | No   | Yes   |
| XBee Shield        | Yes       | Yes         | Yes  | No   | Yes   |
| Nano IO Shield     | No        | No          | No   | Yes  | No    |

## Stackable Table

|                    |           |
| ------------------ | --------- |
| Shield Name        | Stackable |
| IO Shield          | Yes       |
| Motor Shield       | Yes       |
| Ethernet Shield    | Yes       |
| LCD\&Keypad Shield | No        |
| Input Shield       | No        |
| XBee Shield        | No        |
| Nano IO Shield     | No        |

## 引脚控制表

|                    |                                                |
| ------------------ | ---------------------------------------------- |
| Shield Name        | Control Pin                                    |
| IO Shield          | None                                           |
| Motor Shield       | 6,7,8(5),9(4)                                  |
| Ethernet Shield    | 10,11,12,13                                    |
| LCD\&Keypad Shield | Digital Pin: 4,5,6,7,8,9,10
Analog Pin: 0 |
| Input Shield       | Digital Pin:3,4,5
Analog Pin: 0,1         |
| XBee Shield        | 0,1                                            |
| Nano IO Shield     | None                                           |

## 购买指导

|            |                                         |
| ---------- | --------------------------------------- |
| Region     | Shop                                    |
| USA/Canada | <http://www.robotshop.ca>               |
| UK         | <http://www.yerobot.com>                |
| China      | <http://www.dfrobot.com>                |
| Taiwan     | <http://www.aroboto.com/>               |
| Thailand   | <http://www.micro4you.com/>             |
| Australia  | <http://www.littlebirdelectronics.com/> |

如果你不能找到当地的商店，请联系service@dfrobot.com。

如果你有兴趣成为我们的分销商之一，请联络我们distributor@dfrobot.com。

|          |                    |                                    |
| -------- | ------------------ | ---------------------------------- |
| Revision | Date               | Comments                           |
| 1.0      | 20 August 2009     | First Release                      |
| 1.1      | 2nd September 2009 | Add LCD pin out Diagram            |
| 1.2      | 14th November 2009 | Modify Motor shield Pin allocation |
| 1.3      | 24th December 2009 | Modify Motor shield code           |
| 1.4      | 28th December 2009 | Add Input Shield Code              |
| 1.41     | 7th April 2010     | Add motor power supply information |
| 1.5      | 25th May 2010      | Add motor shield L298N             |

## 相关文档

  - [DFRduino Nano IO扩展板原理图](http://www.dfrobot.com/wiki/images/a/a0/Nano_IO_Expansion_SCH.png)



 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 [DFRduino Nano IO扩展板(SKU: DFR0012)](http://www.dfrobot.com.cn/index.php?route=product/product&filter_description=true&filter_sub_category=true&product_id=64)

[category: Product Manual](category__Product_Manual "wikilink") [category: DFR Series](category__DFR_Series "wikilink") [category: Shields](category__Shields "wikilink")