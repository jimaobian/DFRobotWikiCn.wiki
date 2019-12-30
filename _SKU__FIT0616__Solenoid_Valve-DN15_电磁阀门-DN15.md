## 简介

本款电磁水阀由红、黄、蓝三根线控制，蓝线控制阀门打开，红线控制阀门关闭，黄线为共有地线；搭配继电器使用，可实现对阀门的定时开关；同时本产品为手自一体电磁阀门，在断电情况下阀门会立即停止工作并保留至当前工作状态，故在断电情况下可手动打开或关闭阀门，方不影响水源的正常使用。

本电磁水阀采用阀门与直流电机控制一体设计，内部装有金属齿减速箱，力矩大，低噪音，电机密封设计，结构可靠，安装方便。拥有性能稳定、灵敏度高、抗电磁干扰等特点。可承受1.0Mpa的静压力。

可以广泛应用于自动浇花、鱼缸养殖等需要对水量进行精确控制的项目。





## 产品参数

  - 工作温度：-10℃-50℃
  - 额定电压：DC12V
  - 工作电压：DC6V-18V
  - 额定电流：100mA
  - 工作电流：20mA-1000mA
  - 额定功率：1.2W
  - 工作功率：0.24W-10W
  - 阀门压力：1.6MPa
  - 耐压：DC600V
  - 管口内经：15/20mm
  - 自动开/关阀时间：5-10S
  - 抗电磁干扰，无火花设计；带自动、手动转换离合器




## 使用教程

本教程介绍的是在UNO主控板控制下，通过继电器驱动阀门，进而实现电磁阀门开关的过程。

### 准备

  - **硬件**
      - DFRduino UNO x1
      - 电磁阀门-DN15 x1
      - 数字继电器模块(Arduino兼容) x1
      - PC电脑 x1
      - 杜邦线 若干

<!-- end list -->

  - **软件**
      - Arduino IDE




### 连线图

继电器模块接线端字符含义

NC表示常闭；

NO表示常开；

N/A表示空脚；

COM表示公共端；

继电器模块控制端接线：绿色线接到Arduino的数字口3，红色接到Arduino的5V，黑色线接到Arduino的GND；

继电器模块继电器端接线：COM端接到外接电源正极，NO端接到电磁阀的红线，NC端接到电磁阀的蓝线；

电磁阀的黄线与外接电源负极相连；

电磁阀与Arduino的连线如下图：

![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/电磁阀门连线图.png)




### 样例代码

安装Arduino IDE软件([Arduino IDE软件](http://arduino.cc/en/Main/Software))


打开Arduino的程序编译环境，上传以下代码：

    /***************************************************
    Digital Relay Module  (Arduino & Raspberry Pi compatible)

    ***************************************************/
    /***************************************************
    //Arduino Sample Code //www.DFRobot.com
    //Last modified on 24th January 2019 by WWZ
    //This code has been updated to work with the sample code provided in the Wiki
    ****************************************************/
    /***********Notice and Trouble shooting***************
    1.Be ware of electric shock and burn out the circuit board.
    2.The input voltage of this module is 2.8 ~ 5.5V.
    ****************************************************/

    const int RelayPin = 3;

    void setup() {
       Serial.begin(9600);
      pinMode(RelayPin, OUTPUT);
    }
    void loop() {
      if(Serial.read()=='o'){

         digitalWrite(RelayPin, HIGH);   //Turn on
         Serial.println("open");
         delay(100);
      }
       if(Serial.read()=='f'){

         digitalWrite(RelayPin, LOW);   //Turn off
         Serial.println("close");
         delay(100);
      }
    }




### 结果

在Arduino IDE串口监视器输入栏输入“o”下端显示界面会显示open，然后电磁阀门会打开；在串口监视器输入栏输入“f”下段显示界面会显示close，然后阀门会关闭。




## 疑难解答




更多问题及有趣的应用，[请访问论坛](http://www.dfrobot.com.cn/community/forum.php)




## 更多

  - 继电器数据下册：[下载](http://www.mannheimkg.de/Hongfa/Power/JQC_3FF.pdf)


 
 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")[DFRobot商城购买链接](http://www.dfrobot.com.cn/goods-60.html) 
