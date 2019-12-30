  -
    ![高亮LED模块](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BOS0016实物图-1.jpg "高亮LED模块") 


<big>'''中文名称 高亮LED模块
序号 O1
英文名称 Bright Light LED '''</big>

## 简单描述：

高亮LED模块，最简单的白色发光模块，可以点亮也可以调节亮度。
传感器能与各种输出模块联动，实现各种功能。
LED模块根据输入信号的不同来点亮/熄灭LED，其机制如下：
输入“开”或“1”，LED点亮；

`输入“关”或“0”，LED熄灭。`

常用的应用场景：即支持无编程，也支持编程，可搭配micro:bit、Arduino。

## 产品参数

  - 供电电压：3.0-5.5V
  - 消耗电流：(Max)5mA@5V
  - 接口类型：PH2.0接口
  - 白色LED ×1
  - 尺寸： 26×22 mm

## 引脚说明

<div style='display: none'>

![Fig1:高亮LED模块引脚图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BOS0016引脚图-1.png "Fig1:高亮LED模块引脚图")

|                  |         |
| ---------------- | ------- |
| **高亮LED模块引脚示意表** |         |
| VCC              | 电源输入    |
| GND              | 电源地     |
| INPUT            | 数字信号输入口 |
|                  |         |

</div>

<table>
<tbody>
<tr class="odd">
<td><p>
:[[<a href="File:BOS0016引脚图-1.png%7C高亮LED模块引脚图">File:BOS0016引脚图-1.png|高亮LED模块引脚图</a></p>
<p>]]</p></td>
<td></td>
</tr>
</tbody>
</table>

|        |        |          |
| ------ | ------ | -------- |
| **标号** | **名称** | **功能描述** |
| 1      | VCC    | 电源输入     |
| 2      | GND    | 电源地      |
| 3      | INPUT  | 数字信号输入口  |

LED模块引脚示意表

## 使用说明：

通过数字信号的高低来控制LED模块的亮灭。
 **高亮LED模块发出高亮白光。使用方法和可发出不同颜色的LED用法一致，可参考[LED模块（红色、绿色、蓝色）](http://wiki.dfrobot.com.cn/index.php?title=LED%E6%A8%A1%E5%9D%97)**

## 原理介绍：

输入高电平时,LED模块亮；输入低电平时,LED模块灭。**更多原理知识可参考[LED模块（红色、绿色、蓝色）](http://wiki.dfrobot.com.cn/index.php?title=LED%E6%A8%A1%E5%9D%97)**

## 应用样例：

**（1）按钮台灯（非编程）**
样例说明：通过按钮控制LED的亮灭。
知识点：了解LED的基本原理。 ![按钮台灯](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/红色按钮控制高亮LED图-1.png "按钮台灯") 


|                                                                                                           |
| --------------------------------------------------------------------------------------------------------- |
| 
**\*更多应用案例，可参考[LED模块（红色、绿色、蓝色）](http://wiki.dfrobot.com.cn/index.php?title=LED%E6%A8%A1%E5%9D%97)** |

![edu_home.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/edu_home.jpg "edu_home.jpg") [返回BOSON模块维库首页](http://wiki.dfrobot.com.cn/index.php?title=BOSON_%E6%A8%A1%E5%9D%97%E7%BB%B4%E5%BA%93)