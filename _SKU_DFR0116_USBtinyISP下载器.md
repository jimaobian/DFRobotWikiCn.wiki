![USBtinyISP下载器(SKU:DFR0116)](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116.jpg "USBtinyISP下载器(SKU:DFR0116)")

## 概述

USBtinyISP也是一款为AVR单片机设计的基于USB接口的ISP下载线，使用它可以为大部分AVR单片机下载程序。在Arduino IDE一直兼容USBtinyISP下载线，主要用来下载bootloader。
 USB供电，可以直接给Arduino提供电力，打开Arduino IDE，在Board中选择好需要下载的硬件名称后，在Burn Bootloader下选择USBtinyISP，即开始下载bootlaoder，1-2分钟后下载完成。能够帮助你以最简单的方式完成Arduino Bootloader的更新。
 该产品附送6芯连接线和10芯连接线各一条，除了能够用来做为Arduino的下载线之外，也适合于大部分AVR单片机程序的下载。

## 技术规格

  - 连接USB直接供电
  - 通讯接口：6pin和10pin的ICSP引脚
  - 兼容Arduino IDE直接烧录Bootloader
  - 尺寸：60x30x12mm

## 使用说明

对使用Arduino控制器的FANS来说，拥有一款arduino 控制芯片的bootloader下载线绝对是一件很棒的事，在Arduino IDE中，使用它可以为所有的Arduino控制用AVR单片机下载程序。这款USBTINYISP下载线附送6芯和10芯连线各一条，对于大部分AVR单片机程序下载也适用。

下面以Arduino 2009为例来介绍一下如何使用它来下载bootloader。

1、下载Arduino IDE软件Arduino 0018以上版本及USBTINYISP驱动
 [Arduino 0018下载](http://arduino.googlecode.com/files/arduino-0018.zip)
 [USBTINYISP驱动下载](http://learn.adafruit.com/usbtinyisp/download)
 以上两个下载后解压缩到硬盘上。

2、USBTINYISP的驱动安装：在PC上第一次使用USBTINYISP时，要首先安装其驱动，步骤如下：
 用USB线把USBTINYISP板和电脑相连(记得USB_VCC处跳线帽要插上，系统会提示找到相应的硬件

![DFR0116_1.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116_1.jpg "DFR0116_1.jpg") 在随后出现的“找到新的硬件向导”对话框中，选“否，暂时不”，然后单击“下一步”按钮： ![DFR0116_2.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116_2.jpg "DFR0116_2.jpg")

在随后出现的对话框中，选“从列表或指定位置安装（高级）”，然后单击“下一步”按钮： ![DFR0116_3.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116_3.jpg "DFR0116_3.jpg")

接着指定之前解压缩开的USBTINYISP板驱动文件所在的目录： ![DFR0116_4.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116_4.jpg "DFR0116_4.jpg")

单击“下一步”按钮之后，系统就开始安装USBtinyISP所需要的驱动文件： ![DFR0116_5.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116_5.jpg "DFR0116_5.jpg")

最后单击“完成”按钮，驱动的安装就完成了

此时在系统的硬件管理器中，我们能够找到“USBtinyISP AVR Programmer”，表明该下载线已经可以使用了。 ![DFR0116_6.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116_6.jpg "DFR0116_6.jpg")

可以看到板上PWR处的绿色LED是亮起的。

3、给Arduino2009下载Bootloader 用6芯的连接线将USBtinyISP和Arduino 2009板上的ICSP座连接起来，如下图，此时Arduino 2009板处的PWR指示红灯会亮起。 ![DFR0116_7.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116_7.jpg "DFR0116_7.jpg")

要注意的是6芯线的红线处位置： ![DFR0116_8.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116_8.jpg "DFR0116_8.jpg") ![DFR0116_9.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116_9.jpg "DFR0116_9.jpg")

打开下载解压后的Arduino0018,然后选择Tools/Board/Arduino Duemilanove ![DFR0116_10.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116_10.jpg "DFR0116_10.jpg")

在Burn Bootloader下选择USBtinyISP. ![DFR0116_11.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116_11.jpg "DFR0116_11.jpg")

此时程序进入烧程序状态，USBTINYISP板的BUSY灯将亮起。

Arduino IDE 界面如下 ![DFR0116_12.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116_12.jpg "DFR0116_12.jpg")

等待10～20秒，如现如下界面，系统程序烧完，Arduino 2009板上的L的红色LED开始闪烁。 ![DFR0116_13.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116_13.jpg "DFR0116_13.jpg")

如果是下载MEGA板的Bootloader,基本步骤与下载Arduino 2009板的Bootloader一样，需注意的是在打开Arduino IDE时要选择的Board为Mega,如下图。 ![DFR0116_14.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116_14.jpg "DFR0116_14.jpg")

如果是下载Arduino 2009(168)板的Bootloader,基本步骤与下载Arduino 2009(328)板的Bootloader一样，需注意的是在打开Arduino IDE时要选择的Board为Arduino Diecimila, Duemilanove, or Nono w/ATmega168,如下图。 ![DFR0116_15.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0116_15.jpg "DFR0116_15.jpg")

需要注意的是如果是168P的话，要在Arduino 0018里做一些小小修改才能用USBTINYISP来烧写Bootloader，在Arduino 0018目录下有arduino-0018\\hardware\\tools\\avr\\etc 打开avrdude文件，找到如下代码：

    #------------------------------------------------------------
    # ATmega168
    #------------------------------------------------------------
    part
        id              = "m168";
        desc            = "ATMEGA168";
         has_debugwire = yes;
         flash_instr   = 0xB6, 0x01, 0x11;
         eeprom_instr  = 0xBD, 0xF2, 0xBD, 0xE1, 0xBB, 0xCF, 0xB4, 0x00,
                  0xBE, 0x01, 0xB6, 0x01, 0xBC, 0x00, 0xBB, 0xBF,
                  0x99, 0xF9, 0xBB, 0xAF;
        stk500_devcode  = 0x86;
        # avr910_devcode = 0x;
        signature       = 0x1e 0x94 0x06;

把最后的0x06改为0x0B，保存后就可以和烧写168一样的来进行168P的Bootloader烧写了。至于原因，主要是168P的signature和168的不一样，所以不改一下的话Arduino 0018会认不出来。当然，烧好后记得改回0x06,不然就没有办法在Arduino 0018下进行Upload了。

## 相关文档

  - [Eagle开源设计文件](http://www.dfrobot.com.cn/image/data/DFR0116/CN/usbtinyisp%20v2.0%20hw.zip)
  - [驱动文件下载](http://learn.adafruit.com/usbtinyisp/download)
  - [AVPISP/STK500v2兼容转换教程](http://www.ladyada.net/make/usbtinyisp/stk500compat.html)
  - [Arduino作为ISP编程器教程](http://arduino.cc/en/Tutorial/ArduinoISP)
  - [驱动程序无数字签名解决方案](http://news.skycn.com/article/39292.html)



 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 [USBtinyISP下载器(SKU:DFR0116)](http://www.dfrobot.com.cn/index.php?route=product/product&product_id=150) 

