[单导联心电检测传感器](File_ "wikilink")

\==简介= 手势识别及触摸传感器是一种集成了手势识别功能和触摸识别功能的传感器模块。以TTL接口，采用串口协议帧格式方式进行数据接收和指令发送。手势识别功能的最大有效距离为30CM.其中，能够识别向右、向左、向后、向前、下压、上拉及上拉下压后手松开共7种手势，以及5路的触摸信号，模块的工作电流为56.3mA，睡眠电流为40uA.

总部位于欧洲的ams是全球领先的智能传感器，如红外发光二极管，结合集成控制电路。该公司制作了一篇实用的、解释性的技术文章，旨在帮助设计师解决可穿戴设备市场的问题。这篇文章解释说，通常情况下，当用户的手通过led灯时，通过分析反射到光电二极管上的红外线，就能识别出一个手势。

　　然而，这种设计是有挑战性的。通常，可穿戴设备将暴露于环境光(如阳光)，这可能包括一些IR亮度。此外，传感器表面的光圈可能会被诸如汗水、灰尘或灰尘等污染物所遮蔽。非常敏感的光电二极管需要在环境光(这是该应用的背景噪音)和发光二极管反射的红外光线之间进行可靠的区分。因此，还需要先进的模拟半导体技术。

　　通常，在操作中，一个手势识别系统会经常醒来扫描手势。为了尽量减少电池的使用，降低电源和睡眠模式以及低功率的唤醒程序是必要的，并且最优的，不需要使用红外发光二极管的操作。

　　在适当的硬件条件下，下一步是生成手势控制应用软件来解释红外光线的原始测量。该软件需要计算用户手部运动的速度和方向，计算手离设备的距离，区分红外发光二极管反射的环境光和光线，然后对动作进行解释，以识别不同的手势。根据ams的说法，系统的质量，即它识别手势的能力是快速和可预测的，它依赖于应用软件和传感器硬件。

球手势识别市场预计将超过127亿美元。需要简单直观的界面来控制在手持设备和可穿戴设备上不断增加的功能，比如智能手机、健康监视器和健身设备。便携式和可穿戴设备传感器技术的显著改进也推动了对新的人机界面的探索。进一步的增长将来自于创新的领域，包括3D视觉，眼球追踪和机器控制。

　　用数学算法来解释，手势识别和感知使今天更有创造性，更自然，更直观的方法与电子设备进行通信。例如，在可穿戴设备中，手势感应消除了设计按钮的需要。这项技术可以用来让人们用全身的动作、手势和/或面部表情来表达有意义的指令。

　　用于可穿戴设备的传感器和控制电路等部件需要很硬，体积小，使用很少的电力，以节省电池寿命。最近，设计的准确性、速度和简洁性提高了质量水平，使可穿戴设备成为更广泛的医疗应用的一个日益可行的解决方案。第一代消费者可穿戴设备，如智能手表和健身监视器，因其新奇的价值而获得成功，但现在这些设备正受益于更准确、更可靠的传感器。因此，手势识别被视为下一代产品的区分者。




|                                                                 |                                                                    |
| --------------------------------------------------------------- | ------------------------------------------------------------------ |
| ![warning_yellow.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Warning_yellow.png "warning_yellow.png") | 
注意：1.由于模块的工作原理的缘故，在强光直射下使用时可能会有异常情况发生；2.模块断电后会自动初始化，之前的设置无效。 |




## 参数规格

  - 供电电压：3.3V - 6V (推荐：5V)
  - 输出电压：0 - 3.3V
  - 工作电流：约56.3mA
  - 睡眠电流：约40uA
  - 接口类型：TTL串口输出
  - 转接板尺寸：35mm \* 22mm
  - 接口类型：Gravity
  - 内部固件版本：Bin Checksum：0xB0CE




## 引脚说明

|                                          |  |
| ---------------------------------------- |  |
| 
![连线图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/HeartRateMonitor.png "连线图") |  |

|        |        |          |
| ------ | ------ | -------- |
| **标号** | **名称** | **功能描述** |
| 1      | GND    | 地        |
| 2      | VCC    | 电源       |
| 3      | Signal | 信号线      |
| 4      | 导联接线口  | 导联接线口    |
| 标号     | 名称     | 功能描述     |
| 1      | GND    | 地        |
| 2      | VCC    | 电源       |
| 3      | Signal | 信号线      |
| 4      | 导联接线口  | 导联接线口    |
| 3      | Signal | 信号线      |
| 4      | 导联接线口  | 导联接线口    |
| 3      | Signal | 信号线      |
| 4      | 导联接线口  | 导联接线口    |
| 3      | Signal | 信号线      |
| 4      | 导联接线口  | 导联接线口    |




## 使用教程




### 准备

  - **硬件**
      - Arduino UNO R3 x1
      - IO 传感器扩展板 V7.1 x1
      - Gesture\&Touch Sensor x1
      - PC电脑 x1
      - RGBLCD1602 x1
      - 杜邦线 若干
  - **软件**
      - Arduino IDE 版本1.6.6及以上




### 接线图

[连线图](File_ "wikilink")




### 样例代码 1

|

    /*!
    * @file  Gesture&Touch Sensor.ino
    * @brief HeartRateMonitor.ino  Sampling and ECG output
    *
    *  Real-time sampling and UART output
    *
    * @author shichao(1220328085@qq.com)
    * @version  V1.0
    * @date  2018-7-12
    */

    int val;
    int i;
    unsigned char sum[5]={0xAA,0x52,0x00,0x52,0x55};                                  //可根据功能需求并参考指令文档，写下需要的指令�
    void setup() {
      // Open serial communications and wait for port to open:
      Serial.begin(9600);
      while (!Serial) {
        ; // wait for serial port to connect. Needed for native USB port only
      }
      Serial.println("Gesture & Touch Sensor");
      Serial1.begin(9600);
    }

    void loop() {
    /*---------读传感器数据-----------*/
     if ( Serial1.available()) {
     Serial.print( Serial1.read(),HEX);
     }

    if (Serial.available()) {
      val =Serial.read();
      Serial.println(val,HEX);
       Serial1.write(val);
      delay(1);
     }
    /*---------数据包指令发送---------*/
    /*for(i=0;i<5;i++){
      Serial.println(sum[i],HEX);
      Serial1.write(sum[i]);
      delay(1);
      }
    */
    }

|}




### 使用方式




### 返回结果

|

    /*!
     * @file heart_test.ino
     * @copyright   [DFRobot](http://www.dfrobot.com), 2016
     * @copyright   GNU Lesser General Public License
     * @author [jianghao](hao.jiang@dfrobot.com)
     * @version  V1.0
     * @date  20160-07-8
     */

    /*!
     * @brief Library for DFRobot's IR Position RAW_DATA
     * @author [jianghao](hao.jiang@dfrobot.com)
     */
    #include <SoftwareSerial.h>
    SoftwareSerial mySerial(10, 11); // RX, TX
    int val;
    int i;
    unsigned char sum[5]={0xAA,0x52,0x00,0x52,0x55};
    void setup() {
      // Open serial communications and wait for port to open:
      Serial.begin(9600);
      while (!Serial) {
        ; // wait for serial port to connect. Needed for native USB port only
      }
      Serial.println("Gesture & Touch Sensor");
      mySerial.begin(9600);
    }

    void loop() {
      /*读传感器数据*/
     if (mySerial.available()) {
     Serial.print(mySerial.read(),HEX);
     }

    if (Serial.available()) {
      val =Serial.read();
      Serial.println(val,HEX);
      mySerial.write(val);
      delay(1);
    }
    /*数组发送*/
    /*for(i=0;i<5;i++)
    {
      Serial.println(sum[i],HEX);
      mySerial.write(sum[i]);
      delay(1);
    }
    */
    }


    /******************************************************************************
      Copyright (C) <2016>  <jianghao>
      This program is free software: you can redistribute it and/or modify
      it under the terms of the GNU General Public License as published by
      the Free Software Foundation, either version 3 of the License, or
      (at your option) any later version.
      This program is distributed in the hope that it will be useful,
      but WITHOUT ANY WARRANTY; without even the implied warranty of
      MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
      GNU General Public License for more details.
      You should have received a copy of the GNU General Public License
      along with this program.  If not, see <http://www.gnu.org/licenses/>.
      Contact: hao.jiang@dfrobot.com
     ******************************************************************************/

|}




### 结果 2

|} 


## 常见问题

还没有客户对此产品有任何问题，欢迎通过qq或者论坛联系我们！

|                                                                                        |
| -------------------------------------------------------------------------------------- |
| 
更多问题及有趣的应用，可以 [**访问论坛**](http://www.dfrobot.com.cn/community/forum.php) 进行查阅或发帖！ |




## 更多

  - [原理图](http://www.dfrobot.com.cn/images/upload/File/SEN0213/20160809141444w0mpf4.pdf)
  - [AD8232 datasheet](http://www.dfrobot.com.cn/images/upload/File/SEN0213/20160809141432h594be.pdf)


 ![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") [DFRobot商城购买链接](http://www.dfrobot.com.cn/goods-1315.html)