![Fan Module (SKU: DFR0332)](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Fan_module.jpg "Fan Module (SKU: DFR0332)")

## 概述

Fan module 是一个风扇模块，可以搭配其他小模块做一些有趣的应用，（风扇，散热，螺旋桨） 




## 技术规格

  - 工作电压：3\~6V
  - 工作温度：-20\~85℃
  - 空载负载：15000 rpm
  - 6V负载转速：500 rpm
  - 6V电流：40mA
  - 6V堵转电流：360mA
  - 6V力矩：0.111kg/cm
  - 接口方式: PWM
  - 尺寸：36\*27\*13 mm
  - 重量：22g




## 连接示意图

![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0332_Connection.png)

## 示例代码

    //Arduino Sample Code for Fan Module
    //www.DFRobot.com
    //Version 1.0

    #define Fan 3 //定义风扇接口 PWM管脚

    void setup()
    {
      pinMode(Fan,OUTPUT);//设置接口为输出接口
      Serial.begin(9600);//连接到串行端口，波特率为9600
    }
    void loop()
    {
      int value;
      for(value = 0 ; value <= 255; value+=5)
      {
        analogWrite(Fan, value);   //PWM调速
        Serial.println(value);     //输出PWM值
        delay(30);
      }
    }

## Mind+(基于Scratch3.0)图形化编程

1、下载及安装软件。下载地址：http://www.mindplus.cc 详细教程：[Mind+基础wiki教程-软件下载安装](Mind+基础wiki教程-软件下载安装 "wikilink")
 2、切换到“上传模式”。 详细教程：[Mind+基础wiki教程-上传模式编程流程](Mind+基础wiki教程-上传模式编程流程 "wikilink")
 3、“扩展”中选择“主控板”中的“Arduino Uno”。 详细教程：[Mind+基础wiki教程-加载扩展库流程](Mind+基础wiki教程-加载扩展库流程 "wikilink")
 4、进行编程，程序如下图：
 5、菜单“连接设备”，“上传到设备”


![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/mind+DFR0439.png)




## 结果

风扇速度不停变化，先加快，然后最高速的时候开始减慢 

 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 [Fan module(SKU: DFR0332)](http://www.dfrobot.com.cn/goods-1075.html)

[category: Product_Manual](category__Product_Manual "wikilink") [category: DFR_Series](category__DFR_Series "wikilink") [category: Sensors](category__Sensors "wikilink") [category:source](category_source "wikilink") [category:Diagram](category_Diagram "wikilink")