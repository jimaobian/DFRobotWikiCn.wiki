## 产品概述

基于TEMT6000的环境光（可见光）传感器，对可见光照度的反应特性与人眼的特性类似，可以模拟人对环境光线的强度的判断，从而方便做出与人友好互动的应用。可应用于照明控制、屏幕背光控制等。

## 产品特性

  - 仅对可见光敏感，不需要额外的过滤镜
  - 良好的线性输出

<!-- end list -->

  - 无序列表项

## 技术规格

  - 工作电压： DC 3.3\~5.5V
  - 工作温度： -40\~85°C
  - 照度范围： 1 – 1000Lux
  - 输出信号： 模拟电压，在5V工作电压情况范围0 – 5V
  - 模块尺寸： 30 x 22mm

## 引脚定义

|                            |          |
| -------------------------- | -------- |
| **引线色彩**                   | **说明**   |
| 黑色                         | 电源负极 GND |
| <font color=red>红色</font>  | 电源正极 VCC |
| <font color=blue>其它</font> | 模拟输出     |

## 示例代码

    void setup()
    {
      Serial.begin(9600); // open serial port, set the baud rate to 9600 bps
    }
    void loop()
    {
          int val;
          val=analogRead(0);      //connect sensor to Analog 0
          Serial.println(val);    //print the value to serial
          delay(100);
    }



 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 [TEMT6000模拟环境光传感器(SKU:SEN0043)](http://www.dfrobot.com.cn/goods-308.html)