
![数字LED发光模块 (SKU: DFR0021)](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0021.JPG "数字LED发光模块 (SKU: DFR0021)")

## 概述

LED发光模块，与Arduino专用传感器扩展板和环境光线传感器结合使用，可实现与光线相关的互动作品。 
之前我们为了防止LED从控制板上取得过大的电量，从而损害这个端口使用了低电平亮的方式来控制灯的亮灭。但这样不止导致了接线的繁琐，在使用上也产生了一定的混淆。**现在，我们推出了该模块的V2板**，这次我们不仅能直插扩展板，采用与一般模块一致高电平亮，低电平灭的工作模式。更保留了模块的保护功能。

## 技术规格

  - 外形尺寸:30mm,20mm
  - 电源要求:+3.3-5V
  - 类型:数字模式
  - 接口模式:pH2.0-3
  - 引脚定义：1--控制端 2--电源 3---地。
  - 控制方式：**高电平亮，低电平灭**。

## 连线图

![连线图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0021_V2_diagram.png "连线图")

## 样例代码

```
 ///Arduino Sample Code for DFR0021
///www.DFRobot.com
///Last modified on 26th February 2015

int led = 3;

void setup()
{
  pinMode(led, OUTPUT);     //Set Pin3 as output
}
void loop()
{
          digitalWrite(led, HIGH);   //Turn on led
          delay(2000);
          digitalWrite(led, LOW);    //Turn off led
          delay(2000);
}
```