


### **功能介绍**

BOXZ（盒仔），是一款入门简单、扩展丰富、可玩性超强的开源DIY机器人。无需专业的机器人平台、繁琐的编程和复杂的拼装。只要按照教程，你就可以快速搭建自己的电子宠物。玩家快速拼装后即可玩转蓝牙遥控机器人。Iphone和安卓手机皆可玩转盒仔，丰富的功能和自定义设置让操控乐趣倍增。最典型的应用便是机器人足球赛，所以BOXZ所到之处必有一场火热的足球大战！同时BOXZ基于Arudino的开源电子平台，兼容DFRobot的海量电子积木模块，能够扩展各种互动玩法。Arduino是全球流行的开源电子原型平台，庞大社区和海量资源，让你快速入门机器人自作。

### STEP1：组装BOXZ盒仔

**注：**在进行机械组装之前要把亚格力板纸揭掉

[机械组装链接](http://www.dfrobot.com.cn/images/upload/File/20140918111744ezn1ux.pdf)

![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/setup.png)

### STEP2：BOXZ盒仔调试

1、[苹果手机上（只能IOS系统能用）下载BOXZ软件（BOXZ APP）](https://itunes.apple.com/cn/app/boxz/id783688269?mt=8) 安装成功后出现的界面 ![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BOXZ界面.png)

2\.[下载安装arduino软件](http://www.arduino.cn/thread-1066-1-1.html)（这里面有教程，如果安装过了可以跳过此步骤）

3、[BOXZ下载Arduino板代码](https://github.com/leolite/BOXZ)同时给Arduino板考程序

（1）下载BOXZ库文件 ![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BOXZZipdownload.png) （2）解压后把库文件放到Arduino的库文件中

BOXZ-BOXZ文件→BOXZ→Code→BT4.0（注：如果是BOXZ盒仔（足球套装） 蓝牙2.0改为BT2.0）→lib→BOXZ（BOXZ文件放到arduino中的library）

![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BOXZ_library.png)

（3）然后把相应的代码烧进去（打开BOXZ库文件打开BOXZ_Pro_ROMEO_BT4v3文件再选择BOXZ_Pro_ROMEO_BT4v3代码烧进去）（注：如果是BOXZ盒仔（足球套装） 蓝牙2.0改为BT2.0相应的程序）

打开arduino→file→ Example→BOXZ→BOXZ_Pro_ROMEO_BT4v3（然后点击下载就行了）

![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BOXZ_code.png)

4.BOXZ小车和IOS匹配调试 （注：IOS中BOXZ软件和蓝牙要链接对应）

（1）关闭BOXZ蓝牙（可以关闭电源），然后打开IOS中BOXZ界面，点击Go界面（此时可能会出现几个配对的蓝牙设备），会出现下面类似界面。 ![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Lanya_.jpg)

（2）等1/2分钟打开蓝牙（接通电源），然后会出现新的界面图标时点击进去即可，会出现下面类似界面。 ![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/lanya2.png)

（3）如果不行可重复4步骤或其它问题。

### STEP3：[皮肤制作](http://www.dfrobot.com.cn/images/upload/File/20140918114057ymbyyq.pdf)

【注：要在安装调试好了做皮肤较好】

## **相关文档**

[其它关于BOXZ组装调试流程](http://www.geek-workshop.com/thread-2854-1-1.html)

[BOXZ官网](http://www.boxz.cc/)


