![Fan Module风扇模块](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Fan_module.jpg "Fan Module风扇模块")

## 概述

DFRobot Fan Module风扇模块采用优质N20电机和螺旋桨构成，主要用于搭建风车、DIY电风扇、制作灭火机器人等应用。

模块使用PH2.0接口，使用数字连接线可以很方便的连接到传感器扩展板上，风扇模块电流小、转速高，带小舵机盘安装孔使用灵活。

## 产品性能

  - 电机空载转速高达每分钟16000转。
  - 带螺旋桨可吹灭20cm远的蜡烛。
  - 适用于搭建风车、DIY电风扇、制作灭火机器人。

## 技术规格

  - 供电电压：5V
  - 空载电流：\<30mA
  - 带载电流：\<100mA
  - TTL电平驱动：高电平驱动

## 引脚定义

模块管脚定义：

1.  数字输入
2.  电源(VCC)
3.  地(GND)

## 连接示意图

![Fan Module风扇模块连接示意图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0332_Connection.png "Fan Module风扇模块连接示意图")

## 示例代码

    /* 让风扇全速转懂一秒，停止转动一秒，一直这样循环下去 */
    const int Fan =  3;      // the number of the fan pin

    void setup() {
      // initialize the Fan pin as an output:
      pinMode(Fan, OUTPUT);
    }

    void loop(){
        digitalWrite(Fan, HIGH);
        delay(1000);
        digitalWrite(Fan, LOW);
        delay(1000);
      }
    }



 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 \[ DFan Module风扇模块(SKU:DFR0332)\]

[category: Product Manual](category__Product_Manual "wikilink") [category: DFR Series](category__DFR_Series "wikilink") [category: Sensors](category__Sensors "wikilink") [category:source](category_source "wikilink") [category:Diagram](category_Diagram "wikilink")