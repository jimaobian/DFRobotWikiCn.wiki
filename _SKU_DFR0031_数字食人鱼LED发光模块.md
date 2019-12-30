## 概述

食人鱼LED发光模块，与Arduino专用传感器扩展板和环境光线传感器结合使用，可实现与光线相关的互动作品。

LED发光模块接于Arduino数字口，LOW灭，HIGH亮。

LED发光模块接于Arduino PWM口，可以通过analogWrite(val)语句控制亮度。

## 技术规格

  - 电源要求:+3.3-5V
  - 输出类型:数字模式
  - 接口模式:pH2.0-3
  - 引脚定义：1--控制端 2--电源 3---地。
  - 控制方式：高电平亮，低电平灭。
  - 外形尺寸:30mmx20mm

## Blink示例

### 接线

使用Arduino uno，将LED模块连接到数字口13号引脚上。

### Mind+(基于Scratch3.0)图形化编程

1、下载及安装软件。下载地址：http://www.mindplus.cc 详细教程：[Mind+基础wiki教程-软件下载安装](Mind+基础wiki教程-软件下载安装 "wikilink")
 2、切换到“上传模式”。 详细教程：[Mind+基础wiki教程-上传模式编程流程](Mind+基础wiki教程-上传模式编程流程 "wikilink")
 3、“扩展”中选择“主控板”中的“Arduino Uno”。 详细教程：[Mind+基础wiki教程-加载扩展库流程](Mind+基础wiki教程-加载扩展库流程 "wikilink")
 4、进行编程，程序如下图：
 5、菜单“连接设备”，“上传到设备”


![](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/mind+dfr0031.png) 


### 效果

LED灯亮一秒灭一秒。 
