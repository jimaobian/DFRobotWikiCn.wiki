![红外CO2传感器](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SEN0220.png "红外CO2传感器")

## 简介

DFRobot最新推出高精度大量程红外二氧化碳传感器，有效量程可达0\~50000ppm。该款传感器是一个通用型、小型传感器，利用非色散红外（[NDIR技术](https://en.wikipedia.org/wiki/Nondispersive_infrared_sensor)）原理对空气中存在的CO2 进行探测，具有很好的选择性，无氧气依赖性，使用寿命长达5年。并且内置温度补偿，使用串口，就可读取当前CO2气体浓度，使用非常简单，兼容各类单片机和传感器。
 该红外传感器是将成熟的红外吸收气体检测技术制作出的高性能传感器。具有抗水汽干扰，不中毒，寿命长等特点，可以长时间放在空气中使用，避免了中毒后长时间的加热。可广泛应用于智能农业，暖通制冷与室内空气质量监控，工业过程及安全防护监控，农业及畜牧业生产过程监控等。



## 特性

  - 气室采用镀金处理，防水防腐蚀
  - 高灵敏度、低功耗
  - 优异的稳定性
  - 温度补偿，卓越的线性输出
  - 使用寿命长
  - 抗水汽干扰、不中毒
  - 兼容3.3V和5V主控器（注意：使用3.3V设备时，仍然可以5V供电）




## 产品参数

  - 检测气体： 二氧化碳
  - 工作电压： 4.5～5.5V DC
  - 平均电流： \< 85 mA
  - 输出信号： UART/PWM/Analog输出(后面两个接口未引出)
  - 测量范围： 0\~50000ppm
  - 精度：±(50ppm+5%读数)
  - 预热时间： 3min
  - 响应时间： T 90 \< 30s
  - 工作温度： 0～50℃
  - 工作湿度： 0～95%RH （无凝结）
  - 寿 命： \>5 年
  - 电路板尺寸：21mm\*27.11mm
  - 重量：42g




## 引脚说明

|                                        |  |
| -------------------------------------- |  |
| 
:![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SEN0220__V1.0_引脚图new.jpg) |  |

|        |        |          |
| ------ | ------ | -------- |
| **标号** | **名称** | **功能描述** |
| 1      | RX     | 串口RX     |
| 2      | TX     | 串口TX     |
| 3      | GND    | 地        |
| 4      | VCC    | 电源       |
| 5      | 探测器连线  | 探测器连线    |
|        |        |          |

表名




## 使用教程

将程序下载到UNO，打开串口监视器查看CO2浓度。

    注意：预热时间输出的CO2浓度值会逐渐趋于稳定，预热3分钟内的CO2浓度值请忽略。




### 准备

  - **硬件**
      - [DFRuino UNO R3](http://www.dfrobot.com.cn/goods-521.html) x1
      - SEN0220 二氧化碳传感器 x1
      - 杜邦线 若干
  - **软件**
      - Arduino IDE [点击下载Arduino IDE](https://www.arduino.cc/en/Main/Software)




### 接线图

![SEN0220 接线图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SEN0220__V1.0_连线图new.jpg "SEN0220 接线图") 


### 样例代码

|

```

/***************************************************
* Infrared CO2 Sensor 0-50000ppm(Wide Range)
* ****************************************************
* This example is used for detectting CO2 concentration.

* @author lg.gang(lg.gang@qq.com)
* @version  V1.0
* @date  2016-6-6

* GNU Lesser General Public License.
* See <http://www.gnu.org/licenses/> for details.
* All above must be included in any redistribution
* ****************************************************/
#include <SoftwareSerial.h>
SoftwareSerial mySerial(10, 11); // RX, TX
unsigned char hexdata[9] = {0xFF,0x01,0x86,0x00,0x00,0x00,0x00,0x00,0x79}; //Read the gas density command /Don't change the order
void setup() {

  Serial.begin(9600);
  while (!Serial) {

  }
  mySerial.begin(9600);

}

void loop() {
   mySerial.write(hexdata,9);
   delay(500);

 for(int i=0,j=0;i<9;i++)
 {
  if (mySerial.available()>0)
  {
     long hi,lo,CO2;
     int ch=mySerial.read();

    if(i==2){     hi=ch;   }   //High concentration
    if(i==3){     lo=ch;   }   //Low concentration
    if(i==8) {
               CO2=hi*256+lo;  //CO2 concentration
      Serial.print("CO2 concentration: ");
      Serial.print(CO2);
      Serial.println("ppm");
               }

  }

 }

 }
```

|}




### 结果

打开串口监视器，预热约3分钟后，得到最终的数据。（测试环境为：室内常温）

**注意：红外散射传感器可能会存在数据漂移的现象，但总体精度还是处在可控界限内：±(50+5%读取数值)**




  -
    \[\[[File:Z16_CO2显示结果JPG.jpg|串口显示CO2浓度](File:Z16_CO2显示结果JPG.jpg%7C串口显示CO2浓度)
    \]\]

## 常见问题

还没有客户对此产品有任何问题，欢迎通过qq或者论坛联系我们！

|                                                                                        |
| -------------------------------------------------------------------------------------- |
| 
更多问题及有趣的应用，可以 [**访问论坛**](http://www.dfrobot.com.cn/community/forum.php) 进行查阅或发帖。 |




## 更多

  - [MH-Z16 CO2 Sensor Datasheet](http://www.dfrobot.com.cn/images/upload/File/SEN0220/20161208135115cptrmw.pdf)
  - [转接板原理图](http://www.dfrobot.com.cn/images/upload/File/SEN0220/20161212113018kddrao.pdf)


 ![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") [DFRobot商城购买链接](http://www.dfrobot.com.cn/goods.php?id=1360)