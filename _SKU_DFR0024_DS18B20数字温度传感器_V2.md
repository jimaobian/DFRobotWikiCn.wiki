![DFRobot DS18B20数字温度传感器](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/18B20_sensor_V2_front.jpg "DFRobot DS18B20数字温度传感器")

## 概述

基于DS18B20的数字温度传感器，可以用来对环境温度进行定量的检测。DS18B20数字温度传感器是美国DALLAS公司生产的一总线数字温度传感器。其测温范围 －55℃～＋125℃，固有测温分辨率0.5℃，支持多点组网功能，多个DS18B20可以并联在唯一的三线上，实现多点测温，测量结果以9\~12位数字量方式串行传送。
 DS18B20数字温度传感器与Arduino专用传感器扩展板结合使用，可以非常容易地实现与环境温度感知相关的互动效果。


## 性能描述

  - 类型：数字模块（一总线接口）
  - 可用于检测周围空气温度
  - 温度测量范围：－55℃～＋125℃
  - 测量精度：±0.5 °C（-10 °C至+85 °C范围内）
  - 9位～12位A/D转换精度
  - 分辨率：0.5℃
  - 供电电压：3.3V或5V

## 引脚定义

传感器引脚的定义是

1.  输出信号
2.  电源(VCC)
3.  地(GND)

![数字传感器的引脚定义](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/LM35_Linear_Temperature_Sensor.png "数字传感器的引脚定义")

## 连接示意图

![DS18B20传感器连接图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/18B20_Sensor_connection_v2.png "DS18B20传感器连接图")

## Arduino 实例代码

[代码及库下载](http://www.dfrobot.com.cn/images/upload/File/20140127172214qybqzw.zip)

    #include <OneWire.h>

    int DS18S20_Pin = 2; //DS18S20 Signal pin on digital 2

    //Temperature chip i/o
    OneWire ds(DS18S20_Pin);  // on digital pin 2

    void setup(void) {
      Serial.begin(9600);
    }

    void loop(void) {
      float temperature = getTemp();
      Serial.println(temperature);

      delay(100); //just here to slow down the output so it is easier to read

    }


    float getTemp(){
      //returns the temperature from one DS18S20 in DEG Celsius

      byte data[12];
      byte addr[8];

      if ( !ds.search(addr)) {
          //no more sensors on chain, reset search
          ds.reset_search();
          return -1000;
      }

      if ( OneWire::crc8( addr, 7) != addr[7]) {
          Serial.println("CRC is not valid!");
          return -1000;
      }

      if ( addr[0] != 0x10 && addr[0] != 0x28) {
          Serial.print("Device is not recognized");
          return -1000;
      }

      ds.reset();
      ds.select(addr);
      ds.write(0x44,1); // start conversion, with parasite power on at the end

      byte present = ds.reset();
      ds.select(addr);
      ds.write(0xBE); // Read Scratchpad


      for (int i = 0; i < 9; i++) { // we need 9 bytes
        data[i] = ds.read();
      }

      ds.reset_search();

      byte MSB = data[1];
      byte LSB = data[0];

      float tempRead = ((MSB << 8) | LSB); //using two's compliment
      float TemperatureSum = tempRead / 16;

      return TemperatureSum;

    }

## Mind+(基于Scratch3.0)图形化编程

1、下载及安装软件。下载地址：http://www.mindplus.cc 详细教程：[Mind+基础wiki教程-软件下载安装](Mind+基础wiki教程-软件下载安装 "wikilink")
 2、切换到“上传模式”。 详细教程：[Mind+基础wiki教程-上传模式编程流程](Mind+基础wiki教程-上传模式编程流程 "wikilink")
 3、“扩展”中选择“主控板”中的“Arduino Uno”，“传感器”中加载“DS18B20温度传感器”。 详细教程：[Mind+基础wiki教程-加载扩展库流程](Mind+基础wiki教程-加载扩展库流程 "wikilink")
 4、进行编程，程序如下图：
 5、菜单“连接设备”，“上传到设备”
 6、程序上传完毕后，打开串口即可看到数据输出。详细教程：[Mind+基础wiki教程-串口打印](Mind+基础wiki教程-串口打印 "wikilink")

 ![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Mind+skudfr0024.png)

### 结果

打开串口监视器，将波特率调整到9600，读取传感器测得的温度值。



 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 [DS18B20温度传感器(SKU:DFR0024)](http://www.dfrobot.com.cn/index.php?route=product/product&product_id=74)

[category: Product_Manual](category__Product_Manual "wikilink") [category: DFR_Series](category__DFR_Series "wikilink") [category: Sensors](category__Sensors "wikilink") [category:source](category_source "wikilink") [category:Diagram](category_Diagram "wikilink")