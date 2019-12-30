![TFT Touchscreen for Raspberry Pi](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0428_3.5''_TFT.JPG "TFT Touchscreen for Raspberry Pi")

## 概述

想为你的树莓派找一个小尺寸屏幕吗？这款3.5寸电阻屏(480 x 320分辨率)相当合适. [一旦配合这款无线键盘,](http://www.dfrobot.com.cn/goods-1021.html) 它将成为一个全功能的小电脑, 小到可以直接放到口袋里. 你可以用它做很多事情, 运行终端, 玩游戏, 浏览网站等等.

这款产品不仅仅是一个屏幕, 它也是一个非常适合于开发的平台. [通过对 DFRobot Gravity 系列模块](https://www.dfrobot.com/gravity)的无缝兼容, 能够非常方便的接入各种传感器, 甚至还可以直接用串口对树莓派进行调试. 我们引出了树莓派所有的 GPIO 引脚, 提供更多的拓展空间.

这个触摸屏为树莓派 3, 2 or Model B+ (40个引脚) 量身定做的. 需要注意: 旧版的(28个引脚)树莓派是不兼容的.

|                                                             |
| ----------------------------------------------------------- |
| 支持 Raspian 和 Ubuntu 系统, 兼容树莓派 3, 2 or Model B+ (40个引脚版的树莓派) |

## 技术规格

  - 工作电压: 5V
  - 屏幕分辨率: 480 x 320
  - 通讯接口: SPI
  - GPIO 引脚: 16个
  - UART 引脚: 1个
  - Gravity I2C 引脚: 1个
  - Gravity UART 引脚: 1个
  - Gravity GPIO 引脚: 1个
  - 体积: 86 x 56 mm / 3.38" x 2.24"
  - 重量: 70g




## 引脚说明

<div>

  - ![树莓派引脚图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/树莓派引脚1.png "树莓派引脚图")
  - ![显示屏背视图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/背视图2.png "显示屏背视图")

</div>

|                                  |
| -------------------------------- |
| ↑ 树莓派的引脚“GPIO 2”对应于液晶屏的数字引脚“2” ↑ |




## 在树莓派上使用 LCD

### 开始使用

<table>
<tbody>
<tr class="odd">
<td><p>
下载 LCD 驱动:
<a href="http://www.dfrobot.com.cn/images/upload/File/201801161152468ht8rz.gz">LCD Driver by Waveshare</a> (安装时需要连接网络)<br />

为方便使用，可以直接下载以下带驱动的树莓派镜像，写入TF卡中，插上TF卡至树莓派就可以使用<br />

网盘链接：https://pan.baidu.com/s/1gf6cnGv 密码：djqe</p></td>
</tr>
</tbody>
</table>

  - 把 LCD 驱动拷贝到 U 盘上
  - 把 U 盘插入树莓派
  - 把 LCD 驱动拷贝到树莓派的系统中,如: /home/pi
  - 打开终端, 通过 cd 指令切换到对应目录

比如, 目录为 "/home/pi" 则你需要键入 “cd /home/pi"

![<File:树莓派驱动安装1.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/树莓派驱动安装1.png "File:树莓派驱动安装1.png")

  - 解压 LCD-show.tar.gz:

` tar -xvf LCD-show.tar.gz`

  - 进入 LCD-show 目录

` cd /home/pi/LCD-show`
` ls`

![<File:树莓派驱动安装2.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/树莓派驱动安装2.png "File:树莓派驱动安装2.png")

  - 安装驱动

`sudo ./LCD35-show`

![<File:树莓派驱动安装3.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/树莓派驱动安装3.png "File:树莓派驱动安装3.png")

运行该命令行后，系统会自动重启并切换到液晶屏显示。

![树莓派液晶屏显示.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/树莓派液晶屏显示.jpg "树莓派液晶屏显示.jpg")

### 切换回 HDMI 显示

` cd /home/pi/LCD-show/`
` sudo ./LCD-hdmi`

|                                                                                    |
| ---------------------------------------------------------------------------------- |
| 
**Note**: 当使用LCD驱动显示时，关机的正确做法是，使用软件“shut down”进行关机，如果直接断电或者取下LCD液晶会对系统有损坏！！！ |




## Raspberry Pi的基础知识：

Raspberry Pi树莓派是一个具备高级功能的Linux主板。他可以实现一些高级功能，例如可以连接WiFi或者以太网实现网络应用。可以播放音视频文件、可以连接摄像头实现图像的采集和处理。 也具备基本的GPIO和通信接口和物理世界连接，例如用来读取传感器，或者控制继电器。 但是树莓派GPIO数量有限，也不具备ADC和PWM功能。Arduino Expansion Shield for Raspberry Pi B+ 让树莓派扩展出众多GPIO，实现了PWM和ADC功能。

### 树莓派的基础教程《边学边用树莓派》系列教程

  - 《边学边用树莓派-1》Raspberry Pi wifi无线网卡设置 [点击查看](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=2014&extra=)
  - 《边学边用树莓派-2》PC的屏幕通过网络显示树莓派界面 [点击查看](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=2017&extra=)
  - 《边学边用树莓派-3》搭建FTP 实现PC与树莓派之间传输文件 [点击查看](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=2635&extra=)

上面这3个教程指导我们搭建出一个方便使用的树莓派系统。

  - 《边学边用树莓派-4》I2C总线的使用和DS1307 RTC设置 [点击查看](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=2636&extra=)

教会我们如何使用 Arduino Expansion Shield for Raspberry Pi B+ 上的 RTC实时时钟。

  - 《边学边用树莓派-5》树莓派通过Shell脚本控制 GPIO [点击查看](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=2638&extra=)
  - 《边学边用树莓派-6》树莓派通过Python控制 GPIO [点击查看](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=2642&extra=)

让我们学习如何来进行 树莓派的GPIO控制。

  - 《边学边用树莓派-7》树莓派上安装Arduino IDE [点击查看](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=2643&extra=)

让我们实现在树莓派上安装Arduino IDE 并且实现了Arduino读取模拟量，然后发送数据给树莓派进行处理的过程。建立了之间的连接。

  - 《边学边用树莓派-8》使用Firmata协议和Arduino进行通信 [点击查看](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=2660&extra=)

让我们在Arduino 上编写一个通用的串口协议控制协议。然后使用树莓派通过Firmata协议建立控制。

  - 《边学边用树莓派-9》树莓派 I2C 通信初探 [点击查看](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=2661&extra=page%3D1)

深一步的学习了树莓派的I2C，并且连接了两个I2C设备进行实验。

  - 《边学边用树莓派-10》Raspberry Pi 访问天气服务器实验 [点击查看](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=2662&extra=page%3D1)

完成了一些Web实验。

## 更多

  - [3.5寸 TFT Touchscreen for Raspberry Pi 原理图](https://raw.githubusercontent.com/DFRobot/WikiResource/master/DFR0428/3.5%20TFT%20Touchscreen%20for%20Raspberry%20Pi.pdf)


 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")如有更多疑问，可登陆我们的论坛与我们进行交流，您的宝贵意见将我们不断进步的阶梯！ [点击进入论坛](http://www.dfrobot.com.cn/community/forum.php) 

 [3.5" TFT Touchscreen for Raspberry Pi](http://www.dfrobot.com.cn/goods-1341.html)