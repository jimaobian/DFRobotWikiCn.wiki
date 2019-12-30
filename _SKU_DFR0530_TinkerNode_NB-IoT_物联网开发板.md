\[\[<File:产品样图.jpg>|\[<https://ProductLink> Product Name

Update/modify/delete Forbidden, 禁止更改本图，请更改图片名称新建图片,记得添加超链接

\]\]\]

## 简介

**TinkerNode NB-IoT物联网开发板**是ESP32平台的具有NB-IoT广域低功耗通信和GPS/BeiDou双星精确定位功能的四模低功耗物联网开发硬件平台，为广大创客和软硬件开发者提供NB-IoT项目开发与制作的全方位支持，一板玩转物联网。 

 开发板在不到一半手掌大的面积上集成了ESP32主控模组、NB-IoT/GNSS通信模组、RGB指示灯、按钮、电源管理系统等功能，并通过过孔焊盘引出如IIC、SPI、UART等所有常用的IO、通信接口和电源管脚，性能强悍，扩展性极强。最难得的是，**全球首创在开发板集成了专用的太阳能电源管理芯片和多电源管理电路**，可直接使用5V太阳能板给3.7V锂电池充电和系统供电，同时支持MPPT，最大化太阳能板的输出效率，实现系统在户外应用场景的不间断供电，免去定期充电维护的麻烦。而对于之前已经使用过ESP32平台（如：FireBeetle、掌控、乐鑫官方开发板等）的用户，可以方便地将之前的Arduino程序移植到这块新主控板，在尽享ESP32主控模组所有的强大功能和低功耗能力之余，还能根据我们所提供的丰富示例代码和不断更新的配套项目教程，加入NB-IoT通信和GNSS定位导航相关的代码，快速掌握与实现户外物联网项目的搭建。 


## 物联网与NB-IoT简介

**物联网（The Internet of things，IoT）**顾名思义，就是**物与物相连的互联网**。这有两层意思：第一，物联网的核心和基础仍然是互联网，是在互联网基础上的延伸和扩展的网络；第二，其用户端延伸和扩展到了任何物品与物品之间，进行信息交换和通信。 
 **窄带物联网（Narrow Band Internet of Things，NB-IoT）**是物联网领域一个新兴的技术，主要用于低移动性、小数据量、对时延不敏感的连接服务，其支持低功耗设备在网络中的数据传输，因此也是一种低功耗广域网（Low Power Wide Area Network，LPWAN）通信技术。相对于被逐渐淘汰的2G通信，NB-IoT具有三大优势:

  - **广覆盖**：海量链接的能力，在同一基站的情况下， NB-IoT 可以比现有无线技术提供 50\~100 倍的接入数。一个扇区能够支持，10 万个连接，设备成本与功耗有效降低，网络架构得到优化。
  - **大连接**：在同样的频段下， NB-IoT比现有的网络增益提升了 20 dB，相当于提升了 100 倍的覆盖面积。
  - **低功耗**：NB-IoT借助 PSM（Power Saving Mode，节电模式）和 eDRX（Extended Discontinuous Reception，超长非连续接收）可实现更长待机。




## 特性

  - 移动、电信、联通三大运营商NB-IoT全网通，广覆盖、大连接、低功耗
  - GPS/BeiDou双星精确定位，设备位置实时监控
  - 太阳能、锂电池、USB、6-24V供电，安全、高效、灵活的全方位电源管理
  - 支持5V太阳能板供电/充电，户外物联永不断电
  - ESP32双核低功耗主控，WiFi+BT4.0二合一
  - 内置8MB微型U盘，数据轻松记录与导出




## 应用场景

**NB-IoT原型开发**

  - 数据手册、原理图、底层驱动开源开放
  - 提供NB-IoT物联网专用卡进行开发与测试
  - 双星定位，进一步拓宽户外应用场景


 **户外物联网（NB-IoT+GPS/BeiDou）**

  - 太阳能自动气象/环境监控站
  - 车载GPS定位追踪器
  - 自动水电气抄表
  - 智能路灯管理
  - 共享单车


 **室内物联网（WiFi+BT4.0）**

  - 智能门锁
  - 室内环境监控
  - 照明自动化控制
  - WiFi智能控制网关




## 技术规格

**主控制器 乐鑫ESPRESSIF ESP32**

  - 处理器：Tensilica LX6双核处理器（一核处理高速连接；一核独立应用开发）
  - 主频：240MHz
  - SRAM：520KB
  - Flash：16MB
  - Wi-Fi标准：FCC/CE/TELEC/KCC
  - Wi-Fi协议：802.11 b/g/n/d/e/i/k/r (802.11n，速度高达150 Mbps)
  - 频率范围：2.4\~2.5 GHz
  - 蓝牙协议：符合蓝牙v4.2 BR/EDR和BLE标准
  - 蓝牙音频：CVSD和SBC音频低功耗：10uA
  - 频率范围：2.4\~2.5GHz
  - 深度休眠功耗：\<10uA @ RTC定时器+RTC存储器工作（仅ESP32芯片）




**NB-IoT通信模组 移远QUECTEL BC20**

  - 通信频段：B5/B8（移动、电信、联通NB-IoT全网通）
  - 传输速率：16.7 kbps（上行），25.5 kbps（下行）
  - GNSS导航定位系统：GPS/BeiDou（北斗）双星导航定位
  - 支持DFOTA差分固件升级
  - 深度休眠功耗：\<5uA @ Modem处于PSM，CPU处于深度休眠，GNSS关闭




**IO接口**

  - 通用数字I/O：5个
  - 模拟输入（12位）：2个
  - SPI：1个
  - I2C：1个
  - UART（兼容3.3V/5V）：1个




**电源管理**

  - USB：5V，供电数据二合一
  - 电池（BAT）：3.7V锂电�
  - 太阳能（SOLAR IN）：5V太阳能板
  - 外部供电（VIN）：6V - 24V
  - 最大充电电流：500mA
  - 集成3.7V锂电池充电功能，USB、太阳能、外部供电任一接口均可充电
  - 太阳能支持MPPT<sup>注1</sup>，最大化太阳能板利用率




**其它功能与特性**

  - 开发环境：支持Win7，Win10
  - 开发工具与语言：支持Arduino IDE，C/C++
  - RGB全彩状态指示灯
  - 电池、太阳能板、外部供电防反接（带反接指示LED）
  - 充电指示LED、自定义指示LED
  - 系统复位RST和设置SET按键
  - 自弹式防反插micro SIM卡座
  - u.FL外接天线接口：2个（NB-IoT外接PCB天线，GPS/BeiDou外接有源陶瓷天线）
  - 尺寸：65.0×31.0 mm
  - 重量：14g
  - 工作温度：-40℃\~+85℃




|                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------- |
| 

**注1**：采用恒定电压比例MPPT算法，与[DFR0559 太阳能电源管理模块5V](http://www.dfrobot.com.cn/goods-1700.html)使用相同主芯片方案，当使用太阳能板供电时，可最大化太阳能板的输出效率。 |

## 接口说明

![DFR0530_overview_new.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_overview_new.png "DFR0530_overview_new.png") 


## 系统原理框图

![DFR0530_BlockDiagram.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_BlockDiagram.png "DFR0530_BlockDiagram.png") 


## 快速使用

### 硬件连接

  - **连接NB-IoT天线**：将**PCB天线**（标有**GSM Band Antenna**）连接在开发板背面标有**NB**的u.FL天线连接座。

![DFR0530_GSM_Ant_connect.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_GSM_Ant_connect.png "DFR0530_GSM_Ant_connect.png") 


|                                                                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 
**注意**

**PCB天线**背后有3M双面胶，撕开保护层后可贴附于**非金属表面**，在**非金属箱体中**使用，如：水质监控站或太阳能气象站的塑料防水盒，项目制作常用的亚克力表面。但是**不能**贴附于**金属表面**或**在金属箱体中**使用，否则会严重影响信号质量。 |




  - **连接GNSS导航定位天线**：将**GPS/BeiDou陶瓷有源天线**连接在开发板背面标有**GNSS**的u.FL天线连接座。

![DFR0530_GPS_connect.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_GPS_connect.png "DFR0530_GPS_connect.png") 


  - **插入SIM卡**：将**NB-IoT物联网专用SIM卡**从大卡里取出，裁成micro SIM卡大小并插入开发板背面标有**MICRO-SIM**的SIM卡座中，当卡正确插到底后，会听到轻微的咔一声，SIM卡被扣住。SIM卡座具有防反接功能，当插卡方向不正确，卡座将无法插到底，也无法扣住SIM卡。


 ![SIM_card_type_insert.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SIM_card_type_insert.png "SIM_card_type_insert.png") 


  - **连接PC**：使用USB数据线将开发板与PC相连。




### 安装开发板驱动

  - **TinkerNode NB-IoT 物联网开发板**需要专用驱动程序，目前仅支持Windows系统（Win7、Win10）。点击下载[专用驱动程序](https://github.com/DFRobot/Wiki/raw/master/DFR0530/res/TinkerNode_SerialDriver.zip)，解压缩压缩包，双击驱动安装包**341dz_sign.exe**，如下图点击安装即可。


 ![DFR0530_QuickStart_DriverInstall.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_QuickStart_DriverInstall.png "DFR0530_QuickStart_DriverInstall.png") 


|                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------- |
| 
若安装驱动后，设备管理器中提示**Windows 无法验证此设备所需的驱动程序的数字签名**，[**点击查看解决方案**](https://zhidao.baidu.com/question/813699791877149052.html)。 |




  - 驱动安装好后，开发板会弹出一个容量未知的U盘，需要对该U盘格式化才能使用。如下图，右击该U盘，在弹出的菜单中单击**格式化...**


 ![DFR0530_QuickStart_UDisk1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_QuickStart_UDisk1.png "DFR0530_QuickStart_UDisk1.png") 


  - 在弹出的窗口中保持默认或如下配置（卷标可按自己的喜好进行配置），单击**开始**进行格式化，整个过程大约需要20s。


 ![DFR0530_QuickStart_UDisk2.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_QuickStart_UDisk2.png "DFR0530_QuickStart_UDisk2.png") 


  - 格式化完成后，点击**关闭**即可。可以看到一个大小约8MB的U盘，关于U盘更多详细说明参见[**微型U盘与Flash**](http://wiki.dfrobot.com.cn/index.php?title=_SKU:DFR0530_TinkerNode_NB-IoT_%E7%89%A9%E8%81%94%E7%BD%91%E5%BC%80%E5%8F%91%E6%9D%BF#.E5.BE.AE.E5.9E.8BU.E7.9B.98.E4.B8.8EFlash)


 ![DFR0530_Udisk.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_Udisk.png "DFR0530_Udisk.png") 


  - 下面将介绍在Arduino IDE中安装开发板的板卡驱动包。打开Arduino IDE，首先需要添加开发板驱动的下载地址。菜单栏中选择**File-\>Preferences**（或使用快捷键“ctrl+ ,”）。


 ![DFR0530_QuickStart_BSPLink0.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_QuickStart_BSPLink0.png "DFR0530_QuickStart_BSPLink0.png") 


  - 点击**Additional Boards Manager URLs**右边的小图标。


 ![DFR0530_QuickStart_BSPLink1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_QuickStart_BSPLink1.png "DFR0530_QuickStart_BSPLink1.png") 


  - 在弹出窗口的最后一行，如图复制开发板驱动的地址：**<http://download.dfrobot.top/TinkerNode-NB-IoT/package_TinkerNode-NB-IoT_index.json>**


 ![DFR0530_QuickStart_BSPLink2.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_QuickStart_BSPLink2.png "DFR0530_QuickStart_BSPLink2.png") 


  - 分别在**Additional Boards Manager URLs**和**Preferences**窗口点击**OK**确认。
  - 菜单栏中选择**Tools-\>Board-\>Boards Manager...**


 ![DFR0530_QuickStart_BSPInstall0.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_QuickStart_BSPInstall0.png "DFR0530_QuickStart_BSPInstall0.png") 


  - 弹出**Boards Manager**开发板管理器，管理器会自动更新板卡信息。


 ![DFR0530_QuickStart_BSPInstall1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_QuickStart_BSPInstall1.png "DFR0530_QuickStart_BSPInstall1.png") 


  - 等待更新完成后，搜索栏输入**TinkerNode**，选择**TinkerNode_NB-IoT**，选择最新版本的开发板驱动，单击**Install**安装驱动。


 ![DFR0530_QuickStart_BSPInstall2.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_QuickStart_BSPInstall2.png "DFR0530_QuickStart_BSPInstall2.png") 


  - 成功安装完成后会显示“INSTALLED”已安装，关闭该窗口即可。


 ![DFR0530_QuickStart_BSPInstall3.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_QuickStart_BSPInstall3.png "DFR0530_QuickStart_BSPInstall3.png") 


  - 菜单栏中选择**Tools-\>Board-\>TinkerNode NB-IoT (CH)**,此时可向开发板烧录程序或查看串口打印的数据。


 ![DFR0530_QuickStart_BSPInstall4.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_QuickStart_BSPInstall4.png "DFR0530_QuickStart_BSPInstall4.png") 


  - 开发板所有的相关样例代码，可在菜单栏中选择**File-\>Examples-\>Examples for TinkerNode NB-IoT (CH)**，其中DFRobot_NBIoT目录中为开发板专用的样例代码，**NB-IoT、GNSS、MQTT低功耗收发、RGB灯光控制、数据记录仪datalogger等功能**的样例代码均在此，其它目录为ESP32的通用样例代码，用户可通过这些通用样例学习掌握ESP32的各类基本功能与应用开发。


 ![DFR0530_QuickStart_ExampleCode.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_QuickStart_ExampleCode.png "DFR0530_QuickStart_ExampleCode.png") 


### 运行出厂默认程序

  - 开发板在出厂前已烧录程序，便于用户体验与验证开发板的主要功能。程序包括下面功能，短按SET在下面7种模式中循环切换，长按SET打开/关闭该功能：

1\.**RGB七彩变换**：上电默认运行。板载RGB灯进行七彩变换，可验证RGB是否正常显示。 2.**NB-IoT信号测试**：RGB指示灯**白色**。自动尝试连接NB-IoT网络，并串口打印各类联网信息和当前NB-IoT信号强度（单位：dBm）,同时通过RGB灯的闪烁频率来表示三种信号强度。弱-\>爆闪（0.1s亮，2.9s灭），中-\>慢闪（1s亮，1s灭），强-\>快闪（0.1s亮，0.1s灭）。 
 ![DFR0530_NB_signal.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_NB_signal.png "DFR0530_NB_signal.png") 
 3.**NB-IoT AT指令串口透传**：RGB指示灯**紫色**。用户可使用Arduino IDE自带的**串口监视器**或第三方的串口助手向开发板输入AT指令，该指令将会通过ESP32透传至NB-IoT通信模组BC20，可使用注释中提供的常用AT指令对BC20进行测试。完整的AT指令可参考该文档最后的附件“BC20软硬件开发资料”包中的相关用户手册。 
 ![DFR0530_NB_AT.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_NB_AT.png "DFR0530_NB_AT.png") 
 4.**WiFi信号扫描**：RGB指示灯**黄色**。每隔5s扫描并打印当前环境的WiFi信号及其相应的信号强度。 
 ![DFR0530_wifi_scan.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_wifi_scan.png "DFR0530_wifi_scan.png") 
 5.**WiFi连接**：RGB指示灯**绿色**。用户可根据提示，在**串口监视器**，输入WiFi SSID（WiFi名）和密码以连接相应的WiFi信号，若SSID或密码任一输入错误，连接会超时，程序会要求重新输入SSID或密码。**若WiFi成功连接，ESP32会利用网络服务器校准RTC，并每秒打印一次日期和时间。** 
 ![DFR0530_wifi_connection.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_wifi_connection.png "DFR0530_wifi_connection.png") 
 6.**蓝牙BLE透传**：RGB指示灯**蓝色**。程序广播**TinkerNode NB-IoT(0xXXXX)**蓝牙信号，其中**XXXX**为随机的十六进制数，用于与其它蓝牙信号作区别。用户可使用第三方的手机APP**BLE蓝牙串口助手**连上该蓝牙信号，即可与开发板通过蓝牙进行串口透传通信。**当开发板收到字符“1”时，指示灯L点亮；收到字符“0”时，指示灯L熄灭，接收到的其它字符将会打印到串口监控器上。** 
 ![DFR0530_BLE.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_BLE.png "DFR0530_BLE.png") 
 ![DFR0530_BLE_app.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_BLE_app.png "DFR0530_BLE_app.png") 


|                                                    |
| -------------------------------------------------- |
| 
**注意**

使用手机系统自带的蓝牙信号搜索功能无法搜出蓝牙信号。 |

7\.**GNSS定位**：RGB指示灯**青色**。程序通过串口打印所有GNSS定位和卫星信息，如当地时间，经纬度，所使用的卫星等信息。首次获取GNSS定位信号通常需要30s以上，请耐心等待。 


|                                                                                |
| ------------------------------------------------------------------------------ |
| 
**注意**

**GPS/BeiDou陶瓷有源天线**的陶瓷面应该面向天空，尽可能在室外使用，否则无法获取有效的定位信息。 |


 ![DFR0530_GNSS.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_GNSS.png "DFR0530_GNSS.png") 


|                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 
**注意**

每次按SET切换到下一个功能，该功能都默认处于关闭状态（无论之前是否打开过），需要再长按SET才能开启该功能。

如果需要重新烧录该程序，可以在菜单栏的**文件-\>示例-\>DFRobot_NBIOT-\>Default_Run**中找到该程序。 |

## 详细说明

### 电源管理

开发板支持四种供电方式：**太阳能（SOLAR）、锂电池（BAT）、USB、6-24V外部供电（VIN）**，提供安全、高效、灵活的全方位电源管理（详情可参考[**系统原理框图**](http://wiki.dfrobot.com.cn/index.php?title=_SKU:DFR0530_TinkerNode_NB-IoT_%E7%89%A9%E8%81%94%E7%BD%91%E5%BC%80%E5%8F%91%E6%9D%BF#.E7.B3.BB.E7.BB.9F.E5.8E.9F.E7.90.86.E6.A1.86.E5.9B.BE)），具有以下特性：

  - **锂电池充电**：**太阳能、USB或外部供电**三种方式均可为锂电池提供最高**500mA**的充电电流。**充电时，充电指示灯CHG红灯点亮，充满时CHG绿灯点亮，红灯熄灭。**当由其它方式供电且未连接电池时，CHG红灯常亮（绿灯熄灭），此为正常现象，并非充电指示灯故障。当仅使用太阳能板供电时，可最大化太阳能板的输出效率。
  - **防反接**：**太阳能、锂电池和外部供电**的接口都具有防反接功能。当供电正负极接反，相应的保护电路被激活，橘黄色反接指示灯**REV SOLAR、REV BAT、REV VIN**被分别点亮。
  - **供电优先级**：四种供电方式有各自的优先级，外部供电 \> USB \> 太阳能 \> 电池。例如：当四种供电全部接入时，系统优先使用外部供电对电池进行充电同时给主控板进行供电；当断开外部供电，系统自动切换为USB为电池和主板供电；当进一步断开USB时，系统自动切换为太阳能板供电；断开太阳能板，则自动切换为电池供电。切换过程不会导致系统断电。


 ![DFR0530_PowerConnect.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_PowerConnect.png "DFR0530_PowerConnect.png") 


  - 外部供电与太阳能供电接口的正负极标注位于板背。


 ![DFR0530_VIN_connnect.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_VIN_connnect.png "DFR0530_VIN_connnect.png") 


|                                                                                                                                                                                                                                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 
**注意**

受限于低功耗设计，只有当使用到**外部供电或USB**为系统供电时，标有**5V**的过孔焊盘输出5V，RGB指示灯可用。否则仅使用**太阳能或电池**供电时，标有**5V**的过孔焊盘输出约为4.2V或电池电压，**RGB指示灯不可用**。

只能使用标称电压为5V的太阳能板接入太阳接线端，更大额定电压的太阳能板极有可能永久损坏充电芯片。

**当使用太阳能板为系统供电时，强烈建议同时连上锂电池**。因为太阳能受天气与光照不稳定影响，供电的也会变得不稳定，极有可能导致系统无法正常启动或稳定工作。使用锂电池供电作为缓冲，可解决这个问题。 |

### 天线

开发板的WiFi和Bluetooth通信使用PCB板载天线，而NB-IoT通信和GNSS定位功能需要外接天线。用户可使用产品包装中所提供的天线，也可额外购买兼容的外接天线以进一步增强收发信号的能力或作为备用。 


**NB-IoT天线**

  - 开发板支持B5/B8这两个频段的NB-IoT通信，而目前国内移动、电信、联通三大运营商NB-IoT也主要运行在在这两个频段，具体参数如下：




|        |          |                    |                    |           |
| ------ | -------- | ------------------ | ------------------ | --------- |
| **频段** | **中心频率** | **上行频率**           | **下行频率**           | **运营商**   |
| B5     | 850 MHz  | 824 MHz \~ 849 MHz | 869 MHz \~ 894 MHz | 中国电信      |
| B8     | 900MHz   | 880 MHz \~ 915 MHz | 925 MHz \~ 960 MHz | 中国移动、中国联通 |

**国内NB-IoT主要运营商与通信频段**




  - 用户可使用覆盖B5/B8频段（即**工作频率在824MHz\~960MHz**）的PCB天线（产品附送）、FPC柔性PCB天线、弹簧天线、胶棒天线等各类天线，通常用于2G/GSM/GPRS蜂窝通信的天线也可用于NB-IoT通信（只要工作频率覆盖B5/B8频段），需要注意天线的接头为**1代 IPEX接头**。




**GNSS天线**

  - 开发板支持GPS/BeiDou（北斗）双星定位导航，具体参数如下：

|            |                     |
| ---------- | ------------------- |
| **定位系统**   | **接收频段**            |
| GPS        | L1 C/A 1575.42 MHz  |
| BeiDou（北斗） | B1 C/A 1561.098 MHz |

**GNSS通信频段**

  - 用户可使用有源GPS/BeiDou（北斗）双频陶瓷天线（产品附送），也可使用单频的有源GPS或BeiDou（北斗）陶瓷天线，需要注意天线的接头为**1代 IPEX接头**。
  - 建议使用**正方形的右旋圆极化有源陶瓷天线**，以便和卫星信号极化匹配，获得更好的信号。陶瓷天线形状为**正方形的为右旋圆极化，长方形为线极化**。
  - **不建议使用无源天线**。无源天线需要配合LNA放大器来提高接收信号的强度，而开发板并未搭载LNA放大器。

### SIM卡

NB-IoT通信需要专用的**NB-IoT物联网SIM卡**，如手机SIM卡，4G物联网卡等其它类型的SIM卡**无法代替**。目前产品包装内包含有一张**中国联通NB-IoT物联网专用SIM卡**，包含一份**年度基础套餐**，插入NB-IoT开发板或通信模组内即可使用，若流量满足不了使用需求，可通过充值**月度流量包**增加当月流量。后续将会推出更多运营商的NB-IoT物联网专用SIM卡供用户选择。联通NB-IoT SIM卡资费情况如下表： 


|                         |                  |         |        |                                                                                                                                                                            |
| ----------------------- | ---------------- | ------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **套餐**                  | **流量**           | **有效期** | **资费** | **备注**                                                                                                                                                                     |
| 年度基础套餐（续费，必需）           | 30 MB/月×12=360MB | 360天    | 12元    | 1.有效期自激活之日(首次成功通信)起开始计算，共360天。
2.每30天为一个月度结算周期，每月流量不累计到下个月，超量停机，直到下个月度结算周期或充值月度流量包恢复。
3.360天到期后自动停机，续费**年度基础套餐**自动恢复开通。
4.有效期结束前续费**年度基础套餐**，下一年可不停机无缝继续使用。 |
| 月度流量包（可选）               | 30M/个            | 30天     | 3元     | 1.有效期自充值当天开始计算
2.随充随用，可无限叠加。
3.仅在年度基础套餐有效期内使用。                                                                                                                   |
| 中国联通NB-IoT物联网专用SIM卡（补卡） | 30 MB/月×12=360MB | 360天    | 15元    | 1.需要联系客服核实信息方可购买，不单独销售。                                                                                                                                                    |

**NB-IoT物联网专用卡资费**




|                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 
**注意**

根据国家工业和信息化部等六部门要求，为有效防范和打击通讯信息诈骗，所有NB-IoT物联网专用SIM卡均具有**机卡绑定功能，不可取消**。

SIM卡插入设备，**首次上电（与基站）成功通信即视为激活且与通信模组绑定（机卡绑定），开始年度计费周期（360天）**。

2G/3G/4G手机SIM卡或大流量物联网卡**无法**代替用于NB-IoT设备。

物联网SIM卡不能用于**手机、平板、2G/3G/4G模组等非NB-IoT设备**，否则会导致**SIM卡停机**。

2G/3G/4G手机SIM卡或大流量物联网卡**无法**代替用于NB-IoT设备。

已机卡绑定的SIM卡若被插入其它设备内进行通信（无论是否为NB-IoT设备），会导致**SIM卡停机**。

物联网SIM卡仅能数据传输，**无语音通信和短信功能**。 |




  - 用户可通过如下方法自助查询SIM流量使用情况和对SIM卡进行充值。
  - 微信搜索并关注公众号“DF物联网”。

![DFR0530_SIM_wechat_watch.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_SIM_wechat_watch.jpg "DFR0530_SIM_wechat_watch.jpg")

  - 如需要查询SIM卡流量使用情况，点击左下方的**流量查询**。需要充值续费，点击中间的**流量充值**

![DFR0530_SIM_wechat_page.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_SIM_wechat_page.jpg "DFR0530_SIM_wechat_page.jpg")

  - 无论是查询流量或是充值，均需要输入SIM卡。既可手工输入19位ICCID卡号（卡壳和SIM卡背面上各有一个），也可以根据提示扫描卡壳背面上的条码，自动输入ICCID卡号。完成后点击**确定**。

![DFR0530_SIM_scan.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_SIM_scan.jpg "DFR0530_SIM_scan.jpg")

  - 在**流量查询**页面可以查询到当前**SIM卡状态（设备状态：已激活或已停机），有效截止日期，总流量和已用流量**。

![DFR0530_SIM_traffic_check.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_SIM_traffic_check.jpg "DFR0530_SIM_traffic_check.jpg")

  - 在**流量充值**页面可以选择充值的套餐，充值目前仅支持**微信支付**。

![DFR0530_SIM_TopUp.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_SIM_TopUp.jpg "DFR0530_SIM_TopUp.jpg")

### 通信接口

开发板通过左右两侧的10P过孔焊盘引出外部通信和供电的接口，便于用户的项目制作与原型开发，各管脚功能详见[接口说明图](http://wiki.dfrobot.com.cn/index.php?title=_SKU:DFR0530_TinkerNode_NB-IoT_%E7%89%A9%E8%81%94%E7%BD%91%E5%BC%80%E5%8F%91%E6%9D%BF#.E6.8E.A5.E5.8F.A3.E8.AF.B4.E6.98.8E)。 
 ![DFR0530_Pinout_com.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_Pinout_com.png "DFR0530_Pinout_com.png") 
 **通用IO**

  - D0\~D4，共5个，3.3V电平。其中D3（IO13）与SET按钮相连并通过10K电阻上拉至3.3V，D4（IO2）通过2K电阻与蓝色LED L的阳极相连（高电平点亮）。
  - 所有通信IO：A0\~A1，D0\~D4，SCL，SDA，MISO，MOSI，SCK，TXD，RXD接口均可作为通用IO进行调用。其中D0\~D4既可使用Arduino兼容的管脚号进行调用，也可使用物理管脚号进行调用。例如，标有D4的管脚，对应物理管脚号为IO2，可使用如下两种方法进行调用。下方样例通过将D4（IO2）拉高或者拉低，让板载的蓝色LED L以1s亮，1s灭的方式闪烁。

<!-- end list -->

    #define PIN_IO 2        //使用物理管脚号
    //#define PIN_IO D4     //使用Arduino兼容的管脚号

    void setup() {
      pinMode(PIN_IO, OUTPUT);
    }

    void loop() {
      digitalWrite(LED_BUILTIN, HIGH);
      delay(1000);
      digitalWrite(LED_BUILTIN, LOW);
      delay(1000);
    }

  - 除D0\~D4外的IO在作为通用IO调用时，只能使用物理管脚号进行调用。
  - A0（IO36）和A1(IO39)作为通用IO调用时，仅能作为输入，不能输出。

**模拟输入**

  - A0（IO36）和A1(IO39)，共2个，输入范围0-3.3V。调用方式如下：

<!-- end list -->

    //使用A0或A1调用模拟输入管脚
    #define ANALOG_IN_PIN0    A0
    #define ANALOG_IN_PIN1    A1
    #define VREF              3.3     //参考电压为3.3V
    #define ADC_RESOLUTION    4096    //与Arduino UNO10位ADC不同，ESP32主控ADC为12位

    uint16_t analogVal0, analogVal1;
    float  volt0, volt1;

    void setup() {
      Serial.begin(115200);
    }

    void loop() {
      //使用anlogRead函数读取模拟管脚
      analogVal0 = analogRead(ANALOG_IN_PIN0);
      analogVal1 = analogRead(ANALOG_IN_PIN1);

      volt0 = VREF / ADC_RESOLUTION * analogVal0;
      volt1 = VREF / ADC_RESOLUTION * analogVal1;

      Serial.print("A0 ADC Val:");
      Serial.println(analogVal0);
      Serial.print("A0 Voltage:");
      Serial.print(volt0);
      Serial.println(" V");

      Serial.print("A1 ADC Val:");
      Serial.println(analogVal1);
      Serial.print("A1 Voltage:");
      Serial.print(volt1);
      Serial.println(" V");

      Serial.println();

      delay(1000);
    }

**数字通信接口**

  - I2C，SPI和UART，各1个，3.3V电平。
  - I2C和SPI使用方法与Arduino兼容，接线连好后可直接使用相应Arduino的驱动代码，无需修改。
  - UART经过5V电平兼容设计，可与Arduino等5V主控系统或5V电平的传感器、执行器进行通信。UART通过**Serial2**进行调用，具体使用方式通过下方样例展示：实现PC与外部设备（单片机，通信模组，传感器等）的数据通过UART双向透传：

<!-- end list -->

    void setup() {
      //与PC通信通过USB转UART，使用Serial进行调用
      Serial.begin(115200);
      //开发板上标有TXD和RXD的串口UART使用Serial2进行调用
      Serial2.begin(115200);
    }

    void loop() {
      if (Serial.available()) {
        Serial2.write(Serial.read());
      }
      if (Serial2.available()) {
        Serial.write(Serial2.read());
      }
    }

### 微型U盘与Flash

开发板利用板载Flash，在连接PC时将会弹出一个约8MB的微型U盘（首次使用需要格式化，详见[**快速使用指南-\>安装开发板驱动**](http://wiki.dfrobot.com.cn/index.php?title=_SKU:DFR0530_TinkerNode_NB-IoT_%E7%89%A9%E8%81%94%E7%BD%91%E5%BC%80%E5%8F%91%E6%9D%BF#.E5.AE.89.E8.A3.85.E5.BC.80.E5.8F.91.E6.9D.BF.E9.A9.B1.E5.8A.A8)），用户可以与普通U盘一样对该U盘进行文件操作，便于与开发板的数据交换。这种方式可将开发板记录的数据方便地通过CSV文件导出到PC，并制作数据图表，也可以方便地将PC上的数据导入U盘，供开发板利用。 
 ![DFR0530_Udisk.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_Udisk.png "DFR0530_Udisk.png") 


|                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 
**注意**

当使用USB与PC连接时，请等待U盘正常弹出后，再对开发板烧录程序，也只有U盘弹出后，程序才会开始正常运行。

**关于Flash的容量**：16MB Flash这里指16MB×8bit，即16MB=16384KB=16777216B，与硬盘的计算方式1MB=1000KB，1KB=1000B不同。其中8MB用于U盘功能，剩下约8MB用于程序代码。由于烧录机制，8MB程序代码空间会被分成两部分，均约为3.9MB，烧录时，会先在其中一部分烧录，完成后再复制到另外一部分运行，因此**实际程序可用空间约为3.9MB**。

**传输速度**：由于读写微型U盘的文件经过USB转UART芯片的转换，传输速度受UART接口与转接芯片的性能限制，速度较慢。目前写入速度约为3KB/s，读取速度约为30KB/s，今后将会通过更新固件方式进一步提高读写速度。 |




## 固件烧录

开发板使用CH552用于USB转UART和U盘功能，目前操作系统仅支持Windows（Win7，Win10）。后续为了支持更多的操作系统（如：Linux和 MAC OS）、优化使用体验和新增功能，将会不定期推出新版固件，用户可按照下述方法将最新版固件烧录至开发板：

  - 点击下载[CH552固件烧录程序](https://github.com/DFRobot/Wiki/raw/master/DFR0530/res/WCHISPTool.zip)，解压缩压缩包，双击驱动安装包**WCHISPTool_Setup.exe**，按照提示进行安装即可。
  - 打开**WCHISPTool（目前版本为V2.60）**，如下图依次进行选择操作

<!-- end list -->

1.  点击**8位CH55X系列**标签
2.  **芯片型号**选择**CH552**
3.  点击下载[最新版CH552固件V0.0.8](https://github.com/DFRobot/Wiki/raw/master/DFR0530/CH552_Firmware/CH552V0.0.8.zip)，解压缩压缩包。**用户程序文件**选择解压缩出来的以**.hex为后缀的固件**。下载配置如下图保持默认。
4.  **在确保开发板完全断电的状态下，如图示短接开发板中的两个测试点，然后使用USB线连接开发板和PC上电**，程序会自动检测到CH552（检测到了以后，可断开测试点的短接），**USB设备列表**会弹出类似如下图字样，左下角显示“Linked Device is:CH552”。
5.  点击“下载”开始烧录固件。
6.  下载记录会显示下载进度，一般会在2s内完成固件烧录。


 ![DFR0530_CH552_FirmwareInstall0.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_CH552_FirmwareInstall0.png "DFR0530_CH552_FirmwareInstall0.png") 
 ![DFR0530_CH552_FirmwareInstall1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_CH552_FirmwareInstall1.png "DFR0530_CH552_FirmwareInstall1.png") 


  - 重新上电后即可正常使用。




## 常见问题

|                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------- |
| 
'''Q1. '''是否可以直接通过过孔焊盘的5V或3V3对开版板进行供电？
![DFR0530_QA1_1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0530_QA1_1.png "DFR0530_QA1_1.png") |

  -
    '''A. '''

<!-- end list -->

  - 标有3V3的焊盘**不能**作为供电输入，作为对外供电输出的驱动能力约为1A。作为替代可在标有BAT的焊盘上为系统供电，输入电压范围3V3-5.5V，需要注意由于BAT与电池输入端的正极直接相连，**如果使用BAT作为供电输入，必需先断开其它所有的电源供电方式外部供电、USB、太阳能和电池，否则可能损坏电源系统。**
  - 标有5V的焊盘**可以**作为供电输入，**但必需先断开USB和外部供电，太阳能和电池供电可正常同时接入**，此时5V替代USB和外部供电为电池充电，同时为系统供电。




|                                        |
| -------------------------------------- |
| 
'''Q2. '''可以边冲边放吗？（太阳能、外部供电、USB） |

  -
    '''A. '''可以。




|                                                                   |
| ----------------------------------------------------------------- |
| 
'''Q3. '''CH341驱动安装后，设备管理器中提示“Windows 无法验证此设备所需的驱动程序的数字签名”。 |

  -
    '''A. '''禁用Windows系统的数字签名认证，点击查看[解决方案](https://zhidao.baidu.com/question/813699791877149052.html)




|                                                   |
| ------------------------------------------------- |
| 
'''Q4. '''使用适配器通过USB口进行外部供电时，TinkerNode不工作。 |

  -
    '''A. '''由于部分适配器内部会借助D+、D-区分设备类型，从而导致TinkerNode会卡在等待U盘加载的步骤，无法正常工作。推荐需要外部供电时，使用VIN接线柱，或使用只能供电（不包含“D+D-”数据线）的USB线。




|                                                                                        |
| -------------------------------------------------------------------------------------- |
| 
更多问题及有趣的应用，可以 [**访问论坛**](http://www.dfrobot.com.cn/community/forum.php) 进行查阅或发帖。 |




## 更多

  - [原理图](https://github.com/DFRobot/Wiki/raw/master/DFR0530/res/DFR0530%20_V1.0_%20Schematic.pdf)
  - [尺寸图](https://github.com/DFRobot/Wiki/raw/master/DFR0530/res/DFR0530%20_V1.0_%20Layout%20with%20dimension.pdf)
  - [ESP32芯片与模组数据手册](https://github.com/DFRobot/Wiki/raw/master/DFR0530/res/ESP32_Datasheet.zip)
  - [BC20软硬件开发资料](https://github.com/DFRobot/Wiki/raw/master/DFR0530/res/BC20_Datasheet.zip)
  - [CN3065太阳能充电管理](https://github.com/DFRobot/Wiki/raw/master/DFR0530/res/DSC-CN3065.pdf)
  - [CH552 USB转UART与U盘](https://github.com/DFRobot/Wiki/raw/master/DFR0530/res/CH551_CH552.PDF)
  - [MP2315外部输入DC-DC降压](https://github.com/DFRobot/Wiki/raw/master/DFR0530/res/MP2315GJ-Z.pdf)
  - [开发板专用驱动](https://github.com/DFRobot/Wiki/raw/master/DFR0530/res/TinkerNode_SerialDriver.zip)
  - [CH552固件烧录程序](https://github.com/DFRobot/Wiki/raw/master/DFR0530/res/WCHISPTool.zip)
  - [CH552固件V0.0.8（最新）](https://github.com/DFRobot/Wiki/raw/master/DFR0530/CH552_Firmware/CH552V0.0.8.zip)
  - [其它CH552固件版本](https://github.com/DFRobot/Wiki/tree/master/DFR0530/CH552_Firmware)


 ![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") [DFRobot商城购买链接](http://www.dfrobot.com.cn/index.php)