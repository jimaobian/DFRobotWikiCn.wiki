![IIC to GPIO 扩展板 V2.0](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0013_V2.jpg "IIC to GPIO 扩展板 V2.0")

## 概述

在使用Arduino做机器人或互动媒体时,有没有发现数字IO口不够用？现在IIC转I/O模块帮你解决问题,Arduino 只需要2根数据线(SCL-Analog PIN5,SDA-Analog PIN4)即可和IIC转I/O模块通讯,将转换出16路数字IO口,可读可写。可同时并联8个模块,每个模块可以设置不同I2C地址,以便您根据项目的数字口需要串联多个模块进行数据采集和控制。

## 技术规格

  - 模块电源：+5V
  - 扩展16个数字IO口自带内部上拉
  - 可设置8个地址（地址范围0x20～0x27）
  - 可同时并联8个模块（IIC总线需加上拉）
  - 模块尺寸：56x53mm

## 总览

![IIC to GPIO 扩展板 V2.0](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0013_SVG.png "IIC to GPIO 扩展板 V2.0")

**插上** = **0** 
 **拔下** = **1**

|    |    |    |             |
| -- | -- | -- | ----------- |
| A2 | A1 | A0 | IIC Address |
| 0  | 0  | 0  | 0x20 (默认)   |
| 0  | 0  | 1  | 0x21        |
| 0  | 1  | 0  | 0x22        |
| 0  | 1  | 1  | 0x23        |
| 1  | 0  | 0  | 0x24        |
| 1  | 0  | 1  | 0x25        |
| 1  | 1  | 1  | 0x26        |
| 1  | 1  | 1  | 0x27        |




## 教程

### 准备

  - **硬件**
      - [DFRduino UNO](http://www.dfrobot.com.cn/goods-521.html) x1
      - IIC to GPIO 扩展板 V2.0 x1
      - [按钮模块](http://www.dfrobot.com.cn/goods-78.html)
      - [LED 模块](http://www.dfrobot.com.cn/goods-67.html)

<!-- end list -->

  - **软件**
      - Arduino IDE V1.6.5 [点击下载Arduino® IDE](https://www.arduino.cc/en/Main/Software)




### 连接图

![IIC to GPIO Shield V2.0](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0013_connection.png "IIC to GPIO Shield V2.0")




### 样例代码

这个环节，我们将使用nicoverduin写的Arduino 库
 [点击访问Github Library.](https://github.com/nicoverduin/PCA9555) [如何安装Arduino Library.](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=1854&page=1&extra=#pid6955)

```

#if defined(ARDUINO) && ARDUINO >= 100
#include "Arduino.h"
#else
#include "WProgram.h"
#endif

#include "clsPCA9555.h"
#include "Wire.h"


PCA9555 ioport(0x20);

void setup()
{
  ioport.pinMode(7, OUTPUT); //Set GPIOs pinMode LED
  ioport.pinMode(8, INPUT);  //Button
}

void loop()
{
  if (ioport.digitalRead(ED8) == LOW) {
    ioport.digitalWrite(7, LOW);                  //Turn off Led
  }

  if (ioport.digitalRead(ED8) == HIGH) {
    ioport.digitalWrite(7, HIGH);                 //Turn on Led
  }

}
```




## Arduino 库参数

### Library功能

  - **pinMode()** 与标准Arduino相当
  - **digitalRead()** 与标准Arduino相当
  - **digitalWrite()** 与标准Arduino相当

### 管脚映射

P0.0\~P0.7 对应 GPIO 0 \~ 7 or ED0 - ED7 
 P1.0\~P1.7 对应 GPIO 8 \~ 15 or ED8 - ED15


 


## 常见问题

还没有客户对此产品有任何问题，欢迎通过qq或者论坛联系我们！

|                                                                                        |
| -------------------------------------------------------------------------------------- |
| 
更多问题及有趣的应用，可以 [**访问论坛**](http://www.dfrobot.com.cn/community/forum.php) 进行查阅或发帖！ |




## 更多

[历史V1.0维库](http://wiki.dfrobot.com.cn/index.php?title=_SKU:DFR0013_IIC_TO_GPIO%E6%A8%A1%E5%9D%97) 
 [原理图 V2.0](http://www.dfrobot.com.cn/images/upload/File/DFR0013/20160321183651x3ihhc.pdf) 
 [Layout V2.0](http://www.dfrobot.com.cn/images/upload/File/DFR0013/201603211837079d9x6v.pdf) 
 [svg矢量图](http://www.dfrobot.com.cn/images/upload/File/DFR0013/20160321183804erv3k9.zip) 
 [PCA9555数据手册](http://www.dfrobot.com/image/data/DFR0013/PCA9555%20datasheet.pdf)


 ![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") \[Link DFRobot商城购买链接\]