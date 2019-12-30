![Analog Sound Sensor(SKU: DFR0034)](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/MIC_Sensor.jpg "Analog Sound Sensor(SKU: DFR0034)")

## 概 述

MIC声音传感器是一款基于麦克风为声音检测的传感器，可用来对周围环境中的声音强度进行检测，具有300倍的放大器，输出模拟信号能使用3.3V和5V为基准AD采集，可以用来实现根据声音大小进行互动的效果、制作声控机器人、声控开关、声控报警等。

## 性能描述

1．工作电压：5V。

2．工作电流：\<10mA。

3．最长相应时间：220ms。

4．具有输出大小调节。

## 引脚定义

![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/MIC_Sensor_1.jpg)

1脚：模拟信号输出

2脚：电源地

3脚：电源正

具有输出大小调节电位器，根据图示，Max方向输出最大，Min方向输出最小。

## Arduino连接示意图

使用模拟传感器连接线将模块连接到Arduino的传感器扩展板上，如下图：

![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/MIC_Sensor_2.jpg)

打开Arduino的程序编译环境，输入以下的代码：

## 测试代码

    void setup()
    {
       Serial.begin(9600); // 打开串口，设置波特率为9600 bps
    }
    void loop()
    {
       int val;
       val=analogRead(0);   //传感器接于模拟口0
       Serial.println(val,DEC);//从串口发送数据并换行
       delay(100);
    }

## Mind+(基于Scratch3.0)图形化编程

1、下载及安装软件。下载地址：http://www.mindplus.cc 详细教程：[Mind+基础wiki教程-软件下载安装](Mind+基础wiki教程-软件下载安装 "wikilink")
 2、切换到“上传模式”。 详细教程：[Mind+基础wiki教程-上传模式编程流程](Mind+基础wiki教程-上传模式编程流程 "wikilink")
 3、“扩展”中选择“主控板”中的“Arduino Uno”，“传感器”中加载“模拟声音传感器”。 详细教程：[Mind+基础wiki教程-加载扩展库流程](Mind+基础wiki教程-加载扩展库流程 "wikilink")
 4、进行编程，程序如下图：
 5、菜单“连接设备”，“上传到设备”
 6、程序上传完毕后，打开串口即可看到数据输出。详细教程：[Mind+基础wiki教程-串口打印](Mind+基础wiki教程-串口打印 "wikilink")

 ![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Mind+skudfr0034.png)

## 结果

打开串口，靠近模拟声音传感器发出声音，声音越大，串口中的数值跟着变大。

## 与51单片机的连接

![<File:MIC> Sensor_3.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/MIC_Sensor_3.jpg "File:MIC Sensor_3.jpg")

**注：使用带AD的51单片机就可以不用外接ADC。**



 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 [模拟声音传感器 (SKU: DFR0034)](http://www.dfrobot.com.cn/index.php?route=product/product&product_id=85) 

