\[\[[File:产品样图.jpg|产品名称](File:产品样图.jpg%7C产品名称)

Update/modify/delete Forbidden, 禁止更改本图，请更改图片名称新建图片

\]\]

## 简介

该电源管理模块是一块小体积的充电升压模块。我们知道，在很多需要外接锂电池的项目中，电池充电和电源转换设计尤为重要，为此我们使用一颗MP2636芯片一次性完成这2个功能，外围设计简单，当有外接电源时，由外接电源作为电源到输出端，电池自动充电,此时CHG灯常亮；当没有外接电源时，由锂电池作为电源升压到输出端，此时Boost灯常亮。

|                                                                 |                                                                                                                                                                  |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![warning_yellow.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Warning_yellow.png "warning_yellow.png") | 
注意：

当由外接电源供电时，输出电压并不会稳定在5V，而是略低于（0.1V左右）外接电源

最大输入电压为6V，当输入电压超过6V时，芯片停止工作，输入电压不要超过16V，否则可能会烧坏芯片或降低板子寿命

在使用该充电模块充电时，使用者不得离开 |




## 产品参数

  - charge模式输入电压 4.5-6.0V
  - boost模式输出电压：5V
  - 适合电池电压4.2V
  - charge模式最大充电电流：2.5A
  - boost模式最大输出电流：2.5A
  - 开关频率：600KHz
  - charge模式效率：大于90%
  - Boost模式效率：大于90%
  - 尺寸：35mm X 30mm
  - 保护功能
      - 电池过充保护：有
      - 温度保护限值：超过150℃时断电
      - 限流保护：2.5A
      - 电芯PTC保护：�
      - 输入反接保护：�
      - 过压保护：�
      - 电池过放保护：�




## 引脚说明

![PowerBoost\&ChargerModule-MP2636 充电升压模块接口示意图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/PowerBoost&ChargerModule-MP2636_充电升压模块示意图.png "PowerBoost&ChargerModule-MP2636 充电升压模块接口示意图")

## 更多


 ![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") \[Link DFRobot商城购买链接\]