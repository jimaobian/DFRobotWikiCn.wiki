![FIT0466.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/FIT0466.jpg "FIT0466.jpg")

## 简介

当你不再想让你的实时电池电量仅仅只是液晶显示屏上那跳动的数字，而是形象的电池的标志的时候，那么你就需要我们这个双色LED电量显示模块，它就能够很好的帮您显示实时电量，让人从远处就能对当前电池电量清晰明了。 


## 产品参数

  - 工作电压： 3.3V-5.5V
  - 8级亮度可调
  - 尺寸：42mm \* 24mm \* 8mm

## 引脚说明




|                                                                |
| -------------------------------------------------------------- |
| 
![FIT0466-LINE.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/FIT0466-LINE.png "FIT0466-LINE.png") |

|        |        |          |
| ------ | ------ | -------- |
| **标号** | **名称** | **功能描述** |
| 1      | CLK    | 时钟端      |
| 2      | DIO    | 数据端      |
| 3      | VCC    | 电源输入正    |
| 4      | GND    | 电源输入负    |




## 使用教程

本教程将介绍如何使用双色LED电量显示模块来表示电量。 


### 准备

  - **硬件**
      - UNO x1
      - LED电量显示模块 x1

<!-- end list -->

  - **软件**
      - Arduino IDE 版本1.6.8 [点击下载Arduino IDE](https://www.arduino.cc/en/Main/Software)
      - [点击下载LED电量显示库文件](https://raw.githubusercontent.com/nxcosa/Battery_Capacity_Indicator/master/FIT0466-Libraries.zip)。[如何安装库？](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=1854&page=1&extra=#pid6955)




### 接线图


 ![FIT0466-CONNET.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/FIT0466-CONNET.png "FIT0466-CONNET.png")




### 样例代码




[点击下载电量显示库文件](https://raw.githubusercontent.com/nxcosa/Battery_Capacity_Indicator/master/FIT0466-Libraries.zip)。[如何安装库？](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=1854&page=1&extra=#pid6955)

|

```

#include "TM1651.h"
#define CLK 3//pins definitions for TM1651 and can be changed to other ports
#define DIO 2
TM1651 batteryDisplay(CLK,DIO);
void setup()
{
  batteryDisplay.init();
  batteryDisplay.set(5);//0 ~ 7 mean to different brightness;
  batteryDisplay.frame(FRAME_ON);//light the frame of the battery display or FRAME_OFF to turn off the frame of the battery display
}
void loop()
{
  charging();
}

void charging()
{
  for(uint8_t level = 0; level < 6; level ++)
  {
    batteryDisplay.displayLevel(level);
    delay(500);
  }
}
```

|} 




### 结果




## 常见问题

还没有客户对此产品有任何问题，欢迎通过qq或者论坛联系我们！

|                                                                                        |
| -------------------------------------------------------------------------------------- |
| 
更多问题及有趣的应用，可以 [**访问论坛**](http://www.dfrobot.com.cn/community/forum.php) 进行查阅或发帖！ |




## 更多


 [Battery_Capacity_Indicator 电量显示模块GITHUB资料](https://github.com/nxcosa/Battery_Capacity_Indicator) 
 [原理图](https://raw.githubusercontent.com/nxcosa/Battery_Capacity_Indicator/master/Battery%20Display%20v1.0%20Schematic.pdf)


 
 ![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") [DFRobot商城购买链接](http://www.dfrobot.com.cn/goods-1305.html)