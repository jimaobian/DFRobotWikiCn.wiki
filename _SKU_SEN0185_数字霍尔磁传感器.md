![(SKU:SEN0185)数字霍尔磁传感器](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Hall_sensor.jpg "(SKU:SEN0185)数字霍尔磁传感器")

## 概述

基于霍尔感应原理的磁性传感器，可以用来对磁性材料（磁铁）的探测，且不分极性，范围可达3cm左右(探测范围和磁性强弱有关)，具有对磁场敏感、结构简单、体积小、频率响应宽、输出电压变化大和使用寿命长等优点。与Arduino专用传感器扩展板结合使用，可以制作与磁性材料（磁铁）相关的互动作品。 


    注意:霍尔传感器是全极性的，无法区别磁场方向。

## 产品参数

  - 工作电压：+3.3/5V
  - 接口类型：数字
  - 输出信号：平时输出低电平，检测到磁性时输出高电平（同时板载LED亮）
  - 重量：5g




## 应用

  - 非接触开关
  - 磁相关互动艺术




## 引脚定义

数字磁感应传感器模块管脚定义：

1.  地(GND)
2.  电源(VCC)
3.  信号输出

![SN0185_module.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SN0185_module.jpg "SN0185_module.jpg") 


## 连接示意图

### 连线图

![数字传感器连接示意图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SEN0185_connect.jpg "数字传感器连接示意图") 


### 样例代码

    /*
      根据inputPin的高低电平，点亮或熄灭LED
    */
    int ledPin = 13;                // choose the pin for the LED
    int inputPin = 2;               // Connect Hall sensor to Pin2
    int val = 0;                    // variable for reading the pin status
    void setup() {
      pinMode(ledPin, OUTPUT);      // declare LED as output
      pinMode(inputPin, INPUT);     // declare pushbutton as input
    }
    void loop(){
      val = digitalRead(inputPin);  // read input value
      if (val == HIGH) {            // check if the input is HIGH
        digitalWrite(ledPin, LOW);  // turn LED OFF
      } else {
        digitalWrite(ledPin, HIGH); // turn LED ON
      }
    }

运行结果描述：

当我们使用一个磁铁靠近数字霍尔磁传感器的时候，我们会发现小灯亮起。当我们拿开磁铁，小灯就会熄灭。 



## 更多


 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")[DFRobot商城购买链接](http://www.dfrobot.com.cn/goods-1147.html) 

 [category: Product Manual](category__Product_Manual "wikilink") [category: DFR Series](category__DFR_Series "wikilink") [category: Sensors](category__Sensors "wikilink") [category:source](category_source "wikilink") [category:Diagram](category_Diagram "wikilink")