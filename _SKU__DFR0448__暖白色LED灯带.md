![Lighting String](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0448.jpg "Lighting String")

## 简介

还记得儿时的烛光吗？柔柔的，暖暖的，一点儿也不刺眼，屋墙上晃动着你忽高忽低的影子......满满的都是儿时记忆。
 DFRobot最新推出暖白色LED灯带，模仿童年的烛光。通上电源，房间就能被暖暖的白光所充盈。模块支持5V供电，采用了性能更好的晶体管开关，配上4米40灯的暖白色柔性灯带，实现你的无限创意。

|                                                                 |                                       |
| --------------------------------------------------------------- | ------------------------------------- |
| ![warning_yellow.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Warning_yellow.png "warning_yellow.png") | 
注意：请勿将灯带脱离驱动板，单独接在电源上，否侧将会损坏灯珠！ |




## 产品参数

  - 工作电压: 2.5\~5V (建议5V供电)
  - 尺寸: 30\*22(mm)
  - LED灯带：4米40灯




## 引脚说明

|                                                                 |  |
| --------------------------------------------------------------- |  |
| 
![Lighting string](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Lighting_string.png "Lighting string") |  |

|        |        |          |
| ------ | ------ | -------- |
| **标号** | **名称** | **功能描述** |
| 1      | signal | 控制信号输入端  |
| 2      | VCC    | 电源+      |
| 3      | GND    | 电源-      |

表名




### 准备

  - **硬件**
      - Arduino UNO x1
      - Lighting String LED灯带驱动模块 x1
      - 4米40灯暖白色LED灯带 x1
      - 杜邦线 若干

<!-- end list -->

  - **软件**
      - Arduino IDE [点击下载Arduino IDE](https://www.arduino.cc/en/Main/Software)




### 接线图

![Lighting string连线图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Lighting_string_连线图.png "Lighting string连线图") 


### 样例代码

|

    /***************************************************
    * Light string
    * ****************************************************
    *  Control an Light string on like a Breathing LED, repeatedly.

    * @author Dongzi(1185787528@qq.com)
    * @version  V1.0
    * @date  2016-5-26
    * All above must be included in any redistribution
    * ****************************************************/
    int t;
    #define  Light_string  3
    void setup() {

      pinMode( Light_string, OUTPUT);
    }
    void loop() {

      for(t=5;t<255;t++ ) // turn the Light string on (HIGH is the voltage level) little and little.
      {
        analogWrite( Light_string, t);
        delay(10);
      }

      if(t>=255)         // turn the Light string off (HIGH is the voltage level) little and little.
      {
        for(t==255;t>5;t--)
        {
          analogWrite( Light_string, t);
          delay(10);
        }
      }
    }

|}

### 结果

程序烧录后 灯带出现呼吸灯效果




## 常见问题

还没有客户对此产品有任何问题，欢迎通过qq或者论坛联系我们！

|                                                                                        |
| -------------------------------------------------------------------------------------- |
| 
更多问题及有趣的应用，可以 [**访问论坛**](http://www.dfrobot.com.cn/community/forum.php) 进行查阅或发帖！ |




## 更多

[转接板原理图](http://www.dfrobot.com.cn/images/upload/File/DFR0448/201609131449209mn64m.pdf)
 [转接板布局图](http://www.dfrobot.com.cn/images/upload/File/DFR0448/2016091314492601p7q8.pdf)



 ![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") \[Link DFRobot商城购买链接\]