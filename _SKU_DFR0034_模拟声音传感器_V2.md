![Analog Sound Sensor(SKU: DFR0034)](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0034_Pic.JPG "Analog Sound Sensor(SKU: DFR0034)")

## 简介

MIC声音传感器是一款基于麦克风为声音检测的传感器，可用来对周围环境中的声音强度进行检测，具有300倍的放大器，输出模拟信号能使用3.3V和5V为基准AD采集，可以用来实现根据声音大小进行互动的效果、制作声控机器人、声控开关、声控报警等。

## 产品参数

  - 工作电压：5V

<!-- end list -->

  - 工作电流：\<10mA

<!-- end list -->

  - 最长相应时间：220ms

## 引脚说明

![DFR0034_pingoutnew.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0034_pingoutnew.jpg "DFR0034_pingoutnew.jpg")

  - 蓝色：模拟信号输出
  - 红色：电源正
  - 灰色：电源地

## 使用教程

### 连线图

将模拟传感器连接线连接到Arduino的传感器扩展板上A0口，如下图：

![Analog Sound Sensor Diagram](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0034_CONNECT.png "Analog Sound Sensor Diagram")

### 样例代码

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

### 结果

打开串口监视窗，波特率选择9600，即可得到类似以下结果。 ![Result_DFR0034.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Result_DFR0034.png "Result_DFR0034.png")

### Mind+(基于Scratch3.0)图形化编程

1、下载及安装软件。下载地址：http://www.mindplus.cc 详细教程：[Mind+基础wiki教程-软件下载安装](Mind+基础wiki教程-软件下载安装 "wikilink")
 2、切换到“上传模式”。 详细教程：[Mind+基础wiki教程-上传模式编程流程](Mind+基础wiki教程-上传模式编程流程 "wikilink")
 3、“扩展”中选择“主控板”中的“Arduino Uno”。 详细教程：[Mind+基础wiki教程-加载扩展库流程](Mind+基础wiki教程-加载扩展库流程 "wikilink")
 4、进行编程，程序如下图：
 5、菜单“连接设备”，“上传到设备”
 6、程序上传完毕后，打开串口即可看到数据输出。详细教程：[Mind+基础wiki教程-串口打印](Mind+基础wiki教程-串口打印 "wikilink")

 ![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/mind+dfr0026.png)




## 疑难解答

Q:声音传感器的值怎么转换到分贝值?
 A:不能直接转成分贝数值，中间的信号处理会非常的复杂，增益自动调节、频率计权、积分电路、时间计权，这些是需要硬件电路来实现的，因此不能单靠单片机的程序来实现。
 推荐直接使用现成的[**分贝计模块**](http://www.dfrobot.com.cn/goods-1538.html)，简单易用。[点此查看教程](http://wiki.dfrobot.com.cn/index.php?title=_SKU:SEN0232_%E6%A8%A1%E6%8B%9F%E5%88%86%E8%B4%9D%E8%AE%A1)

 [声音传感器灵敏度怎么样？](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=10054&highlight=%E5%A3%B0%E9%9F%B3%E4%BC%A0%E6%84%9F%E5%99%A8)

 [Arduino下载安装](https://www.arduino.cc/en/Main/Software)



  - 更多问题及有趣的应用，请访问[论坛](http://www.dfrobot.com.cn/community/forum.php)

## 更多

  - 老版本使用教程


[模拟声音传感器 V1](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0034_%E6%A8%A1%E6%8B%9F%E5%A3%B0%E9%9F%B3%E4%BC%A0%E6%84%9F%E5%99%A8) 

 ![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") [模拟声音传感器 (SKU: DFR0034)](http://www.dfrobot.com.cn/goods-85.html) 

