![LattePanda V1.0](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/LattePanda_V1.jpg "LattePanda V1.0")

## 设备开机

### 概述

LattePanda（拿铁熊猫）一代，下文简称为LattePanda，具备两个电源接口：一个是常用的microUSB接口；另一个是5V/GND排针，板子上印有“CN2”白色字样。

  - microUSB接口更适用于桌面开发场景
  - CN2排针接口更适用于空间有限的嵌入式应用，可以给整个系统提供更稳定、更强的电源(比如同时给传感器系统提供足够的电流，如3\~4A)。
  - LattePanda满载时，消耗的电流大约是1.6A。然而，LattePanda在启动操作系统时，峰值电流大约有2A。

### 所需硬件

1.  USB电源适配器，2A电流输出
2.  优质microUSB连接线(可以传输2A电流)
3.  HDMI连接线
4.  散热片或冷却风扇(推荐使用风扇)
5.  其他所需的常用设备:

<!-- end list -->

  -

      -
        1.带HDMI接口的显示器，或者[LattePanda MIPI显示屏](http://www.dfrobot.com.cn/goods-1528.html)。
        2.键盘、鼠标

<!-- end list -->

  - 本产品不含电源适配器与USB连接线，您可以从我们的[在线商城](http://www.dfrobot.com.cn/index.php)或者其他电子元件零售商选购合适的电源适配器与USB连接线。推荐使用LattePanda官方推荐的[5V 2A USB电源适配器](http://www.dfrobot.com.cn/goods-889.html)与[MicroUSB 数据线](http://www.dfrobot.com.cn/goods-1387.html)，以确保您能够顺利的上手操作，避免不必要的麻烦。

|                                                                                                                                                                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 
**注意：**

我们注意到，市面上有很多的劣质USB适配器或者低质量的USB连接线，虽然它们的规格上标有2A电流，但实际上是不能提供或者传输2A电流的！

根据我们的经验，在大多数情况下，这些劣质USB适配器或者低质量的USB连接线会导致用户第一次不能正常启动LattePanda。

因此，请认真检查这些适配器或连接线，确保他们都是达标的。如果LattePanda出现启动异常，请尝试更换USB适配器或USB连接线。 |

### 开机启动

准备工作完成后，请按照以下的几个步骤进行操作，进行LattePanda的开机。
 1.把USB连接线的USB口连接到USB电源适配器，然后把USB连接线的microUSB口连接到LattePanda的microUSB口上(紧靠SD卡插座)。

|                                                                                 |
| ------------------------------------------------------------------------------- |
| 
如果你使用的是[7英寸触摸屏](http://www.dfrobot.com.cn/goods-1383.html),请先连接好排线，再上电开机！ |

![Plug-USB.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Plug-USB.jpg "Plug-USB.jpg") 2.连接好后，您应该能看到电路板底部的红色LED指示灯亮起，表示LattePanda正在初始化。耐心等待几秒钟，直到红色LED指示灯熄灭。

|                                           |
| ----------------------------------------- |
| 
系统运行时，请勿拔下电源线(如果红色LED亮起，则表示系统正在运行)！ |

![6W4A0109.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/6W4A0109.jpg "6W4A0109.jpg") 3.当红色LED指示灯熄灭后，按住电源按钮一秒钟以上，LattePanda就开机了，此时您应该看到LED指示灯再次亮起。 ![6W4A0106.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/6W4A0106.jpg "6W4A0106.jpg") 上述完整的过程就像打开一台新电脑一样！然后它就开始工作了！

### 其他供电方式

当您想使用DC-DC适配器或通用直流稳压电源为系统供电时，CN2排针(位于microUSB接口旁边)将是最适合的接口，搭配[电源转接头](http://www.dfrobot.com.cn/goods-569.html)和杜邦线即可使用。请参阅论坛上的这篇文章，以了解更多信息([英文链接](http://www.lattepanda.com/forum/viewtopic.php?f=10&t=797))。

## 设备联网

### 连接到WIFI

1.安装WIFI天线：把WIFI天线的圆形金属端插入到天线接口上。天线接口在LattePanda主板的GPIO排母的旁边，标有“ANT”字样。 ![Lattepanda_install_ANT.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Lattepanda_install_ANT.jpg "Lattepanda_install_ANT.jpg") 2.在Windows系统中，单击屏幕右下角的系统托盘中的WIFI图标，选择需要的连接的WIFI信号。按照向导设置连接即可。

|                                                       |
| ----------------------------------------------------- |
| 
弱的WIFI信号可能会导致连接失败。请检查天线是否正确连接到主板，并确保WIFI网络正常可用。 |

### 连接到有线网络

LattePanda支持WIFI，也支持有线网络。LattePanda主板上有一个RJ45网络接口，将您的网线连接到LattePanda主板上的网口即可。

## 外围接口

LattePanda兼容各种外围设备。您可以将USB设备，如闪存盘、鼠标、键盘、摄像头等，连接到USB 3.0和2.0端口。SD卡插槽支持迷你SD卡(TF卡)，作为外部存储器。通过3.5毫米音频接口，LattePanda的音频就能输出到外部扬声器。LattePanda板载了Arduino协处理器，具有即插即用的3针排针接口和GPIO排母，支持5V供电的传感器和执行器。这些特性，使得LattePanda能够与物理世界进行各种交互。 ![LattePanda_Connector.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/LattePanda_Connector.png "LattePanda_Connector.png")

## 连接触摸显示屏

[7英寸触摸屏](http://www.dfrobot.com.cn/goods-1383.html)与[10英寸IPS高分辨率显示屏](http://www.dfrobot.com.cn/goods-1528.html)，适用于LattePanda一代。

|                                           |
| ----------------------------------------- |
| 
在捣鼓硬件的过程中，在给整个系统上电之前，务必检查硬件的连接是否正确！ |

![Lattepanda_mipi_cable.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Lattepanda_mipi_cable.png "Lattepanda_mipi_cable.png")

|                                                                 |                                                                                                           |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| ![warning_yellow.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Warning_yellow.png "warning_yellow.png") | 
请在上电启动前将显示屏与LattePanda主板连接好，并确保金手指的方向与上述右图图示的方向一致。FPC上的触点非常紧凑且有序，因此请注意，任何错位都可能导致短路，以及显示异常，比如重影、闪烁等。 |

### 连接官方的7英寸触摸显示屏

1.打开FPC排座上的锁片，使其向上翻起。使用拇指或食指的指甲可能更容易打开。 ![6W4A0100.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/6W4A0100.jpg "6W4A0100.jpg") 2.插入显示屏的FPC排线。

|                                                                 |                                   |
| --------------------------------------------------------------- | --------------------------------- |
| ![warning_yellow.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Warning_yellow.png "warning_yellow.png") | 
**警告**：排线的金手指方向朝下(面向主板的底部)。 |

![6W4A0102.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/6W4A0102.jpg "6W4A0102.jpg")

|                                                                        |
| ---------------------------------------------------------------------- |
| 
FPC排线必须完全插入座子中。如果未完全插入，锁片将无法正常关上。如果是这种情况，请打开锁片，重复此过程(从上面的步骤1开始)。 |

3.关上锁片，直至牢固可靠。 ![6W4A0103.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/6W4A0103.jpg "6W4A0103.jpg")

4.把触摸面板的FPC排线插入到主板上的触摸FPC排座上，位于屏幕FPC排座的左边。方法步骤与安装屏幕FPC排线一致。触摸面板FPC排线的金手指也朝下(面向主板的底部)。 ![6W4A0104.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/6W4A0104.jpg "6W4A0104.jpg")

## 多操作系统支持

在本章节中，您将了解如何在LattePanda上安装不同的操作系统，例如Linux Ubuntu，Windows 10等，甚至是一些社区贡献的操作系统。请随意下载您所需要的操作系统。

### 重新安装windows 10家庭版

LattePanda出厂时已经预装了Windows 10 操作系统。如果出现了以下情况，建议您重新安装操作系统：

  - 无法启动Windows系统
  - Windows系统崩溃
  - 在安装Android或Linux系统之后，您需要恢复默认的Windows系统
  - 莫名其妙的丢失了一些驱动程序

#### 所需硬件

8GB U盘 x1

#### 安装步骤

|                                                                 |
| --------------------------------------------------------------- |
| 
以下步骤将指导您进行系统安装，并恢复到出厂默认设置。因此，在执行下述步骤之前，强烈建议您进行数据和应用程序的备份。 |

1.检查您的硬件规格。
 ![Lp-8350-stick.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Lp-8350-stick.png "Lp-8350-stick.png") 2.选择并下载与您的硬件规格相匹配的LattePanda官方Windows 10镜像文件。安装过程需要时间，因此请确保为您的LattePanda主板下载了正确的镜像文件，以免浪费您的时间。
 。。。
 3.将U盘全盘格式化，格式为FAT32，并将其名称改为“WINPE”。U盘必须格式化为FAT32并标有“WINPE”才能正常工作。
 4.将镜像文件解压到U盘的根目录。
 5.将U盘插到LattePanda的USB口上。
 6.上电，LattePanda开机。
 7.LattePanda将从U盘启动，然后会自动安装镜像。请等待安装完成。
 8.完成后，拔下U盘。然后重启，之后就会自动完成操作系统的安装。


### 安装windows 10企业版(商用)

我们强烈建议将Windows 10企业版操作系统用于商用场合！[LattePanda 4GB/64GB(附带win10企业版激活码)](http://www.dfrobot.com.cn/goods-1423.html)预装并激活了windows 10企业版。 本小节的教程由我们的社区成员提供。非常感谢他的帮助，这是他原帖的[链接(英文)](http://www.lattepanda.com/forum/viewtopic.php?f=6&t=1388)。我们认为这对基于LattePanda进行小型商用或工业创新的人们是很有用的，因此我们在这里分享。 如果您对安装或者激活Windows 10企业版操作系统还有其他疑问，请在上述分享的论坛主题中进行讨论！支持团队将为您提供帮助！

|                                                                                           |
| ----------------------------------------------------------------------------------------- |
| 
如果您需要Windows 10企业版操作系统的许可证进行量产，请通过电子邮件与LattePanda业务支持团队联系。邮箱:lattepanda@outlook.com |

#### 所需硬件

8GB U盘 x1

#### 安装步骤

1.下载LattePanda windows 10企业版LTSB镜像文件。
 2.将所有文件放入U盘的根目录。（你需要把U盘设置为可启动设备。参考[此链接](https://docs.microsoft.com/en-us/windows-server-essentials/install/create-a-bootable-usb-flash-drive)。）
 3.重新启动LattePanda，连续按'Esc'按键，进入BIOS设置。更改启动选项优先级，从U盘启动作为第一选项。
 4.保存并重新启动。
 5.按照屏幕提示，完成操作系统的安装。
 6.激活您的操作系统。带有激活码的卡片，在包装盒中，如下图所示。


#### 激活windows系统

激活您的windows系统，有以下6个步骤：
 1.确保您的LattePanda通过WiFi或有限网络联网。
 2.右键单击Windows按钮，然后选择“ 系统”。
 3.单击“激活Windows”
 4.点击“更改产品密钥”
 5.输入产品密钥号
 6.点击“下一步”。按照提示操作，完成windows的激活。


#### 升级windows系统

如果您想更新到Windows 10的最新版本，请按照以下步骤操作。
 1.点击[下载更新助手](https://www.microsoft.com/en-us/software-download/windows10)。要开始使用，请点击“立即更新”。
 2.运行更新助手。
 3.等待更新。这需要一段时间，在此期间您可以继续工作。
 4.更新完成后，删除C盘中的“Windows.old”文件夹。（点击[查看如何删除Windows.old文件夹](http://www.lattepanda.com/topic-f6t7136.html)）


|                                    |
| ---------------------------------- |
| 
windows 10企业版LTSB的最新版本是1607。 |

### 安装Ubuntu 16.04

**官方支持的版本：S70CR200 2G/32G。**请参考下面的图片以了解查找如何检查版本。如果您拥有较早的LattePanda版本（例如CR110或CR100），则可以参考[Github的说明文档](https://github.com/mopplayer/lattepanda-mainline-4.11)来完成linux的安装。
 在和我们的论坛成员测试了一个月的beta Linux系统之后，我们收集了论坛成员遇到的一些问题。大多数问题已经被修复。下面将向您展示官方的Ubuntu安装教程。如果您在LattePanda上使用Linux系统时仍有任何疑问，请随时[在此处发布您的问题](https://www.lattepanda.com/topic-f16t8363.html)，我们随时帮助你解决！

|                                                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------- |
| 
1.此BIOS仅适用于所有的**CR200 z8350**机型。请在LattePanda主板上找到粘纸，检查版本号是否正确。

2.如有需要，请在安装前备份数据文件。

3.完成安装大约需要15-20分钟。
 |

#### 所需材料

1.8GB U盘
 2.下载[最新的BIOS文件](https://github.com/LattePandaTeam/LattePanda-Win10-Software/tree/master/Bios/LattePanda%20V1.2%20for%20CR200%20Z8350%20only/BIOS%20for%20Ubuntu)（这个BIOS仅3适用于所有的**CR200 Z8350**机型）
 3.下载系统镜像文件

#### 安装步骤

##### 刷新BIOS

这个新BIOS修复了LattePanda上使用Linux Ubuntu的一些小错误，以提高长期使用的稳定性，例如，重启后的蓝牙稳定性问题（来自社区的报道）。


|                                                                 |                                                                 |
| --------------------------------------------------------------- | --------------------------------------------------------------- |
| ![warning_yellow.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Warning_yellow.png "warning_yellow.png") | 
由于刷新BIOS时有潜在的风险，因此可以跳过此部分！这对在LattePanda上体验Ubuntu不会有太大的影响。 |

1.务必检查LattePanda的版本是否正确！此BIOS仅适用于CR200 z8350机型！
 2.把U盘格式化为FAT32。
 3.直接将[BIOS文件](https://github.com/LattePandaTeam/LattePanda-Win10-Software/tree/master/Bios/LattePanda%20V1.2%20for%20CR200%20Z8350%20only/BIOS%20for%20Ubuntu)复制到U盘的根目录。
 4.将U盘插入到LattePanda的USB接口上。
 5.插好MicroUSB连接线，并上电。LattePanda开机。
 6.等待自动刷新BIOS，直到提示“ fs1：\\\>”。
 7.拔出U盘！
 8.通过按“重启”按钮或“Ctrl + Alt + Del”复合键重新启动。BIOS刷新就完成了。

|                        |
| ---------------------- |
| 
在重新启动之前，请务必拔除U盘！ |

##### 安装Ubuntu系统

1.下载Ubuntu系统镜像文件。
 2.制作一个可启动的U盘。如您的电脑用的是windows系统，可使用Rufus软件，点击[此处下载Rufus](https://rufus.ie/)。选择Ubuntu系统镜像文件，刻录到U盘中。如您的电脑用的是Mac系统，可使用Etcher软件。点击[此处下载Etcher软件](https://etcher.io/)。
 3.把U盘插到LattePanda的USB接口上。
 4.将LattePanda开机，会自动跳转到安装界面。
 5.如下图所示，选择第一个选项。
 6.选择语言。
 7.选择键盘的布局方式。如果您在北美，请单击Enter。如果您不在北美，则您的键盘很有可能与Clonezilla选择的默认布局不同。请选择与您的国家或地区相关的一种。
 8.选择“Start_Clonezilla”。
 9.选择“Beginner mode”。
 10.选择“restoredisk”。
 11.选择镜像。
 12.选择目标磁盘（默认磁盘）。
 13.选择“Check the image before restoring”。
 14.选择一切完成后要执行的操作，这取决于您。在本教程中，我们选择“Reboot”。
 15.最后，Clonezilla将询问您两次是否要开始。如果您确定目标磁盘为空，请输入“Y”开始。
 16.安装成功后，系统将重新启动。请遵循安装过程中的提示信息，及时拔除U盘。
 17.首次登录时，请使用以下账户和密码：


  -
    登陆帐号：admin

    密码：admin


18.登陆完毕后，在LattePanda上尽情体验Ubuntu吧。
 

 **小提示**
 1.建议在使用之前先配置显示方式。如果您没有LattePanda官方显示屏，请关闭MIPI输出，以避免通过MIPI视频输出，而不是HDMI视频输出。
 2.建议先通过ubuntu更新来允许和更新最新的Ubuntu源代码。
 3.修改主机文件。检查以下详细信息：


  -
    /etc/hosts具有localhost的入口，例如：127.0.0.1 localhost127.0.1.1 admin


4.您可以在www.lattepanda.com/forum上分享您的反馈或进一步的需求。

### 安装OpenSUSE

本教程由社区成员J.S. Evans提供。请单击下面的链接以获取详细信息！
 [OpenSUSE安装指南(英文)](https://cloudyday.tech.blog/2018/08/19/lattepanda/)

## 硬件介绍

在本章节中，我们将介绍LattePanda主板的硬件布局。下述的管脚图，显示的是LattePanda主板的所有引脚：
 图片


区域U1中的引脚由X-Z8300内核分配。
 区域U2中的引脚由ATmega32u4内核分配。区域U2中的20个数字引脚（A0\~A5，D0\~D13），每个引脚都可以用作输入或输出；每个引脚的工作电压均为5V；每个引脚可以输出或输入40 mA的电流；每个引脚都有一个20\~50kΩ的内部上拉电阻（默认不连接内部上拉电阻）。

|                                                                 |                                       |
| --------------------------------------------------------------- | ------------------------------------- |
| ![warning_yellow.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Warning_yellow.png "warning_yellow.png") | 
任何一个I/O引脚上的电流超过40mA，可能会造成永久性损坏。 |

**一些引脚具有特殊功能：**


  - **模拟输入**：A0\~A5，A6\~A11（在D4，D6，D8，D9，D10，D12上）。LattePanda具有12路模拟输入，标记为A0\~A11，每个管脚具有10位分辨率（即1024个不同的值）。默认情况下，它们的测量范围是从GND到5V。当然这些管脚也可以用作数字I/O管脚。
  - **串口**： D0（RX）和D1（TX）。用于接收（RX）和发送（TX）TTL串行数据。
  - **外部中断**： D3（外部中断0），D2（外部中断1），D0（外部中断2），D1（外部中断3）和D7（外部中断4）。这些管脚可以配置为在低电平、上升沿、下降沿或者电平变化时触发外部中断。
  - **PWM**： D3，D5，D6，D9，D10和D13，提供8位PWM信号输出。
  - **SPI**： D16（MOSI），D14（MISO），D15（SCK）。
  - **LED**： D13。此管脚上连接有一个内置LED指示灯。
  - **TWI**： D2（SDA），D3（SCL）
  - **RESET**：将管脚置于低电平可以复位微控制器（ATmega32U4）。