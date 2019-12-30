![摆拍](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Microbit物联网套件.png "摆拍")

## 简介

micro:bit物联网入门套件是一款基于DFRobot的物联网平台——“Easy IoT”和micro:bit主控的物联网套件，只要你在电脑或者手机上登录Easy IoT，连接WiFi，就可以将数据传输到Easy IoT平台或手机上。
 套件中含有OBLOQ物联网模块和多款Gravity传感器，接线方便简单，在编程方面兼容图形化编程，所以根本不需要很复杂的编程知识，我们也能轻松的搭建物联网环境。



这款物联网套件可以针对不同的主题做不同的项目：
 例如在智能家居的主题上，我们可以利用套件里的传感器做智能浇花系统、智能门铃系统、智能插座、智能音箱、水温检测等物联网应用项目，轻松实现自动开关、浇花、防盗、听音乐等



什么是OBLOQ ![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/什么是obloq-02-02.jpg)

## 套件模块资料

### 控制器和扩展板

  - [micro:bit主板](http://www.dfrobot.com.cn/goods-1395.html)
  - [Micro:Mate多功能微型扩展板](http://wiki.dfrobot.com.cn/index.php?title=_SKU:DFR0518__Micro:Mate%E5%A4%9A%E5%8A%9F%E8%83%BD%E5%BE%AE%E5%9E%8B%E6%89%A9%E5%B1%95%E6%9D%BF_%E5%85%BC%E5%AE%B9Gravity)

### 传感器模组

  - [电容式土壤湿度传感器](http://wiki.dfrobot.com.cn/index.php?title=_SKU:SEN0193__%E7%94%B5%E5%AE%B9%E5%BC%8F%E5%9C%9F%E5%A3%A4%E6%B9%BF%E5%BA%A6%E4%BC%A0%E6%84%9F%E5%99%A8)
  - [防水温度传感器](http://wiki.dfrobot.com.cn/index.php?title=_SKU:KIT0021_%E9%98%B2%E6%B0%B4%E6%B8%A9%E5%BA%A6%E4%BC%A0%E6%84%9F%E5%99%A8)
  - [人体红外热释电运动传感器](http://wiki.dfrobot.com.cn/index.php/_SKU:SEN0171_PIR_motion_sensor_红外热释电运动传感器)
  - [模拟声音传感器](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0034_模拟声音传感器_V2)
  - [带功放喇叭模块](http://wiki.dfrobot.com.cn/index.php?title=_SKU:FIT0449_%E5%B8%A6%E5%8A%9F%E6%94%BE%E5%96%87%E5%8F%AD%E6%A8%A1%E5%9D%97Speaker)

### 执行器模组

  - [数字继电器模块](http://wiki.dfrobot.com.cn/index.php/_SKU:DFR0017_数字继电器模块)
  - [DMS-MG90 金属9g舵机](http://www.dfrobot.com.cn/goods-1174.html)

### 物联网模块

  - [OBLOQ - IoT Module 物联网模块](http://wiki.dfrobot.com.cn/index.php?title=_SKU:_TEL0118_Gravity:_OBLOQ_-_IoT_Module_%E7%89%A9%E8%81%94%E7%BD%91%E6%A8%A1%E5%9D%97)

## 配送清单

  - BBC Microbit控制板 x1

  - Micro:Mate多功能微型扩展板 x1

  - 电容式土壤湿度传感器 x1

  - DS18B20 防水温度传感器套件 x1

  - 人体红外热释电运动传感器 x1

  - 数字继电器模块(Arduino兼容) x1

  - 带功放喇叭模块 x1

  - 模拟声音传感器(Arduino兼容) x1

  - DMS-MG90 金属9g舵机 (1.8Kg) x1

  - KIT0138-CN物联网套件上手指南中文版 x1

  - microUSB线 x1


## 应用示例

### mind+图形化编程

mind+软件下载地址：<http://mindplus.cc> 


第一步：打开mind+软件，熟悉界面


|                                  |                               |
| -------------------------------- | ----------------------------- |
| ![上传模式](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/上传模式-05-05.jpg "上传模式") | ![实时模式](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/实时模式-04.jpg "实时模式") |


























第二步：新建项目，添加micro:bit主板
 ![添加micro:bit库](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/新建项目-08-08.jpg "添加micro:bit库")


第二步：添加通信模块OBLOQ
 ![添加通信模块OBLOQ](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/添加通信模块-08.jpg "添加通信模块OBLOQ")


#### 智能表情�




通过Easy IoT平台发送消息，当Obloq收到消息后，micro:bit显示设定好的表情；
 程序执行结果：当Obloq收到消息“yes”，micro:bit显示“√”图案；收到“no”，显示“×”；收到“cry”，显示“哭脸”；收到“smile”，显示“笑脸”。
 ![智能表情包](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/智能表情包.png "智能表情包")

#### 智能防盗




结合人体红外热释电传感器，当检测到有人经过时，警报器发出警报，PC端或者手机端收提示信息。查看门锁密码时候输入正确？
 程序执行结果：当检测到有人经过时，喇叭播放声音，发送“alert”给EasyIoT平台；如果按下A键，密码正确，显示“√”图案，向平台发送消息“true”；按下B键，密码错误，显示“×”，向平台发送提示消息“false alarm”。
 ![智能防盗](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/智能防盗.png "智能防盗")

#### 智能插座

#### 智能播放器

#### 温度监测系统

#### 智能天气提示

### makecode再线图形化编程




## 疑难解答

更多问题及有趣的应用，[请访问论坛](http://www.dfrobot.com.cn/community/forum.php)

## 更多

![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") [Link DFRobot商城购买链接](http://www.dfrobot.com.cn/goods.php?id=1730)