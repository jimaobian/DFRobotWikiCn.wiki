![DFRobot数字贴片磁感应传感器](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Digital_magnetic_sensor_1.jpg "DFRobot数字贴片磁感应传感器")

## 概述

基于感磁材料的磁性传感器，可以用来对磁性材料（磁铁）的探测，探测范围可达3cm左右(探测范围和磁性强弱有关)，与Arduino专用传感器扩展板结合使用，可以制作与磁性材料（磁铁）相关的互动作品。

## 技术规格

  - 工作电压：+3.3/5V
  - 接口类型：数字
  - 输出信号：平时输出高电平，检测到磁性时输出低电平
  - 重量：5g

## 引脚定义

数字磁感应传感器模块管脚定义：

1.  信号输出
2.  电源(VCC)
3.  地(GND)

## 连接示意图

![数字模块连接示意图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0033_Diagram.png "数字模块连接示意图")

## 示例代码

    int ledPin = 13;                // choose the pin for the LED
    int inputPin = 2;               // choose the input pin
    int val = 0;                    // variable for reading the pin status
    void setup() {
      pinMode(ledPin, OUTPUT);      // declare LED as output
      pinMode(inputPin, INPUT);     // declare pushbutton as input
    }
    void loop(){
      val = digitalRead(inputPin);  // read input value
      if (val == HIGH) {            // check if the input is HIGH
        digitalWrite(ledPin, LOW);  // turn LED OFF
      } else {
        digitalWrite(ledPin, HIGH); // turn LED ON
      }
    }

## Mind+(基于Scratch3.0)图形化编程

1、下载及安装软件。下载地址：http://www.mindplus.cc 详细教程：[Mind+基础wiki教程-软件下载安装](Mind+基础wiki教程-软件下载安装 "wikilink")
 2、切换到“上传模式”。 详细教程：[Mind+基础wiki教程-上传模式编程流程](Mind+基础wiki教程-上传模式编程流程 "wikilink")
 3、“扩展”中选择“主控板”中的“Arduino Uno”。 详细教程：[Mind+基础wiki教程-加载扩展库流程](Mind+基础wiki教程-加载扩展库流程 "wikilink")
 4、进行编程，程序如下图：
 5、菜单“连接设备”，“上传到设备”



![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/dfr0033-mind+.png)






 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 [DFRobot数字贴片磁感应传感器(SKU:DFR0033)](http://www.dfrobot.com.cn/goods-84.html)

[category: Product Manual](category__Product_Manual "wikilink") [category: DFR Series](category__DFR_Series "wikilink") [category: Sensors](category__Sensors "wikilink") [category:source](category_source "wikilink") [category:Diagram](category_Diagram "wikilink")