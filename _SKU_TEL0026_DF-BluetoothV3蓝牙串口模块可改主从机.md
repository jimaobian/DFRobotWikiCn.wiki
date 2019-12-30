![DF-BluetoothV3](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-BluetoothV3.jpg "DF-BluetoothV3")

## 概 述

DF-BluetoothV3蓝牙模块采用独特双层板设计，即美观又防止静电损坏模块，设计2个电源输入口，宽电压供电（3.5V～8V）和3.3V供电，可适用于各种场合。STATE和LINK指示灯清晰明亮，用于显示模块工作状态和连接状态（STATE状态：搜索状态(高104ms 周期342ms 2.9Hz闪烁)连接状态(高104ms 周期2s 0.5Hz闪烁)，LINK状态：配对后常亮）。 自带高效板载天线，信号质量好发射距离更远，透明串口，可与各种蓝牙适配器、蓝牙手机配对使用，人性化的设计为二次开发提供便利。 拨码开关可设置模块状态，LED Off可关闭LINK灯进入省电模式，AT Mode可使模块进入AT指令模式，通过AT指令可以修改波特率和主从机模式，将2个模块分别设置为主模块和从模块后，2个模块就可以自由配对进行数据传输，非常适用于2个单片机之间的数据通讯。

## 性能描述

1．蓝牙芯片：CSR BC417143

2．蓝牙协议：Bluetooth Specification v2.0+EDR

3．USB协议：USB v1.1/2.0

4．工作频率：2.4～2.48GHz unlicensed ISM band

5．调制方式：GFSK(Gaussian Frequency Shift Keying)

6．发射功率：≤4dBm, Class 2

7．传输距离：20～30m in free space

8．灵敏度：≤-84dBm at 0.1% BER

9．传输速率：Asynchronous: 2.1Mbps(Max) / 160 kbps；Synchronous: 1Mbps/1Mbps

10．安全特性：Authentication and encryption

11．支持profiles：Bluetooth serial port

12．串口波特率：4800～1382400/N/ 8/1 默认为9600/N/ 8/1

13．输入电压：+3.5V～+8V DC或3.3V DC/50mA

14．工作温度：–20°C～+55°C

15．模块尺寸：40×20×13mm

## 模块引脚定义

` 引脚       说明`
` GND     地 0V`
` VCC     DC3.5V-8V输入，当有VCC输入时，3V3端口可当做3.3V电源输出`
` NC      空脚`
` RXD     URAT输入口（TTL电平） 接单片机 TXD`
` TXD     URAT输出口（TTL电平） 接单片机 RXD`
` GND     地 0V`
` 3V3     DC3.3V，当有3.3V输入时，VCC端口不能接输入电源`

## 模块的设置

DF-Bluetooth V3蓝牙模块支持AT指令设置波特率和主从机模式。如下图所示，模块有一个2位拨码开关，1号开关LED Off是LINK灯的开关，可以关闭LINK省电，拨到ON为开，拨到1端为关；2号开关AT Mode是AT命令模式开关，拨到ON进入AT命令模式，拨到2端退出AT命令模式。

![DF-BluetoothV3_1.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-BluetoothV3_1.jpg "DF-BluetoothV3_1.jpg")

设置DF-Bluetooth V3蓝牙模块需要借助USB to Serial模块，如下图所示，将蓝牙模块插到USB to Serial模块上，然后将2号开关AT Mode拨到ON端，再插到电脑USB接口上，当然USB to Serial模块需要安装驱动程序。 USB to Serial模块驱动程序地址：<http://www.willar.com/upload/shop/CP210x_Drivers.rar>

![DF-BluetoothV3_2.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-BluetoothV3_2.jpg "DF-BluetoothV3_2.jpg")

接着打开串口助手，选择USB to Serial模块对应的COM口，设置波特率为38400，选中发送新行，其他默认。

**注意：在AT模式中波特率默认为38400，和通讯时设置的波特率无关。**

![Bluetooth_Bee_V2_4.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Bluetooth_Bee_V2_4.jpg "Bluetooth_Bee_V2_4.jpg")

在发送栏中输入AT（不分大小写），然后点击发送，可看见模块返回OK，这表示AT指令通讯正常。当AT指令设置完毕后，将2号开关AT Mode拨到2端退出AT命令模式，重新上电后设置才生效。

1.AT指令集如下：

|    |    |    |
| -- | -- | -- |
| 指令 | 响应 | 参数 |
| AT | OK | 无  |



 

 2.模块重启指令：

|          |    |    |
| -------- | -- | -- |
| 指令       | 响应 | 参数 |
| AT+RESET | OK | 无  |



 

 3.设置和查询模块连接模式：

当模块无法被适配器、主机连接时，需配置该参数，配置为AT+CMODE=1。

|                                   |    |                                                                                                          |
| --------------------------------- | -- | -------------------------------------------------------------------------------------------------------- |
| 指令                                | 响应 | 参数                                                                                                       |
| AT+CMODE=\< Param \>              | OK | Param：
0 —— 指定蓝牙地址连接模式
（指定蓝牙地址由绑定指令设置）
1 —— 任意蓝牙地址连接模式
(不受绑定指令设置地址的约束)
默认连接模式：0 |
| AT+CMODE? |+CMODE: \< Param \> OK |    |                                                                                                          |



 

 

 

 

 

 

 



4.设置和查询模块角色：

当模块无法被适配器、主机搜索到时，需配置该参数，配置为从角色。

![<File:DF-BluetoothV3_9.jpg>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-BluetoothV3_9.jpg "File:DF-BluetoothV3_9.jpg")

模块角色说明：

Slave(从角色) ——被动连接，可以和任意蓝牙适配器配对使用；

Master (主角色)——查询周围从设备，并主动发起连接，从而建立主、从蓝牙设备间的透明数据传输通道。

Slave-Loop(回环角色) ———被动连接，接收远程蓝牙主设备数据并将数据原样返回给远程蓝牙主设备；

5.设置和查询配对码：

![<File:DF-BluetoothV3_7.jpg>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-BluetoothV3_7.jpg "File:DF-BluetoothV3_7.jpg")

6.设置和查询串口参数：

![<File:DF-BluetoothV3_8.jpg>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-BluetoothV3_8.jpg "File:DF-BluetoothV3_8.jpg")

举例：设置串口波特率：115200，1位停止位，无校验

AT+ UART=115200,0,0\\r\\n

OK

AT+ UART?

\+UART:115200,0,0

OK

**注：在应用中，选择1位停止位，无校验。**

## 从机模块的使用

DF-Bluetooth V3蓝牙模块配可合Arduino传感器扩展板连接到Arduino上，如下图：

![<File:DF-BluetoothV3_3.jpg>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-BluetoothV3_3.jpg "File:DF-BluetoothV3_3.jpg")

使用蓝牙适配器和DF-Bluetooth V3配对时，DF-Bluetooth V3必须设置为从模块，蓝牙适配器不需要驱动程序可配合笔记本电脑、PDA 、蓝牙手机等设备直接使用，配对密码“1234”。 DF-Bluetooth V3蓝牙模块基于蓝牙2.0规范，兼容蓝牙1.1、蓝牙1.2。使用蓝牙适配器建议安装一个管理软件IVT BlueSoleil（网上有下载），安装后，插上蓝牙适配器便会映射2个COM口出来，但不是我们需要的端口。

![<File:DF-BluetoothV3_4.jpg>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-BluetoothV3_4.jpg "File:DF-BluetoothV3_4.jpg")

DF-Bluetooth V3蓝牙模块插到单片机或Arduino上，蓝牙适配器插到电脑上，打开IVT BlueSoleil软件，黄色的球体就是蓝牙适配器，在黄色的球体上点右键→搜索设备，这是就会出现一个带问号的蓝色球体，这个就是我们的DF-Bluetooth V3蓝牙模块了，在问号球体上点右键→配对，会出现下面的对话框，要求填写蓝牙口令，模块默认为“1234”，填好后点确定，配对后指示灯会一闪一闪的。

![<File:Bluetooth> Bee V2 7.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Bluetooth_Bee_V2_7.png "File:Bluetooth Bee V2 7.png")

在问号球体上点右键→搜索服务，将会出现一个串口，接下来需要连接模块和适配器，在问号球体上点右键→连接蓝牙串口（如COM30），这个新产生的COM端口号就是要用的串口号了。连接成功后，问号球体会由蓝色变为绿色，指示灯的闪烁也变为亮1秒灭3秒，并有虚线箭头线表示正在传输数据，写一段Arduino演示代码，波特率为115200，必须和DF-Bluetooth V3蓝牙模块的波特率一致。

**注意：如果Arduino配合DF-Bluetooth V3蓝牙模块使用时，在给Arduino下载程序时，请拔下DF-Bluetooth V3蓝牙模块。**

![<File:DF-BluetoothV3_5.jpg>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-BluetoothV3_5.jpg "File:DF-BluetoothV3_5.jpg")

Arduino演示代码：

    void setup()
    {
      Serial.begin(9600);            //初始化串口并设置波特率为9600
    }
    void loop()
    {
      Serial.print("Hello!");          //串口向外发送字符串
      Serial.println(" DFRobot");      //串口向外发送字符串 ，并带回车
      delay(1000);                  //延时
    }

![<File:Bluetooth> Bee V2_9.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Bluetooth_Bee_V2_9.png "File:Bluetooth Bee V2_9.png")

使用SSCOM3.2串口助手观察结果。串口助手设置串口号为COM30，波特率和程序设置的一致为115200，其他默认即可，打开串口就可以看见结果。

## 主从机模块的使用

2个模块成对使用时必须是一主一从，可使用AT指令将2个模块分别设置为主机和从机。主从成对使用不需要驱动程序，两个模块上电就能传输。 模块上的STATE灯频闪状态时表示正在配对，LINK灯常亮表示配对完毕，此时串口功能已经启动。 一主一从成对正常使用时灯不会灭。如主机和从机距离太远而断线，则主机和从机的灯一直闪，如果它们距离再靠近，则又会找在一起而自动连上。主机会记忆它配好的从机，一上电给主机就会找它记忆的从机地址。

使用Arduino测试主从机通讯，将DF-Bluetooth V3蓝牙模块插到Arduino的扩展板上，如下图：

![<File:DF-BluetoothV3_6.jpg>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-BluetoothV3_6.jpg "File:DF-BluetoothV3_6.jpg")

Arduino主机代码：

    void setup()
    {
      Serial.begin(9600);    //初始化串口并设置波特率为9600
    }
    void loop()
    {
      Serial.print("Hello!");
      Serial.println("DFRobot");
      delay(500);
    }

Arduino从机代码：

    void setup()
    {
      Serial.begin(9600);   //初始化串口并设置波特率为9600
    }
    void loop()
    {
      char val;
      val = Serial.read();     //读串口
       if(val!=-1)
       {
         Serial.print(val);  //将收到是数据再通过串口发送出去
        }
    }

![<File:Bluetooth> Bee V2_9.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Bluetooth_Bee_V2_9.png "File:Bluetooth Bee V2_9.png")

使用SSCOM3.2串口助手观察结果。串口助手设置串口号为COM30，波特率和程序设置的一致为115200，其他默认即可，打开串口就可以看见结果。

使用中常遇到的问题：

1．此模块电源以外的其它管脚的工作电平应保持同模块电源电压一致，否则会损坏模块。

2．此模块在使用过程中造成的损坏，我司不承担责任并不予退换。

3．如果遇到技术问题，请到本公司售后论坛留言：<http://bbs.roboticfan.com/board.aspx?boardid=53>



 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 [DF-BluetoothV3蓝牙串口模块可改主从机 (SKU:TEL0026)](http://www.dfrobot.com.cn/index.php?route=product/product&filter_description=true&filter_sub_category=true&product_id=249) 

