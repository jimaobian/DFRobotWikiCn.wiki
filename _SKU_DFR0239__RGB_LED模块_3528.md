![RGB LED 模块 (3528)](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0239.JPG "RGB LED 模块 (3528)")

## 产品简介

本产品是专门针对Arduino扩展设计的直插式3528全彩LED模块。体积小，亮度高，拥有完美的三基色，通过组合，可以调制出各种颜色。其中三种颜色的针脚全部引出，公共端接+5V，控制端低电平有效。 该产品利用PWM调节颜色，非常适合工业设计、原型开发和爱好者使用。为你的Arduino项目增添各种绚丽的动态显示。 用户可以用我们配送的排针，直接将模块查到Arduino的数字口上。为您省去了复杂的接线步骤。 我们采用优质的RGB LED灯珠，发光角度大，并利用其内部的反射，达到最大的光藕效果。 



## 技术规格

  - 优质全彩LED灯珠，发光角度大
  - 白色PCB，优雅美观，更好的体现LED的颜色
  - 操作电压：3.3-5v
  - 操作温度：-40c到85c
  - 尺寸：15\*15mm





## 连接图

![RGB LED Breakout (3528) Diagram](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0239_Diagram1.png "RGB LED Breakout (3528) Diagram") 



## 样例代码

RGB LED 3528 是一个共阳极元件，所以它PWM值得公式是 **PWM=255-RGB**.
 For example: 紫色(128,0,128) 



    int r=128;
    int g=0;
    int b=128; //紫色

    void setup()
    {
      pinMode(9,OUTPUT);
      pinMode(10,OUTPUT);
      pinMode(11,OUTPUT);
      pinMode(12,OUTPUT);
    }
    void loop()
    {
      digitalWrite(12,HIGH);    //5V 供电
      analogWrite(11,(255-r));
      analogWrite(10,(255-g));
      analogWrite(9,(255-b));
    }

## Documents

[3258 RGB LED dataset](http://www.dfrobot.com/image/data/DFR0239/LL-R3528RGBC-008-B%20datasheet.pdf) 
 [RGB 颜色表](http://gucky.uni-muenster.de/cgi-bin/rgbtab-en) 


 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")Go Shopping [RGB LED 模块 (3528) SKU:DFR0239](http://www.dfrobot.com.cn/goods-767.html) 

