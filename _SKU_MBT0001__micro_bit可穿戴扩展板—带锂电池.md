[thumb]( "wikilink") 


## 简介

  - micro:bit可穿戴扩展板—带锂电池，采用PCB焊接螺母，安装简单；它体积小巧，携带方便。

  - 现在市面上很多扩展板都是需要用外接电源的方式来供电的，而MBT0001内置了一块可充电2450纽扣电池，板载充电电路，容量为120mAh（电池可更换），这样使模块和电源为一个整体，易用性和可玩性更高了。

  - 另外，扩展板上还拓展了蜂鸣器，麦克风，振动电机。可以用来做一些互动作品。


  - 例：

      - 可编程互动腕表

      - 摇一摇骰子

      - 无线手势控制器

      - mini计时器

      - 计步器

      - ......




## 产品参数及配置

  - 供电电压：3.5—5V
  - 2450纽扣电池 ×1
  - 板载蜂鸣器×1
  - 板载麦克风×1
  - 振动电机 ×1

## 功能说明

|                                                                      |  |
| -------------------------------------------------------------------- |  |
| 
![MBT0001功能示意图01.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/MBT0001功能示意图01.png "MBT0001功能示意图01.png") |  |

|        |          |                          |
| ------ | -------- | ------------------------ |
| **标号** | **名称**   | **功能描述**                 |
| 1      | 电源开关     | 控制电源通断                   |
| 2      | USB      | 充电接口(5V)                 |
| 3      | MIC      | 麦克风(P2)                  |
| 4      | MIC开关    | 开关麦克风                    |
| 5      | 电池       | 纽扣电池CR2450或可充电锂电池LIR2450 |
| 6      | BUZZER   | 蜂鸣器(P0)                  |
| 7      | BUZZER开关 | 开关蜂鸣器                    |
| 8      | MOTOR开关  | 开关振动电机                   |
| 9      | MOTOR    | 振动电机(P1)                 |

micro：bit可穿戴扩展板引脚对应表




## makecode实例教程

  - 点击链接进入图像化编程：https://makecode.microbit.org/

### 简单计步器

|       |
| ----- |
| 程序效果： |

按下A键开始计步并查看步数，按下B键清零。
 点击链接查看图形化源程序：[计步器](https://makecode.microbit.org/_3ua0DdUJLWj1) ![计步器](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Microbit-计步器.png "计步器")


























 我每走一步的时间大约在500ms；而当X和Y的绝对值大于200，步数+1。

### 声控LED

|       |
| ----- |
| 程序效果： |

根据声音的大小，依次点亮主板上的LED。
 点击链接查看图形化源程序：[声控LED](https://makecode.microbit.org/_gk87je7kfhpY) ![声控LED](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/声控LED.png "声控LED") 



















 







### 抽奖摇一摇

|       |
| ----- |
| 程序效果： |

摇一摇，会随机显示1\~200的数字。
 点击链接查看图形化源程序：[抽奖摇一摇](https://makecode.microbit.org/_XHfFoEAJqeiJ) ![随机抽奖.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/随机抽奖.png "随机抽奖.png") 



















 







### 今天吃什么？

|       |
| ----- |
| 程序效果： |

有了它，有选择恐惧症的不用纠结今天吃什么，摇一摇，就会随机显示食物，当按下A键，还能当骰子用，随机显示1\~6的数字。
 点击链接查看图形化源程序：[今天吃什么？](https://makecode.microbit.org/_6TW032e7p0aC) ![今天吃什么.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/今天吃什么？.png "今天吃什么.png") 































 
















### 接苹果

|       |
| ----- |
| 程序效果： |

按下A+B键进入小游戏，分别按A,B键左右移动，接到苹果蜂鸣器会响一声。如果苹果掉落在地上，则游戏结束，然后显示总共接了多少苹果？
 点击链接查看图形化源程序：[接苹果](https://makecode.microbit.org/_Rw4EbjRrK6j9) ![接苹果小游戏.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/接苹果小游戏__1_.png "接苹果小游戏.png") 































 


























## 疑难解答

**注意**：与micro：bit主板连接时，要确保每颗螺丝都拧紧了。
 更多问题及有趣的应用，[请访问论坛](http://www.dfrobot.com.cn/community/forum.php)

## 更多

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")

[category: Product_Manual](category__Product_Manual "wikilink") [category: DFR_Series](category__DFR_Series "wikilink") [category: Sensors](category__Sensors "wikilink") [category:source](category_source "wikilink") [category:Diagram](category_Diagram "wikilink")