![数字蜂鸣器模块(SKU: DFR0032)](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Digital_Buzzer_Module_DFR0032.jpg "数字蜂鸣器模块(SKU: DFR0032)")

## 简介

通过Arduino或者其他控制器就能轻松的控制蜂鸣器发出声音甚至MID音乐。 该模块与Arduino其他传感器结合使用，能够实现酷炫的声光互动作品。

## 产品参数

  - 类型：数字信号
  - 电压：+5V DC
  - 接口模式：PH2.0-3
  - 平面尺寸：30x20mm
  - 高电平控制发声，低电平停止发声

## 应用

  - 报警器

## 引脚定义

  - 输入
  - 电源(VCC)
  - 地(GND)

![数字输入模块](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Digital_Buzzer_Module.png "数字输入模块")

## 使用教程

### 连接示意图

![数字模块连接示意图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Digital_Buzzer_Module_Connection_Diagram_new.png "数字模块连接示意图")

### 示例代码

    int buzzPin =  3;    //Connect Buzzer on Digital Pin3

    void setup()

    {
      pinMode(buzzPin, OUTPUT);
    }

    void loop()
    {
      digitalWrite(buzzPin, HIGH);
      delay(1);
      digitalWrite(buzzPin, LOW);
      delay(1);
    }

## 疑难解答

更多问题及有趣的应用，请访问[论坛](http://www.dfrobot.com.cn/community/forum.php)

## 更多

![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") [DFRobot商城购买链接](http://www.dfrobot.com.cn/goods.php?id=86)

[category: Product Manual](category__Product_Manual "wikilink") [category: DFR Series](category__DFR_Series "wikilink") [category: Sensors](category__Sensors "wikilink") [category:source](category_source "wikilink") [category:Diagram](category_Diagram "wikilink")