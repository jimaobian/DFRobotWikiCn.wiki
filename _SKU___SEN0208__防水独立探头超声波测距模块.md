![SEN0208_CN.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SEN0208_CN.jpg "SEN0208_CN.jpg")

## 简介

很多时候我们都想要在户外长时间使用超声波测距传感器，但是传统的超声波测距传感器并不能防水，而户外经常遇到雨水天气，导致有些场景下在雨天就不能使用的情况。但是以后就不需要担心这个问题了，我们这个防水超声波测距传感器探头采用防水全封闭设计，能够在雨天使用，可以很方便的使用在户外场景中，例如汽车倒车测距，安防工控检测等。 
 应用范围：高精度远距测距、 避障，自动控制、物体接近，存在察觉、人工智能，科研实验、交通，安防，工业控制
 注意：1.此模块不宜带电连接，若要带电连接，则先让模块的GND端先连接接，否则会影响模块的正常工作
 2.测距时，被测物体的面积不少于0.5平方米且平面尽量要求平整，否则影响测距结果。

## 产品参数

  - 工作电压： DC3.0-5V
  - 工作电流： \<8mA
  - 探头频率： 40kHz
  - 工作范围： 20cm \~ 6m
  - 分辨率： 1mm
  - 测量角度： 75°
  - 探头引线长：2.5 M
  - 工作温度： -20 \~ 70°C
  - 尺寸：L42mm \* W29mm \* H12mm

## 引脚说明




|                                                                |
| -------------------------------------------------------------- |
| 
![SEN0207-LINE.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SEN0207-LINE.png "SEN0207-LINE.png") |

|        |         |            |
| ------ | ------- | ---------- |
| **标号** | **名称**  | **功能描述**   |
| 1      | 5V      | 电源输入正      |
| 2      | Trig/RX | 信号控制端/串口输入 |
| 3      | Echo/TX | 信号接收端/串口输出 |
| 4      | GND     | 电源输入负      |




## 使用教程

本教程将介绍如何使用防水超声波测距模块来测量距离。
\===基本工作原理===




### 功能说明

本模块共有三种工作模式可以选择，客户可根据自己实际需要进 行切换或实验。如下图 ![SEN0208功能说明.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SEN0208功能说明.jpg "SEN0208功能说明.jpg") ![SEN0208模式流程图.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SEN0208模式流程图.jpg "SEN0208模式流程图.jpg") 


#### 模式一

![Ultra-Sonic-seq.JPG](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Ultra-Sonic-seq.JPG "Ultra-Sonic-seq.JPG") 
 R27=open 即是不用焊接。该模式说明如下 (1)采用IO口TRIG触发测距，给至少10us的高电平信号


(2)模块自动发送8个40khz的方波，自动检测是否有信号返回


(3)有信号返回，通过IO口ECHO输出一个高电平，高电平持续的时间就是超声波从发射到返回的时间。测试距离=(高电平时间\*声速(340M/S))/2


(4)模块被触发测距后，如果接收不到回波(原因超过所测范围或是探头没有正对被测物），ECHO口会在60MS后自动变为低电平，标志着此次测量结束，不论成功与否。

(5)LED上电时未亮，只有在给了TRIG引脚触发信号才亮，说明此时模块接收到正确指令。 本模块使用方法简单，一个控制口发一个10US以上的高电平，就可以在接收口等待高电平输出，一有输出就可以开定时器计时，当此口变为低电平时就可以读定时器的值，此时就为此次测距的时间,方可算出距离。如此不断的周期测，即可以达到你移动测量的值，建议测量周期为50ms以上，防止发射信号对回响型号的影响。

#### 模式二

R27=47K 即是焊接47K电阻。该模式说明如下

`串口输出格式为TTL电平，说明：`
`模块以100MS 为周期自动输出距离的值，单位为 mm。串口波特率：9600,n,8,1.`
`模块上电识别后,直接进入工作模式，模块内部以每 100ms 进行一次测距,并从`
`引脚TX输出一帧,含4个8位数据.帧格式为:0XFF+H_DATA+L_DATA+SUM`
`1.0XFF：为一帧开始数据, 用于判断;`
`2.H_DATA：距离数据的高 8 位;`
`3.L_DATA：距离数据的低 8 位;`
`4.SUM: 数据和,用于效验.其 0XFF+H_DATA+L_DATA=SUM(仅低 8 位)`
`注: H_DATA 与 L_DATA 合成 16 位数据,即以毫米为单位的距离值`
`例如：`
`产品应答 FF 07 A1 A7`
`其中校验码 SUM=A8=(0x07+0xA1+0Xff)&0x00ff`
`0x07 为距离的高位数据;`
`0xA1 为距离的低位数据;`
`距离值为 0x07A1; 转换成十进制为 1953; 单位为: 毫米`

说明：模块在盲区内输出最近的距离值，如果模块测量不到数据或是超出距离范围不输出。

`  LED指示灯说明，LED灯非电源指示灯，模块接上电工作后LED闪烁，此时模块处于工作状态。`

#### 模式三

R27=120K 即是焊接120K电阻。该模式说明如下

`串口输出格式为TTL电平，说明：`
`模块上电识别后, 模块进入待机状态，串口输出格式为 TTL 电平，串口波特率：`
`9600,n,8,1。当 RX 口接收到 0X55 指令后，模块开始进行一次测距,并从引脚 TX 输`
`出一帧,含 4 个 8 位数据.帧格式为:0XFF+H_DATA+L_DATA+SUM`
`1.0XFF：为一帧开始数据, 用于判断;`
`2.H_DATA：距离数据的高 8 位;`
`3.L_DATA：距离数据的低 8 位;`
`4.SUM: 数据和,用于效验.其 0XFF+H_DATA+L_DATA=SUM(仅低 8 位)`
`注: H_DATA 与 L_DATA 合成 16 位数据,即以毫米为单位的距离值，算法如模式二一样。`
`说明：模块在盲区内输出最近的距离值，如果模块测量不到数据或是超出距离范围`
`  则不输出。`
`LED 指示灯说明，LED 非电源指示灯，它在模块接收到 0X55 触发信号后每触发两次，LED进行一亮一灭动作，此`
`时模块处于工作状态。`

### 准备

|}

  - **硬件**
      - UNO x1
      - 防水超声波测距模块 x1

<!-- end list -->

  - **软件**
      - Arduino IDE 版本1.6.8 [点击下载Arduino IDE](https://www.arduino.cc/en/Main/Software)

### 接线图


 ![SEN0207-CONNECT.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SEN0207-CONNECT.png "SEN0207-CONNECT.png")




### 样例代码

#### 模式一




|

```

#define ECHOPIN 2// Pin to receive echo pulse
#define TRIGPIN 3// Pin to send trigger pulse
void setup(){
  Serial.begin(9600);
  pinMode(ECHOPIN, INPUT);
  pinMode(TRIGPIN, OUTPUT);
  digitalWrite(ECHOPIN, HIGH);
}
void loop(){
  digitalWrite(TRIGPIN, LOW); // Set the trigger pin to low for 2uS
  delayMicroseconds(2);
  digitalWrite(TRIGPIN, HIGH); // Send a 10uS high to trigger ranging
  delayMicroseconds(10);
  digitalWrite(TRIGPIN, LOW); // Send pin low again
  int distance = pulseIn(ECHOPIN, HIGH,26000); // Read in times pulse
  distance= distance/58;
  Serial.print(distance);
  Serial.println("   cm");                   �
  delay(50);// Wait 50mS before next ranging
}
```

|} 


#### 模式二




|

    * ****************************************************
    * @brief Water-proof Ultrasonic Sensor (ULS)

     * @copyright   [DFRobot](http://www.dfrobot.com), 2016
     * @copyright   GNU Lesser General Public License

    * @author [Xiaoyu](Xiaoyu.zhang@dfrobot.com)
    * @version  V1.0
    * @date  2019-03-11

    * GNU Lesser General Public License.
    * All above must be included in any redistribution
    * ****************************************************/
    #include <SoftwareSerial.h>
    unsigned char buffer_RTT[4] = {};
    int Rage = 0;
    char col;// 用于存储从串口读到的数据
    SoftwareSerial mySerial(2, 3); // RX, TX
    int incomingByte = 0;   // 用于存储从串口读到的数据

    void setup() {
            Serial.begin(57600);
            mySerial.begin(9600);
    }

    void loop() {
            // 只在收到数据时发送数据
            if (mySerial.read() == 0xFF)
                   {
                   for (int j = 0; j <= 3; j++){
                    col = mySerial.read();
                    buffer_RTT[j] = (char)col;
                    }
                    mySerial.flush();
                    int cor;
                    cor=0xFF+buffer_RTT[0]+buffer_RTT[1];
                    cor=cor&0x00FF;
                    if(buffer_RTT[2]==cor)
                    {
                    Rage = (buffer_RTT[0] << 8) + buffer_RTT[1];
                    }
                   }
                    Serial.print("Distance:");
                    Serial.print(Rage);
                    Serial.println("mm");
            }
    }

|} 


#### 模式三




|

    * ****************************************************
    * @brief Water-proof Ultrasonic Sensor (ULS)

     * @copyright   [DFRobot](http://www.dfrobot.com), 2016
     * @copyright   GNU Lesser General Public License

    * @author [Xiaoyu](Xiaoyu.zhang@dfrobot.com)
    * @version  V1.0
    * @date  2019-03-11

    * GNU Lesser General Public License.
    * All above must be included in any redistribution
    * ****************************************************/
    #include <SoftwareSerial.h>
    unsigned char buffer_RTT[4] = {};
    int Rage = 0;
    char col;// 用于存储从串口读到的数据
    SoftwareSerial mySerial(2, 3); // RX, TX
    int incomingByte = 0;   // 用于存储从串口读到的数据

    void setup() {
            Serial.begin(57600);
            mySerial.begin(9600);
    }

    void loop() {
            mySerial.write(0x55);
            delay(100);
            mySerial.flush();
            do {
                   for (int j = 0; j <= 3; j++){
                    col = mySerial.read();
                    buffer_RTT[j] = (char)col;
                    }
                    mySerial.flush();
                    int cor;
                    cor=0xFF+buffer_RTT[1]+buffer_RTT[2];
                    cor=cor&0x00FF;
                    if(buffer_RTT[3]==cor)
                    {
                    Rage = (buffer_RTT[1] << 8) + buffer_RTT[2];
                    }
                    else{
                        Rage = 0;
                         }
                    Serial.print("Distance:");
                    Serial.print(Rage);
                    Serial.println("mm");
                 }
                    while (mySerial.read() == 0xFF);
               }
    }

|} 


### 结果




## 常见问题

还没有客户对此产品有任何问题，欢迎通过qq或者论坛联系我们！

|                                                                                        |
| -------------------------------------------------------------------------------------- |
| 
更多问题及有趣的应用，可以 [**访问论坛**](http://www.dfrobot.com.cn/community/forum.php) 进行查阅或发帖！ |




## 更多


 ![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") [FRobot商城购买链接](http://www.dfrobot.com.cn/goods-1308.html)