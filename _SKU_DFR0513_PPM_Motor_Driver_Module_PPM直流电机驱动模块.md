![DSC_91661_1.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DSC_91661_1.jpg "DSC_91661_1.jpg")

## 简介

这款电机驱动模块是DFRobot最新推出的一款用PWM信号驱动的电机驱动，使用TLE5205-2S作为驱动芯片，芯片的最高电压为40V，超过40V会损坏芯片，持续输入低电平时，其单向持续带载为4A，超过4A会有过流保护。板上设有两个PWM信号接收通道（CH1，CH2），能接收频率为50Hz，占空比在5%\~10%的PWM驱动信号。其主要工作原理是让STM8S105芯片将50Hz的PWM信号映射为频率约1000Hz，占空比在0%\~100%范围的PWM信号并输出，从而驱动TLE5205-2S芯片。 通过控制PPM直流电机驱动模块的PWM控制信号的周期和高电平持续时间可改变电机的工作状态、转速以及其方向。

## 产品参数

  - 逻辑部分工作电压：5V
  - 输入电压：7～12V
  - 主控芯片：STM8S105K6T6
  - 驱动芯片：TLE5205
  - 5A持续驱动能力（支持6A峰值电流）
  - 支持最高供电电压40V（直流）
  - 内部LDO稳压到5V
  - 支持2个独立通道电机驱动
  - 2个PWM信号输入通道
  - 1个串口调试接口
  - 尺寸：90mm×30mm×1.6mm




## 引脚说明

![引脚说明图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/PPM123_1.jpg "引脚说明图")

|                                                                 |                                               |
| --------------------------------------------------------------- | --------------------------------------------- |
| ![warning_yellow.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Warning_yellow.png "warning_yellow.png") | 
**注：DC输入端需要提供7\~12V的电源，电源负载能力视电机功率决定。** |




## 使用教程

### 控制信号输入

     PPM Motor Driver Module电机驱动板支持2路独立直流电机驱动，驱动信号从CH1和CH2输入，分别对应M1和M2电机驱动输出。CH1、CH2可直接与航模遥控器的接收机相连（如FS-IA6B航模遥控器），也可以通过Arduino控制器输出PPM信号进行控制。

|                                                                 |                                                                      |
| --------------------------------------------------------------- | -------------------------------------------------------------------- |
| ![warning_yellow.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Warning_yellow.png "warning_yellow.png") | 
**注：PPM Motor Driver Module提供了5V电源输出，在连接航模遥控器接收机时，不需要外接5V电源。** |




### 控制信号

     PPM Motor Driver Module电机驱动板采用的控制信号，是航模遥控标准的PPM输出信号，可以直接连接航模遥控接收机。该信号是一个频率为**50Hz**的PWM信号，滑动遥控器摇杆，该信号的高电平持续时间在**1000us\~2000us**之间变化，当摇杆回归到中间时，该信号输出高电平持续时间**1500us**（持续时间是指PWM信号的每个周期内）。

  - 当控制信号高电平持续时间由**1500us向2000us**递增时，电机**正转**，且转速逐渐**增加**；
  - 当控制信号高电平持续时间由**1500us向1000us**递减时，电机**反转**，且转速逐渐**增加**；
  - 当控制空号高电平持续时间在**1500us**时（即摇杆回归到中心点），电机**停止**转动，且电机驱动端口输出**低电平**。

![控制信号波形图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0513_PPM控制信号.png "控制信号波形图")

|                                                                 |                                                       |
| --------------------------------------------------------------- | ----------------------------------------------------- |
| ![warning_yellow.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Warning_yellow.png "warning_yellow.png") | 
**注：PPM Motor Driver Module只提供电机驱动能力，不具备刹车功能。** |

**控制信号死区**
 PWM的死区时间为**92us**。 ![控制信号死区](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/1.png "控制信号死区")

### 驱动信号

     驱动信号是指PPM Motor Drvier电机驱动板接收到控制信号后，通过STM8S105主控芯片计算，驱动电机转动的信号。该信号是一个频率为1000Hz的PWM信号，可以控制电机的转速和方向。 ![驱动信号波形图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/3.png "驱动信号波形图")

### 信号发生器

     用Arduino微控制器做一个PWM信号发生器，让其产生一个频率为50Hz，高电平持续时间在1000us\~2000us的PWM信号。

  - **硬件**
      - Romeo BLE V1.0双合一控制器（一种兼容Arduino的微控制器）[购买网址](http://www.dfrobot.com.cn/goods-1014.html)；
      - USB cable线
      - PPM Motor Driver Module
      - 杜邦线 若干
  - **软件**
      - Arduino IDE V1.8.5 [点击下载Arduino IDE](https://www.arduino.cc/en/Main/Software)；
  - **样例代码**

<!-- end list -->

    int pin=2;     //将pin设置为2号数字引脚
    int t=1000;        //高电平持续的时间
    int Tw=20000;   //PPM的周期为20ms
    void setup()
    {
         pinMode(pin,OUTPUT);  //将2号数字引脚设置为输出模式
    }
    void loop()
    {
         digitalWrite(pin,HIGH);  //设置2号数字引脚为高电平
         delayMicroseconds(t);  //延时t微秒
         digitalWrite(pin,LOW);  //设置2号数字引脚为低电平
         delayMicroseconds(10000);//由于20ms会溢出，里面的值最好不超过16000，故将其延时两次以达到20ms的PWM周期
         delayMicroseconds(Tw-10000-t);
         t+=1;
         if(t>2000)
            t=1000;
    }

     程序功能：让MCU的数字2引脚产生一个频率为50Hz，高电平持续时间在1000\~2000us内不断变化的PWM信号。

  - **接线图**

## 疑难解答

更多问题及有趣的应用，请访问[论坛](http://www.dfrobot.com.cn/community/forum.php)