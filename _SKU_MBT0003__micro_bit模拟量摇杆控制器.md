[thumb]( "wikilink") 


## 简介

这是一个基于micro:bit主板，体积小巧，易于操控的模拟量摇杆单手控制器。
 目前，它可能是micro:bit机器人小车的最佳拍档了。模拟量的摇杆控制，可直接控制小车的方向和速度。引出的A、B大按键，可灵活的控制小车的功能。
 还记得switch手柄的HD振动功能吗？本手柄的板载的振动电机也支撑振动强度的调节，达到HD振动的效果。
 本控制器还板载了2477纽扣电池座，可直接使用CR2477大容量纽扣电池或者LIR2477大容量纽扣锂电池。你可以随时更换你的电池，并且，纽扣充电锂电池比塑料包锂电池的安全性和通用性强很多很多。而且价格便宜，规格标准，购买方便。
 它不仅有以上特点！作为手持控制器，不伤手是必须的！我们精心设计的上下亚克力保护盖。精美的丝印图案，绝佳的保护和手感，都是这个控制器的重要特点。 


## 产品参数及配置

  - 供电电压：3.0\~3.6V
  - 板载按键：扩展A,B按键
  - 亚克力板：底板和面板
  - 模拟量摇杆控制器×1
  - 振动电机×1
  - 蜂鸣器×1
  - 电源开关×1
  - 2477纽扣电池×1


引脚


  -   - P0 蜂鸣器
      - P1 X轴方向
      - P2 Y轴方向
      - P12 振动电机
      - P16 LED灯

## 功能说明

|                                                                |  |
| -------------------------------------------------------------- |  |
| 
![MBT0003功能示意图.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/MBT0003功能示意图.png "MBT0003功能示意图.png") |  |

|        |          |                          |
| ------ | -------- | ------------------------ |
| **标号** | **名称**   | **功能描述**                 |
| 1      | 电源开关     | 控制电源通断                   |
| 2      | USB      | 充电接口(5V)                 |
| 3      | MIC      | 麦克风(P2)                  |
| 4      | MIC开关    | 开关麦克风                    |
| 5      | 电池       | 纽扣电池CR2450或可充电锂电池LIR2450 |
| 6      | BUZZER   | 蜂鸣器(P0)                  |
| 7      | BUZZER开关 | 开关蜂鸣器                    |
| 8      | MOTOR开关  | 开关振动电机                   |
| 9      | MOTOR    | 振动电机(P1)                 |

micro：bit可穿戴扩展板引脚对应表




## makecode实例教程

  - 点击链接进入图像化编程：https://makecode.microbit.org/

### 读取摇杆X轴模拟量

|       |
| ----- |
| 程序效果： |

向左或者向右拨动摇杆后，可以在LED点阵屏上查看相应的模拟量。然后点亮LED灯
 点击链接查看图形化源程序：[读取摇杆X轴模拟量](https://makecode.microbit.org/_6VqDkuX7oRrR) ![读取摇杆X轴模拟量](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Microbit-读取摇杆模拟量.png "读取摇杆X轴模拟量")









 




 将P1脚改成P2脚，则是读取Y轴模拟量，

## 疑难解答

更多问题及有趣的应用，[请访问论坛](http://www.dfrobot.com.cn/community/forum.php)

## 更多

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")

[category: Product_Manual](category__Product_Manual "wikilink") [category: DFR_Series](category__DFR_Series "wikilink") [category: Sensors](category__Sensors "wikilink") [category:source](category_source "wikilink") [category:Diagram](category_Diagram "wikilink")