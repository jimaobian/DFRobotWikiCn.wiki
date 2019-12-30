![Bluno_DFR0267](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BLUNO_side.JPG "Bluno_DFR0267")

## 产品简介

Bluno系列是DFRobot开发的一款具有革命性的产品，它不但完全兼容传统的Arduino以外，还具有无线下载程序的功能，让您摆脱USB线的束缚，远距离更新程序。想象一下用Android或者IOS结合Arduino开发一款可穿戴的移动设备，比如智能手环、智能计步器等等，这些可穿戴设备可以通过蓝牙4.0与你的手机通信，通过低功耗的蓝牙4.0链接成星形低功耗网络，达成快速的实时通讯，许多的软件工程师或者硬件工程师都希望有这样一个平台来实现以上功能。

现在DFRobot为你呈上Bluno，一款集成了蓝牙4.0通信模块的Arduino UNO开发板，通过我们开发的Android和IOS手机应用，你可以快速开发出一款与手机通信的硬件设备。正如现在非常火爆的可穿戴式手机周边设备，都可以用bluno这款平台开发，而且低功耗的蓝牙网络是开发移动设备周边硬件的首选。简而言之，你可以使用BLUNO与蓝牙4.0设备连接，在两个蓝牙设备之间实现无线传输，主从机设置，无线烧录程序，甚至与PC建立蓝牙HID连接。同时我们为开发者提供了极大的自由度和支持准备，用户不仅可以通过AT指令调试BLUNO，而且可以通过USB更新BLE的芯片程序。通过DFRobot完善的开源硬件生态系统，Bluno将具备极大的扩展潜力，你可以在BLUNO控制器上添加Arduino兼容的扩展板、传感器、电机和舵机驱动等。**提示：**在我们的手机APP演示程序和Arduino的程序中使用了DFROBOT的无线传输库，这个协议使用起来很方便，几乎没有学习成本，非常适合于初学者， 然而对于开发来说，我们建议根据不同的应用选择不同的协议。

同时，为了方便用户使用，我们还推荐您使用[Bluno Accessory Shield 扩展板](http://www.dfrobot.com.cn/goods-825.html)，它集成了众多硬件功能：LCD显示、按钮、温湿度传感器、蜂鸣器，更重要的是我们还专门配置了APP应用，会极大地减少硬件连接的麻烦，增强趣味性！

DFRobot **开源**每一个扩展部件的资料，让你在此基础上完成你喜爱的产品！



## 技术参数

<table>
<tbody>
<tr class="odd">
<td><p><strong>基本参数</strong></p></td>
<td><p><strong>特性</strong></p></td>
</tr>
<tr class="even">
<td><p>

供电接口：USB or DC2.1

电源接口外部供电范围：7-12V

输出电流：50~70mA

波特率：9600-115200 bps

BLE芯片: TI CC2540

传输距离（开阔地带）： 超过70m

传输距离（办公环境）： 约20m

输入电压： 接上USB时无须外部供电或外部7V~12V DC输入

微处理器： ATmega328

Bootloader： Arduino Uno

引脚排布同Arduino uno

尺寸： 60mm x 53mm

重量： 30g</p></td>
<td><p>

支持蓝牙远程更新Arduino程序

支持蓝牙HID

支持iBeacons

支持AT指令配置BLE

支持串口透传

支持主从机切换

支持通过usb更新BLE芯片程序

</p>
<p><strong>支持机型：</strong></p>
<p>

<strong>配备蓝牙4.0 Android 4.3及以上系统</strong>：Nexus 4+，小米2s，三星Galaxy s4，三星Galaxy note 3 等

<strong>IOS 7.0+设备</strong>：iPhone 5+，iPad 3+，iPad Mini，iPod 5th Gen(iPhone 4s is not 100% supported!)</p></td>
</tr>
</tbody>
</table>

|                                                                                                                                                                        |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 
**注意**:如果您需要用电脑与Bluno进行连接，需在您的电脑上使用 [BLE link](http://www.dfrobot.com.cn/goods-843.html) 或 [USB BLE link](http://www.dfrobot.com.cn/goods-1065.html)，电脑自带的蓝牙不兼容。 |



## 引脚排布

![BLUNO_detail.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BLUNO_detail.png "BLUNO_detail.png")




## BLUNO与手机通信

这一个章节注重于BLUNO的基本功能。通过这个示例，你可以很方便的搭建你自己的应用。




### 准备材料

  - 硬件
      - [BLUNO](http://www.dfrobot.com.cn/goods.php?id=823) x1
      - Android 4.3+ 设备 或 IOS 7+设备 x1
      - [Micro USB 线](http://www.dfrobot.com.cn/goods.php?id=838) x1
  - 软件
      - 应用APP 源代码的Github连接：[BLUNO基础示例合集包](https://github.com/DFRobot/BlunoBasicDemo)
      - [Arduino IDE](http://arduino.cc/en/Main/Software)




### 操作步骤

![BLUNO基础示例 安卓版](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Bluno_android_simple_demo.png "BLUNO基础示例 安卓版") ![BLUNO基础示例 IOS版](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Ios_bluno_test.PNG "BLUNO基础示例 IOS版") 1. 将下面代码复制到 Arduino IDE中 (这个程序只做一件事：把收到的串口数据都发回去)；

<table>
<tbody>
<tr class="odd">
<td><p>void setup() {
</p>
<dl>
<dt></dt>
<dd>Serial.begin(115200); //initial the Serial

</dd>
</dl>
<p>}
 
 void loop(){
</p>
<dl>
<dt></dt>
<dd>if(Serial.available()){

<dl>
<dt></dt>
<dd>Serial.write(Serial.read()); //send what has been received

</dd>
<dd>Serial.println(); //print line feed character

</dd>
</dl>
</dd>
<dd>}

</dd>
</dl>
<p>}
</p></td>
</tr>
</tbody>
</table>

2\. 在菜单-》工具-》板卡 选择 "Arduino Uno"，并选好串口号；

3\. 下载程序到BLUNO；

|                                                         |
| ------------------------------------------------------- |
| 
**注意**:下载程序时，如果Bluno有蓝牙连接，请断开蓝牙连接，否则程序因为串口占用无法下载。 |

4\. **对于Android设备**，如果为IOS设备，请跳过步骤4并参考步骤5：

4.1 [安装 APK 文件](https://raw.githubusercontent.com/DFRobot/BlunoBasicDemo/master/Android/BlunoBasicDemo.apk) 到你的安卓手机中；

4.2 运行程序；

4.3 点击 "Scan" 按钮（①） 开始搜索设备；

'''ps：不能用手机自带的蓝牙搜索。 '''

4.4 连接了之后, 点击 "Send Data" 按钮（②）发送输入框(③)中的数据给BLUNO；

4.5 BLUNO会回复相同的数据. 收到的数据将在 "received data" 处显示（④）。

5 **对于IOS设备**

5.1 使用Xcode编译 [IOS 源代码](https://github.com/DFRobot/BlunoBasicDemo/tree/master/IOS/BlunoBasicDemo) 进入IOS设备；

5.2 运行程序；

5.3 点击 "Search" 按钮 (②) 开始搜索设备；

5.4 连接了之后,连接状态从"Not Ready\!" 变成 "Ready\!" (①), 点击 "Send" 按钮（④）发送输入框(③)中的数据发给BLUNO；

5.5 BLUNO会回复相同的数据. 收到的数据将在 "received data" 处显示（⑤）.




## 通过BLE进行无线编程

在这个章节里，您将学会如何使用BLE进行无线编程。

### 准备材料

  - [BLUNO](http://www.dfrobot.com/index.php?route=product/product&product_id=1044#.UoyIUpH7k8M) ×2
  - [Micro USB 线](http://www.dfrobot.com/index.php?route=product/product&filter_name=micro%20usb&product_id=770#.UoyJ0pH7k8M) x2

### 通过AT指令配置BLE设备

1\. 蓝牙设备有两种模式，主机模式和从机模式，要进行无线透传就需要把一块BLUNO设为主机，把另一块BLUNO设为从机

2\. 将两块BLUNO开关拨到AT模式，

3\. 连接usb口，并打开usb串口

4\. 给其中一块 BLUNO 发送指令使其工作在“主机模式”（发送方法见教程1，指令功能见AT指令介绍）

|                                                   |                   |
| ------------------------------------------------- | ----------------- |
| Input : AT+ROLE=ROLE_CENTRAL\<CR+LF\>            | Answer(Return):OK |
| Input : AT+FSM=FSM_TRANS_USB_COM_BLE\<CR+LF\> | Answer(Return):OK |

5.给另一块 BLUNO 发送指令使其工作在“从机模式”（发送方法见教程1，指令功能见AT指令介绍）

|                                                   |                   |
| ------------------------------------------------- | ----------------- |
| Input : AT+ROLE=ROLE_PERIPHERAL\<CR+LF\>         | Answer(Return):OK |
| Input : AT+FSM=FSM_TRANS_USB_COM_BLE\<CR+LF\> | Answer(Return):OK |

6.关闭usb串口，将模块A的模式开关拨到NORM模式

### 串口透传测试

7\. 拔下再插上模块A和模块B的usb电源，等待两个Link的灯都亮起来。两边便建立了蓝牙串口通信.

8\. 通过串口工具coolterm 连接“主机模式”的BLUNO设备通过USB测试连接。

9\. 通过键盘向从机BLUNO发送信号，从机BLUNO板上 TX/RX LED将闪烁，你就可以测试两块板间是否能够通信了。

### 串口透�

10.断开coolterm 的串口连接，释放串口。

11.现在您就可以将Arduino程序通过蓝牙无线烧录到从机BLUNO中了。

12.传输速率：

`    主->从 2KB/s`
`    从->主 4KB/s`




## 升级BLUNO上的BLE固件（AT+VERSION查询版本）

**BLE固件升级后，之前的设置将会保留**

**如果你希望恢复初始设置的话，使用AT指令"AT+SETTING=DEFAULT"**

详见 [通过AT指令配置BLE设备](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno蓝牙4.0控制器_兼容Arduino#.E9.80.9A.E8.BF.87AT.E6.8C.87.E4.BB.A4.E9.85.8D.E7.BD.AEBLE.E8.AE.BE.E5.A4.87_2)

### V1.6及以前版本

如果使用的是1.7及其以上的版本,则可以跳到"V1.7及以后版本"章节

此方法可以用在 Windows xp, Windows 7 上，对于某些Windows 8 可能不兼容，表现为U盘不断连接，弹出。

1.按下Boot按钮后，插入usb线，供电后松开Boot按键，模块进入usb升级方式， pc上会弹出一个u盘

2.双击打开u盘，里边有两个文件，删除掉里边的bin文件，删除后，u盘会重启，重新进入u盘模式 ![BLUNO Firmware update](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BLUNO_update.PNG "BLUNO Firmware update")

3.再次弹出u盘后，将UBL2SBL.bin补丁文件([连接地址](https://raw.githubusercontent.com/DFRobot/BlunoBasicDemo/master/BLE%20Firmware/UBL2SBL.zip))拷贝到u盘中，完成后，系统自动重启，在安装完升级补丁之后，就可以按照V1.7的版本来更新固件了

### V1.7及以后版本

V1.7版本之后升级固件将会变得非常方便。 可以使用[DFRobot出品固件升级软件](http://www.dfrobot.com/image/data/DFR0267/Bluno%20Firmware%20Downloader/BlunoFWDownloaderV1.0%20windows.zip) ([DFRobot出品固件升级软件mac版本](http://www.dfrobot.com/image/data/DFR0267/Bluno%20Firmware%20Downloader/blunoFWDownloader%20mac%20v1.0.zip)) 一键升级固件。以下是软件的界面。 ![BLUNO Firmware update](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Bluno_down.jpg "BLUNO Firmware update") 界面简洁异常，非常方便。 更新步骤：
 一、按下BOOT按键不放。 
 二、插上USB电源。 
 三、Bluno进入双灯闪烁模式。 
 四、软件载入固件.bin 
 五、单击下载按键。




## 通过AT指令配置BLE设备

### 固件版本1.8及以后（查询版本号见AT指令）

固件1.8版本之后AT开关失效，进入AT指令模式需要先把右下角的调为**'没有换行符**'然后在串口监视器中输入“+++”，进入CMD模式即AT模式。

1.打开Arduino IDE

2.在菜单-》工具-》串口中选择正确的设备

3.开启串口监视器 (点击窗口的右上角的按键)

4.在两个下拉菜单中选择"No line ending"(①)和115200 baud（②）

5.在输入框中（③）输入"+++"，并点击发送键（④）

6.如果收到“Enter AT Mode”(⑤),就证明已经进入AT指令模式.

![Fig1: +++进去CMD模式](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BlunoATCommandEnter.png "Fig1: +++进去CMD模式")

7.在两个下拉菜单中选择"Both NL & CR"(①)和115200 baud（②）

8.在输入框中（③）输入AT指令，并点击发送键（④）

9.如果BLE配置成功，界面将会返回"OK"（⑤）

![Fig1: 输入AT指令，记得更改为Both NL & CR](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BlunoATcommand.png "Fig1: 输入AT指令，记得更改为Both NL & CR")

10.如果收到“ERROR CMD”,可以再发一遍。发送多次后如果还是“ERROR CMD”，你需要检查一下指令发送是否正确.(大写字母)

11.可以使用"AT+EXIT"来退出AT指令模式.

### 固件版本1.7及以前（查询版本号见AT指令）

1\. 将BLUNO的模式开关拨到AT，BLUNO进入AT指令模式

2\. 我们需要一个串口工具用来发送AT指令去配置BLE，常用的串口工具很多如Arduino IDE 串口监视器、CoolTerm等，这里我们选择Arduino IDE 串口监视器来演示

3\. 在菜单-》工具-》串口中选择正确的设备

4\. 开启串口监视器 (点击窗口的右上角的按键)

![Fig1: Arduino串口监视器](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BLUNO_arduino_at_setting.png "Fig1: Arduino串口监视器")

5\. 在两个下拉菜单中选择"Both NL & CR"(①)和115200 baud（②）

6\. 在输入框中（③）输入AT指令，并点击发送键（④）

7\. 如果BLE配置成功，界面将会返回"OK"（⑤）

8\. 如果收到“ERROR CMD”,可以再发一遍。发送多次后如果还是“ERROR CMD”，你需要检查一下指令发送是否正确。

9\. **将BLUNO模式开关拨到“NORM”进入串口透传模式**




### AT 指令列表

**\<CR+LF\> 即回车+换行，所有的AT指令都是以windows下的回车作为结束符**

**不要把“\<CR+LF\>”这几个字符当做AT指令的一部分**

**1. "AT+FSM" 设置BLE芯片工作模式**

|                                             |                                              |
| ------------------------------------------- | -------------------------------------------- |
| AT+FSM=FSM_TRANS_USB_COM_BLE\<CR+LF\>   | 设置USB转串口模式，开启BLE功能。                          |
| AT+FSM=FSM_HID_USB_COM_BLE_AT\<CR+LF\> | 设置USB转串口模式，开启BLE HID功能                       |
| AT+FSM=?\<CR+LF\>                           | 查询当前BLE芯片的工作模式（默认：FSM_TRANS_USB_COM_BLE） |




**2. "AT+ROLE" 设置BLE芯片主从机状态**

|                                   |                                         |
| --------------------------------- | --------------------------------------- |
| AT+ROLE=ROLE_CENTRAL\<CR+LF\>    | 设置BLE工作在主机状态下                           |
| AT+ROLE=ROLE_PERIPHERAL\<CR+LF\> | 设置BLE工作在从机状态下                           |
| AT+ROLE=?\<CR+LF\>                | 查询当前BLE芯片的主从机状态。 （默认值为ROLE_PERIPHERAL） |




**3. "AT+MIN_INTERVAL" 设置BLE芯片最小通信间隔，以毫秒为单位**

|                              |                        |
| ---------------------------- | ---------------------- |
| AT+MIN_INTERVAL=10\<CR+LF\> | 对于PC和Android，建议设为为10。  |
| AT+MIN_INTERVAL=20\<CR+LF\> | 对于iOS设备，建议设置为20。       |
| AT+MIN_INTERVAL=?\<CR+LF\>  | 查询当前BLE芯片的通信间隔。 默认值为10 |




**4. "AT+MAX_INTERVAL" 设置BLE芯片最大通信间隔，以毫秒为单位**

|                              |                        |
| ---------------------------- | ---------------------- |
| AT+MAX_INTERVAL=10\<CR+LF\> | 对于PC和Android，建议设为为10。  |
| AT+MAX_INTERVAL=40\<CR+LF\> | 对于iOS设备，建议设置为40。       |
| AT+MAX_INTERVAL=?\<CR+LF\>  | 查询当前BLE芯片的通信间隔。 默认值为10 |




**5. "AT+UART" 设置物理串口波特率**

|                         |                               |
| ----------------------- | ----------------------------- |
| AT+UART=115200\<CR+LF\> | 设置物理串口波特率为115200              |
| AT+UART=?\<CR+LF\>      | 查询当前BLE芯片物理串口的波特率。 默认值为115200 |




**6. "AT+BIND" 设置BLE芯片绑定蓝牙地址**

|                                 |                                     |
| ------------------------------- | ----------------------------------- |
| AT+BIND=0x0017ea9397e1\<CR+LF\> | 设置BLE芯片绑定的蓝牙地址为0x0017ea9397e1       |
| AT+BIND=?\<CR+LF\>              | 查询当前BLE芯片绑定蓝牙地址。 默认值为0x000000000000 |




**7. "AT+CMODE" 设置BLE芯片连接模式**

|                          |                                                |
| ------------------------ | ---------------------------------------------- |
| AT+CMODE=UNIQUE\<CR+LF\> | 设置连接模式为指定蓝牙地址连接模式（指定蓝牙地址由BIND命令设置，见"AT+BIND" ） |
| AT+CMODE=ANYONE\<CR+LF\> | 设置连接模式为任意蓝牙地址连接模式（不受BIND命令设置地址的约束，见"AT+BIND"）  |
| AT+CMODE=?\<CR+LF\>      | 查询当前BLE芯片连接模式。 默认值为ANYONE                      |




**8. "AT+MAC"查询BLE芯片MAC地址**

|                   |                |
| ----------------- | -------------- |
| AT+MAC=?\<CR+LF\> | 查询当前BLE芯片MAC地址 |




**9. "AT+NAME" 设置和查询当前设备名称**

|                            |                                      |
| -------------------------- | ------------------------------------ |
| AT+NAME=DF_Bluno\<CR+LF\> | 设置模块名称为“DF_Bluno”。ascii码形式，小于等于13字节 |
| AT+NAME=?\<CR+LF\>         | 查询当前模块名称， 默认值为Bluno                  |




**10. "AT+RESTART" 重启BLE芯片**

|                     |         |
| ------------------- | ------- |
| AT+RESTART\<CR+LF\> | 重启BLE芯片 |

**11. "AT+SETTING" 改变或恢复默认设置 (BLE firmware 1.6 新功能)**

|                                   |                                                                  |
| --------------------------------- | ---------------------------------------------------------------- |
| AT+SETTING=DEFAULT\<CR+LF\>       | 恢复初始设定，和“PERIPHERAL”初始设定相同                                       |
| AT+SETTING=DEFPERIPHERAL\<CR+LF\> | 恢复成从机模式的初始设定                                                     |
| AT+SETTING=DEFCENTRAL\<CR+LF\>    | 恢复成主机模式的初始设定                                                     |
| AT+SETTING=?\<CR+LF\>             | 询问初始设定 (默认: DEFPERIPHERAL). 如果使用了AT指令更改了一些设置，BLUNO将会回复 "UNKNOWN" |




**12. "AT+BLUNODEBUG" 控制蓝牙已连接状态下，BLE芯片串口接收到的数据是否通过usb串口打印出来。这样就可以通过Arduino的串口监视器得到BLUNO发送的串口数据(BLE firmware 1.6 新功能)**

|                            |                                                |
| -------------------------- | ---------------------------------------------- |
| AT+BLUNODEBUG=ON\<CR+LF\>  | 控制蓝牙已连接状态下，BLE芯片串口接收到的数据通过usb串口打印出来。           |
| AT+BLUNODEBUG=OFF\<CR+LF\> | 控制蓝牙已连接状态下，BLE芯片串口接收到的数据不通过usb串口打印出来。          |
| AT+BLUNODEBUG=?\<CR+LF\>   | 查询蓝牙已连接状态下，BLE芯片串口接收到的数据是否通过usb串口打印出来 (默认: ON) |




**13. "AT+USBDEBUG" 控制蓝牙数据是否通过USB口打印出来 (BLE firmware 1.6 新功能)**

|                          |                          |
| ------------------------ | ------------------------ |
| AT+USBDEBUG=ON\<CR+LF\>  | 开启蓝牙数据通过USB串口打印开关。       |
| AT+USBDEBUG=OFF\<CR+LF\> | 关闭蓝牙数据通过USB串口打印开关。       |
| AT+USBDEBUG=?\<CR+LF\>   | R查询当前蓝牙数据开关的状态 (默认: OFF) |


 **[关于BLUNO和BLE-LINK数据走向的问题](http://www.dfrobot.com.cn/community/thread-2098-1-1.html)** 

 **14. "AT+TXPOWER" 设置蓝牙发射功率. (BLE firmware 1.6 新功能)**

|                       |                          |
| --------------------- | ------------------------ |
| AT+TXPOWER=0\<CR+LF\> | 设置发设功率。 (4, 0, -6 或 -23) |
| AT+TXPOWER=?\<CR+LF\> | 查询当前发射功率 (默认: 0)         |




**15. "AT+IBEACONS" 是否开启iBeacons功能(BLE firmware 1.6 新功能)**

|                          |                          |
| ------------------------ | ------------------------ |
| AT+IBEACONS=ON\<CR+LF\>  | 开启ibeacons广播             |
| AT+IBEACONS=OFF\<CR+LF\> | 关闭ibeacons广播。            |
| AT+IBEACONS=?\<CR+LF\>   | 查询当前ibeacons广播的状态（默认：ON） |




**16. "AT+VERSION" 查看固件版本(BLE firmware 1.6 新功能)**

|                       |          |
| --------------------- | -------- |
| AT+VERSION=?\<CR+LF\> | 查看当前固件版本 |




**17. "AT+RSSI" 返回当前的RSSI值 (BLE firmware 1.6 新功能)**

|                    |                          |
| ------------------ | ------------------------ |
| AT+RSSI=?\<CR+LF\> | 返回当前的RSSI值(未连接状态下返回-000) |




**18. "AT+MAJOR" 设置iBeacons的MAJOR号 (BLE firmware 1.6 新功能)**

|                     |                                   |
| ------------------- | --------------------------------- |
| AT+MAJOR=0\<CR+LF\> | 设置iBeacons的MAJOR号为 "0". (0-65535) |
| AT+MAJOR=?\<CR+LF\> | 查询当前iBeacons的MAJOR号(默认： "0")      |




**19. "AT+MINOR" 设置iBeacons的MINOR号(BLE firmware 1.6 新功能)**

|                     |                                   |
| ------------------- | --------------------------------- |
| AT+MINOR=0\<CR+LF\> | 设置iBeacons的MINOR号为"0". (0-65535)  |
| AT+MINOR=?\<CR+LF\> | 查询当前iBeacons的MINOR号.(default "0") |




**20. "AT+PASSWORD" 设置和查询匹配后AT指令密码(BLE firmware 1.7 新功能)**

|                          |                            |
| ------------------------ | -------------------------- |
| AT+PASSWORD=?\<CR+LF\>   | 查询蓝牙匹配后AT指令密码（一般通过USB连接查询） |
| AT+PASSWORD=abc\<CR+LF\> | 设置蓝牙匹配后AT指令密码（一般通过USB连接设置） |




**21. "AT+EXIT" 退出AT指令模式(BLE firmware 1.8 新功能)**

|                  |          |
| ---------------- | -------- |
| AT+EXIT\<CR+LF\> | 退出AT指令模式 |




## 疑难解答

|                                 |
| ------------------------------- |
| 
**问：**常见的蓝牙4.0之间通信不正常的问题。 |

  -
    **答：**建议检查步骤：
    1 更新固件至最新版本；
    2 通过AT指令恢复出厂设置 (AT+SETTING=DEFAULT). （详见:[通过AT指令配置BLE设备](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno蓝牙4.0控制器_兼容Arduino#.E9.80.9A.E8.BF.87AT.E6.8C.87.E4.BB.A4.E9.85.8D.E7.BD.AEBLE.E8.AE.BE.E5.A4.87_2) ）
    3 注意代码中串口通信口是否正确，比如 Leonardo，程序中就应该用 Serial1.\*\*\*\*();而不是 Serial.\*\*\*\*();；
    4 检查蓝牙模块、程序代码等相关地方的通信波特率是否一致；（晶振频率为8MHz的控制板支持最大38400bps的波特率。）
    5 重新插拔电源。

|                                            |
| ------------------------------------------ |
| 
**问：**为什么我的手机连不上Bluno，即使可以连上，但也不能通信？ |

  -
    **答：**请检查您的手机是否在支持列表里边，[支持机型](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0267_Bluno%E8%93%9D%E7%89%994.0%E6%8E%A7%E5%88%B6%E5%99%A8_%E5%85%BC%E5%AE%B9Arduino#.E6.8A.80.E6.9C.AF.E5.8F.82.E6.95.B0)。另外，请使用APP内的Scan按钮扫描连接Bluno，连接不需要密码。不支持手机蓝牙设置界面、其他BLE APP连接。

|                                              |
| -------------------------------------------- |
| 
**问：**为什么我的手机找不到周围的Bluno以及其他从DF买的蓝牙设备？ |

  -
    '''答：请参照链接文章排查问题。[Romeo BLE could not be found.](http://www.dfrobot.com/forum/viewtopic.php?f=8&t=1516#p7644)

|                                                          |
| -------------------------------------------------------- |
| 
**问：**为什么我用Mega2560+BLE Link 和Bluno进行蓝牙无线更新程序总是失败？ |

  -
    **答：**
    1 如果您使用的是[Mega扩展板V2.4](http://www.dfrobot.com.cn/goods-195.html)，只能给Mega扩展板 COM0 口上的BLE link烧录程序，不能给其他BLE设备烧录。
    2 如果您使用的是[IO 传感器扩展板 V7.1](http://www.dfrobot.com.cn/goods-791.html), 请注意在无线烧录程序时，作为烧录器时应该将 开关置于Prog端，作为目标板应该置于Run端。
    3 检查BLE link在COM0的插槽上是否插反，BLE Link的USB口应该朝内。

|                            |
| -------------------------- |
| 
**问：**如何使用Ibeacon功能？ |

  -
    **答：**您可以在AT列表里找到相关指令开启/关闭Ibeacon功能，然后在应用市场上下载一款Ibeacon查询软件，就可以查询Ibeacon了，这时候Bluno就是一个Ibeacon标签。

|                                               |
| --------------------------------------------- |
| 
**问：**BLE 支持多联吗？我想用一个主机连接很多从机，请问最多能连几个？ |

  -
    **答：**Bluno不支持多联，但是可以通过不断地切换绑定从机，实现**多联**的思想。【[英文推荐阅读](http://www.dfrobot.com/forum/viewtopic.php?f=2&t=1532&p=7713#p7713)】

|                                                                           |
| ------------------------------------------------------------------------- |
| 
**问：**为什么我烧样例代码到Bluno中去，然后用Xcode编译了你们的开源代码，安到IOS设备上，收到的代码是乱码？该怎么解决？ |

  -
    **答：**由于蓝牙模块的波特率设置和代码中的波特率设置115200不一致，造成了乱码的问题。请用AT指令设置模块“AT+UART=115200”，或者将代码中的波特率改为您的Bluno上蓝牙的波特率。




|                                             |
| ------------------------------------------- |
| 
**问：**为什么bluno系列的蓝牙4.0产品无法连接蓝牙2.0的设备？ |

  -
    **答：**由于我们的Bluno系列为了实现极低的功耗，采用了单模蓝牙低功耗（Bluetooth Smart），硬件和软件上都做了优化，只能支持BLE，不支持连接蓝牙2.0设备。





|                                                                                        |
| -------------------------------------------------------------------------------------- |
| 
更多问题及有趣的应用，可以 [**访问论坛**](http://www.dfrobot.com.cn/community/forum.php) 进行查阅或发帖！ |




## bluno系列中各个板卡选择

1、bluno请选择Uno ![Fig1: Bluno](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Bluno.png "Fig1: Bluno") 2、Bluno Mega2560请选择Mega2560 ![Fig1: Mega2560](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/2560.png "Fig1: Mega2560") ![Fig1: Mega2560](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/mega2560.png "Fig1: Mega2560") 3、Bluno M3请选择Bluno M3 ![Fig1: Bluno M3](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BlunoM3.png "Fig1: Bluno M3")

## 更多

  - **推荐阅读**
      - [Project: BLE HID keyboard](http://www.dfrobot.com/forum/index.php?topic=19039.msg24726;topicseen#new)
      - [How do I know my Bluno is connected in code?](http://www.dfrobot.com/forum/viewtopic.php?f=2&t=1368#p7188)
      - [Bluno Beetle Simple Tutorial (With Explanatory Images)](http://www.dfrobot.com/index.php?route=DFblog/blog&id=283)
      - [PlainProtocol 简单版参考](http://www.dfrobot.com/community/dfrobot-wireless-communication-protocol-simple-version.html)
      - [PlainProtocol 进阶版参考](http://www.dfrobot.com/community/dfrobot-plain-communication-protocol-2.html)

<!-- end list -->

  - 资源链接
      - [BLUNO基础示例整合包](https://github.com/DFRobot/BlunoBasicDemo)
      - [安卓版控制软件goBle](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=23294&fromuid=724121)
      - [Arduino 示例代码](https://raw.githubusercontent.com/DFRobot/BlunoBasicDemo/master/Arduino/BlunoBasicDemo.ino)
      - [**Android** 应用程序](https://raw.githubusercontent.com/DFRobot/BlunoBasicDemo/master/Android/BlunoBasicDemo.apk)
      - [安卓 源代码](https://github.com/DFRobot/BlunoBasicDemo/tree/master/Android/BlunoBasicDemo)
      - 推荐的安卓系统：[BLE 安卓 4.3 ROMs (Cyanogenmod Stable version)](http://download.cyanogenmod.org/?type=stable)推荐使用10.2及以上版本
      - [**IOS** 源代码](https://github.com/DFRobot/BlunoBasicDemo/tree/master/IOS/BlunoBasicDemo)
      - [IOS 应用程序 App Store 链接](https://itunes.apple.com/us/app/wan-zhuan-bu-lu-nuo/id737793451?ls=1&mt=8)

<!-- end list -->

  - BLE 固件
      - [BLE 固件 Ver.1.9](https://github.com/DFRobot/BLE_firmware_V1.9) （点击查看最新版本固件，点击 “View Raw”完成下载）
      - [BLE 固件 Ver.1.8E 修复短时间内发送多个数据bug](http://www.dfrobot.com/image/data/TEL0073/BLE_FW_1.8e_14-05-13.rar)
      - [BLE 固件 Ver.1.7](http://www.dfrobot.com/image/data/DFR0267/Bluno%20v1.7%20firmware.zip)(过渡版本，烧录前请查看Readme文件)
      - [BLE 固件 Ver.1.6](http://www.dfrobot.com/image/data/DFR0267/BLUnoV1.6_ENC.zip)
      - [BLE 固件 Ver.1.4](http://www.dfrobot.com.cn/download/BLunoV1.4_ENC.zip)
      - [BLE 固件 Ver.1.3](http://www.dfrobot.com.cn/download/BLunoV1.3_ENC.rar)

<!-- end list -->

  - 其他
      - [**BLUNO** 原理图](http://www.dfrobot.com.cn/images/upload/File/DFR0267/20160908120344pnt54a.pdf)
      - [BLUNO与 **Accessory shield** 扩展板示例](http://wiki.dfrobot.com.cn/index.php?title=_SKU:DFR0270_Bluno_Accessory_Shield_%E6%89%A9%E5%B1%95%E6%9D%BF#BLUNO.E4.B8.8EAccessory_shield.E6.89.A9.E5.B1.95.E6.9D.BF.E7.A4.BA.E4.BE.8B)





  -
    ![shopping_car.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/shopping_car.png "shopping_car.png") [Bluno DFRobot商城购买链接](http://www.dfrobot.com.cn/goods-823.html) [Bluno主控器 小米特别版](http://www.dfrobot.com.cn/goods-869.html) [Bluno Accessory Shield 扩展板](http://www.dfrobot.com.cn/goods-825.html)


 [category: Product Manual](category__Product_Manual "wikilink") [category: MicroControllers](category__MicroControllers "wikilink") [category: Wireless](category__Wireless "wikilink") \<\!--Hidden Categories--\!\>

[category: Diagram](category__Diagram "wikilink") [category: DFRobot](category__DFRobot "wikilink") |}