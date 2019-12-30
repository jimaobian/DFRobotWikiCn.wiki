![接触式液位传感器](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SEN0205.jpg "接触式液位传感器")

## 简介

新款接触式光电液位传感器是一款利用光学原理设计的接触式液位测控装置。光电液位传感器具有结构简单、定位精度高等特点。传感器没有机械部件，不需要额外调试，并且灵敏度高，耗电少，耐腐蚀，耐高压，抗高温，化学性质稳定。
 探头体积小巧，结构经凑，可以上置，下置，侧向，斜向多方位安装，检测溶液的溢出，干涸和水平液位情况。可用作提醒和报警功能。采用内置发射二极管和光敏晶体管，故使用寿命长。带电部件与被控液体完全隔离，无何安全隐患。配套的转接板通过把PH2.54接口转换为PH2.0接口，让液位传感器FS-IR02能更好的与Arduino相结合。

|                                            |
| ------------------------------------------ |
| 
**注意：**光电传感器有时会受环境光影响，请避免阳光直射，以免产生误判 |




## 产品参数

  - 型号： FS-IR02
  - 类型： 光电液位开关
  - 电源电压： 5 VDC
  - 输出电流： 12（mA）
  - 工作温度： -25\~105（℃）
  - 低电平输出： \<0.1V
  - 高电平输出： \>4.6V
  - 液位检测精度： ±0.5mm
  - 材质： PC
  - 测量范围： 不限
  - 寿命： 50,000 小时
  - 适用范围： 水位控制和保护的电器产品




## 引脚说明

![液位传感器Liquid Level Sensor-FS-IR02实物图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/FS-IR02实物图.jpg "液位传感器Liquid Level Sensor-FS-IR02实物图")

|

|        |        |             |
| ------ | ------ | ----------- |
| **标号** | **名称** | **功能描述**    |
| 1（红）   | GND    | 液位传感器电源负极   |
| 2（黄）   | GND    | 液位传感器电源负极   |
| 3（蓝）   | VCC    | 液位传感器电源正极   |
| 4（白）   | OUT    | 液位传感器液位信号输出 |

Liquid Level Sensor-FS-IR02引脚定义

|- |

![液位传感器Liquid Level Sensor-FS-IR02转接板](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Liquid_Level_Sensor-FS-IR02.jpg "液位传感器Liquid Level Sensor-FS-IR02转接板")

|

|        |        |             |
| ------ | ------ | ----------- |
| **标号** | **名称** | **功能描述**    |
| 左 1    | GND    | 液位传感器电源负极   |
| 左 2    | GND    | 液位传感器电源负极   |
| 左 3    | VCC    | 液位传感器电源正极   |
| 左 4    | IN     | 液位传感器液位信号输入 |
| 右 1    | OUT    | 液位信号输出      |
| 右 2    | VCC    | 电源正极        |
| 右 3    | GND    | 电源负极        |

Liquid Level Sensor-FS-IR02转接板引脚定义

|} 


## 使用教程

### 安装连接图

![SEN0205_Installation_1.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SEN0205_Installation_1.jpg "SEN0205_Installation_1.jpg") ![SEN0205_Installation_2.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SEN0205_Installation_2.jpg "SEN0205_Installation_2.jpg") ![SEN0205_Arduino_connection.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SEN0205_Arduino_connection.png "SEN0205_Arduino_connection.png")

### 样例代码

|

    /***************************************************
    * Liquid Level Sensor-FS-IR02
    * ****************************************************
    * This example is to get liquid level

    * @author jackli(Jack.li@dfrobot.com)
    * @version  V1.0
    * @date  2016-1-30

    * GNU Lesser General Public License.
    * See <http://www.gnu.org/licenses/> for details.
    * All above must be included in any redistribution
    * ****************************************************/
    int Liquid_level=0;
    void setup() {
     Serial.begin(9600);
     pinMode(5,INPUT);
    }

    void loop() {
    Liquid_level=digitalRead(5);
    Serial.print("Liquid_level= ");Serial.println(Liquid_level,DEC);
    delay(500);
    }

|}




### 结果

当检测到液位时，OUT脚输出高电平，否则输出低电平。




## 常见问题

还没有客户对此产品有任何问题，欢迎通过qq或者论坛联系我们！

|                                                                                        |
| -------------------------------------------------------------------------------------- |
| 
更多问题及有趣的应用，可以 [**访问论坛**](http://www.dfrobot.com.cn/community/forum.php) 进行查阅或发帖！ |




## 更多

[转接板原理图](http://www.dfrobot.com.cn/images/upload/File/SEN0205/20160512181913q9tpts.pdf)
 [元件布局图](http://www.dfrobot.com.cn/images/upload/File/SEN0205/20160512181923csakou.pdf)
 [SVG矢量图](http://www.dfrobot.com.cn/images/upload/File/SEN0205/2016051218195254lyr7.zip)




 ![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") [DFRobot商城购买链接](http://www.dfrobot.com.cn/goods-1279.html)