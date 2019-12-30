![DHT11 Temperature and Humidity Sensor](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Temperature_and_Humidity_Sensor.jpg "DHT11 Temperature and Humidity Sensor")

## 简介

DHT11数字温湿度传感器是一款含有已校准数字信号输出的温湿度复合传感器。它应用专用的数字模块采集技术和温湿度传感技术，确保产品具有极高的可靠性与卓越的长期稳定性。传感器包括一个电阻式感湿元件和一个NTC测温元件，并与一个高性能8位单片机相连接。因此该产品具有品质卓越、超快响应、抗干扰能力强、性价比极高等优点。

传感器通过3P数字线直插Arduino。单线制串行接口，使系统集成变得简易快捷。再配合我们提供的代码，你可以快速搭建。超小的体积、极低的功耗，信号传输距离可达20米以上，使其成为各类应用甚至最为苛刻的应用场合的最佳选则。产品为3脚PH2.0封装，连接方便。




## 产品参数

  - 供电电压：+5V
  - 接口类型：数字
  - 温度范围：0-50℃ 误差±2℃
  - 湿度范围：20-90%RH 误差±5%RH

## 使用教程

### 连接图

![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0067_diagram.png)

### 样例代码

在编译和上传样例程序前，还请通过该链接[下载样例程序和库文件](http://www.dfrobot.com.cn//images/upload/File/201709141149593byvtx.zip)，并安装到Arduino IDE下的libraries对应文件夹下。

    /*
      # 描述：
      # 以下这段代码可检测当下环境的湿度及温度
    */

    //
    //   FILE:  dht11_test1.pde
    // PURPOSE: DHT11 library test sketch for Arduino
    //
    #include <dht11.h>
    dht11 DHT;
    #define DHT11_PIN 4

    void setup(){
      Serial.begin(9600);
      Serial.println("DHT TEST PROGRAM ");
      Serial.print("LIBRARY VERSION: ");
      Serial.println(DHT11LIB_VERSION);
      Serial.println();
      Serial.println("Type,\tstatus,\tHumidity (%),\tTemperature (C)");
    }

    void loop(){
      int chk;
      Serial.print("DHT11, \t");
      chk = DHT.read(DHT11_PIN);    // READ DATA
      switch (chk){
        case DHTLIB_OK:
                    Serial.print("OK,\t");
                    break;
        case DHTLIB_ERROR_CHECKSUM:
                    Serial.print("Checksum error,\t");
                    break;
        case DHTLIB_ERROR_TIMEOUT:
                    Serial.print("Time out error,\t");
                    break;
        default:
                    Serial.print("Unknown error,\t");
                    break;
      }
     // DISPLAT DATA
      Serial.print(DHT.humidity,1);
      Serial.print(",\t");
      Serial.println(DHT.temperature,1);

      delay(2000);
    }

### Mind+(基于Scratch3.0)图形化编程

1、下载及安装软件。下载地址：http://www.mindplus.cc 详细教程：[Mind+基础wiki教程-软件下载安装](Mind+基础wiki教程-软件下载安装 "wikilink")
 2、切换到“上传模式”。 详细教程：[Mind+基础wiki教程-上传模式编程流程](Mind+基础wiki教程-上传模式编程流程 "wikilink")
 3、“扩展”中选择“主控板”中的“Arduino Uno”，“传感器”中选择“DHT11/22温湿度传感器”。 详细教程：[Mind+基础wiki教程-加载扩展库流程](Mind+基础wiki教程-加载扩展库流程 "wikilink")
 4、进行编程，程序如下图：
 5、菜单“连接设备”，“上传到设备”
 6、程序上传完毕后，打开串口即可看到数据输出。详细教程：[Mind+基础wiki教程-串口打印](Mind+基础wiki教程-串口打印 "wikilink")

 ![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/mind+dfr0067.png)




## 疑难解答

更多问题及有趣的应用，请访问[论坛](http://www.dfrobot.com.cn/community/forum.php)

## 更多

[DHT库](http://www.dfrobot.com.cn//images/upload/File/201709141149593byvtx.zip) 
 [DTH库的来源链接](http://playground.arduino.cc/Main/DHTLib)
 老版本 [DHT11数字温湿度传感器 V1](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0067_DHT11%E6%95%B0%E5%AD%97%E6%B8%A9%E6%B9%BF%E5%BA%A6%E4%BC%A0%E6%84%9F%E5%99%A8)

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 [DFRobot商城购买链接](http://www.dfrobot.com.cn/goods-109.html) 

