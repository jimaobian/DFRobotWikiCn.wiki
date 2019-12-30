![Analog Voltage Divider (SKU: DFR0051)](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0051_new.JPG "Analog Voltage Divider (SKU: DFR0051)")

## 概述

基于电阻分压原理的电压检测模块，配合Arduino传感器扩展板可以完成对电压电量大小的检测，可以监控互动媒体作品的电量或机器人供电的电量。电压检测模块能使输入的电压缩小5倍。由于Arduino模拟输入电压最大为5V，故电压检测模块的输入电压不能大于5Vx5=25V。Arduino的模拟分辨率最小为0.0049V，所以电压检测模块输入最小电压为0.0049Vx5=0.0245V。被测电源引线到蓝色接线柱上，正接VCC，负接GND。

## 技术规格

  - 工作电压：5V
  - 检测电压： DC最大+25V，最小+0.0245V
  - 尺寸：20X30mm
  - 重量：10g

## 链接示意图

![模拟传感器连接示意图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0051_Dia.png "模拟传感器连接示意图")

## 示例代码

    #define AREF 5.0
    #define VoltageSensorPin A0
    void setup()
    {
      Serial.begin(115200);
      pinMode(VoltageSensorPin,INPUT);
    }
    void loop()
    {
      float voltage;
      voltage = analogRead(VoltageSensorPin)/1024.0*(float)AREF*5.0;
      Serial.println(voltage,2);
      delay(500);
    }

## Mind+(基于Scratch3.0)图形化编程

1、下载及安装软件。下载地址：http://www.mindplus.cc 详细教程：[Mind+基础wiki教程-软件下载安装](Mind+基础wiki教程-软件下载安装 "wikilink")
 2、切换到“上传模式”。 详细教程：[Mind+基础wiki教程-上传模式编程流程](Mind+基础wiki教程-上传模式编程流程 "wikilink")
 3、“扩展”中选择“主控板”中的“Arduino Uno”，“传感器”中加载“模拟电压检测模块”。 详细教程：[Mind+基础wiki教程-加载扩展库流程](Mind+基础wiki教程-加载扩展库流程 "wikilink")
 4、进行编程，程序如下图：
 5、菜单“连接设备”，“上传到设备”
 6、程序上传完毕后，打开串口即可看到数据输出。详细教程：[Mind+基础wiki教程-串口打印](Mind+基础wiki教程-串口打印 "wikilink")

 ![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Mind+skudfr0051.png)

### 结果

打开串口监视器，将波特率调整到9600，可以在串口中看的被测电源的电压值。



 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 [模拟电压检测模块(SKU: DFR0051)](http://www.dfrobot.com.cn/goods-105.html)

[category: Product Manual](category__Product_Manual "wikilink") [category: DFR Series](category__DFR_Series "wikilink") [category: Modules](category__Modules "wikilink") [category: source](category__source "wikilink") [category: Diagram](category__Diagram "wikilink")

## 老版本使用教程

  - [模拟电压检测模块](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0051_%E6%A8%A1%E6%8B%9F%E7%94%B5%E5%8E%8B%E6%A3%80%E6%B5%8B%E6%A8%A1%E5%9D%97)