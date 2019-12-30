![SEN0209 柔性压电震动传感器](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SEN0209.jpg "SEN0209 柔性压电震动传感器")

## 简介

DFRobot柔性压电震动传感器由一片柔性压电薄膜和一块转接板组成，能够有效检测物体受到的震动和冲击，还可以感知人体的触动。
 压电薄膜内包括一层28μm厚的压电PVDF聚合物膜，铺有丝网印刷的Ag墨水电极。当压电薄膜受到外界的作用力时，会产生机械性位移，从而产生一股非常小的高压交流电（约±90V），足以触发MOSFET/CMOS开关。因此，此类传感器也被经常作为柔性开关使用，特别适用于那些空间有限，但又对震动检测有一定的检测要求的应用中。
 模块采用通用Gravity 3Pin 接口，方便接插，即插即用，拥有数字/模拟两档输出，适用于各类不同的应用。传感器不仅可以检测强烈的冲击，也可以检测细微的震动，板载一个灵敏度调节开关，可根据需求，调解输出阈值。模块拥有宽广的频率范围，在0.001HZ\~1000MHZ的范围内都有很好的表现。


## 产品参数

  - 工作电压：5V
  - 接口类型：Gravity PH2.0 3Pin 接口
  - 工作温度：0°C to 85°C
  - 存储温度：-40°C to 85°C
  - 尺寸：27mm \* 22mm
  - 重量：10 g




## 引脚说明

|                                                          |  |
| -------------------------------------------------------- |  |
| 
![压电振动传感器引脚图.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/压电振动传感器引脚图.png "压电振动传感器引脚图.png") |  |

|        |        |          |
| ------ | ------ | -------- |
| **标号** | **名称** | **功能描述** |
| 1      | GND    | 地        |
| 2      | VCC    | 电源       |
| 3      | Signal | 信号       |

接口




## 使用教程

使用传感器检测外部震动。用手接触传感器使之振动，观察串口数据和主板上“L” LED。

    注：灵敏度电位器越朝max方向调节（阈值越大），传感器需要振动的越厉害才能触发LED灯亮。




### 准备

  - **硬件**
      - DFRduino UNO x1
      - 薄膜式压电震动传感器 x1
      - 杜邦线 若干

<!-- end list -->

  - **软件**
      - Arduino IDE




### 接线图

![压电振动传感器连线图.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/压电振动传感器连线图.png "压电振动传感器连线图.png")

    注：把压电传感器主板上的开关拨到 “D” 档（数字档）




### 样例代码

|

    /***************************************************
    * Piezo Vibration Sensor
    * ****************************************************
    * This example The sensors detect vibration

    * @author linfeng(490289303@qq.com)
    * @version  V1.0
    * @date  2016-2-26

    * GNU Lesser General Public License.
    * See <http://www.gnu.org/licenses/> for details.
    * All above must be included in any redistribution
    * ****************************************************/
    #define sensorPin A1
    #define ledPin 13
    void setup() {
      Serial.begin(115200);
      pinMode(ledPin,OUTPUT);
    }

    void loop() {
      int x=analogRead(sensorPin);
      Serial.println(x);
      if(x>500)digitalWrite(13,HIGH);
      else digitalWrite(13,LOW);
      delay(50);
    }

|} 


### 结果

![测试效果图.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/测试效果图.png "测试效果图.png")

用手接触传感器使之振动。观察串口数据；观察arduino主板，“L”LED灯在传感器感受到震动时会亮。 


## 常见问题

还没有客户对此产品有任何问题，欢迎通过qq或者论坛联系我们！

|                                                                                        |
| -------------------------------------------------------------------------------------- |
| 
更多问题及有趣的应用，可以 [**访问论坛**](http://www.dfrobot.com.cn/community/forum.php) 进行查阅或发帖！ |




## 更多

  - [LDT0-028K Datasheet](http://www.dfrobot.com.cn/images/upload/File/SEN0209/20170110111155mavm8l.pdf)

  - [压电薄膜用户手册](http://www.dfrobot.com.cn/images/upload/File/SEN0209/20170110111227w8i0mn.pdf)

  - [原理图](http://www.dfrobot.com.cn/images/upload/File/SEN0209/20170110111234jeii9b.pdf)

  - [尺寸图](http://www.dfrobot.com.cn/images/upload/File/SEN0209/201701101112386fqotd.pdf)



 ![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") [DFRobot商城购买链接](http://www.dfrobot.com.cn/goods.php?id=1366)