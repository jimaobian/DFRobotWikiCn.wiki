![继电器模块(Arduino兼容) (SKU: DFR0017)](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Relay_Module_For_Lego1.jpg "继电器模块(Arduino兼容) (SKU: DFR0017)")

## 概述

在使用Arduino或LEGO(乐高)做互动项目时，很多大电流或高电压的设备通常无法直接用Arduino或LEGO(乐高)的数字IO口进行控制（如电磁阀、电灯、电机等），此时可以考虑用继电器的方案解决。
 继电器模块（乐高兼容）采用优质大电流继电器，提供常开与常闭接线柱，最高可以接277V/10A的交流设备或28V/10A的直流设备，输出状态都由一个发光二极管表示，方便实际使用。
 固定设计上同时能够兼容Arduino扩展板和LEGO(乐高)积木的安装方式。

![兼容乐高积木玩具](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Relay_Module_For_Lego2.jpg "兼容乐高积木玩具")

## 技术规格

  - 类型：数字信号
  - 额定负载：10A 277V AC/10A 28V DC
  - 最大开关电压：250V AC/28V DC
  - 最大开关功率：2770VA 210W
  - 最大切换电流：15A
  - 触点动作时间：10ms以下
  - 触点状态：未通电时常开
  - 接口模式：PH2.0-3
  - 尺寸：32x40x20mm

## 引脚定义

继电器模块管脚定义：

1.  输入
2.  电源
3.  地

![数字输入模块](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DISensor_PD.jpg "数字输入模块")

## 连线图

![数字模块连线图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Connect_DFR0017.png "数字模块连线图")

## 示例代码

    //Arduino Sample Code
    //www.DFRobot.com
    //Last modified on 14th March 2012 by HJS
    //This code has been updated to work with the sample code provided in the Wiki

    int Relay = 3;

    void setup()
    {
      pinMode(13, OUTPUT);         //Set Pin13 as output
      digitalWrite(13, HIGH);     //Set Pin13 High
      pinMode(Relay, OUTPUT);     //Set Pin3 as output
    }
    void loop()
    {
              digitalWrite(Relay, HIGH);   //Turn off relay
              delay(2000);
              digitalWrite(Relay, LOW);    //Turn on relay
              delay(2000);
    }

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 [继电器模块(Arduino Compatible) (SKU: DFR0017)](http://www.dfrobot.com.cn/index.php?route=product/product&filter_description=true&filter_sub_category=true&product_id=164)

[category: Product Manual](category__Product_Manual "wikilink") [category: DFR Series](category__DFR_Series "wikilink") [category: Modules](category__Modules "wikilink")

[category: source](category__source "wikilink") [category: Diagram](category__Diagram "wikilink")