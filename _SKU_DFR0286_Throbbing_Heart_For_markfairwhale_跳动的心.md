## **产品概述**

遇到喜欢的姑娘，不知如何表达？别急！DFRobot为你特别设计了一款跳动的电子心，采用ATmega32U4芯片，集成8X8红色点阵，自带锂电池，变换的模拟心脏跳动。配合Mind+图形编程软件，具备开放编程功能，加入你的想象设计，制造属于你的惊喜，非常适合作为女友的小礼物、小伙伴的爱心玩具等。这些现在看来都不是问题，不是吗？

## **技术规格**

  - 微控制器：ATmega32U4
  - 工作电压：5V
  - 时钟频率：16M
  - 接口：MicroUSB
  - 点阵：共阴8×8单色点阵
  - 尺寸：32mm\*32mm\*16mm
  - 电源：MicroUSB供电或者内置3.7V/140mAH锂电池供电
  - 交互设备：轻触按键（模拟口A1）、震动开关（模拟口A0）、电源开关
  - 编程环境：Mind+、Arduino IDE
  - Bootloader： Arduino Leonardo

## **功能说明**

**1.USB接口**

 ![USBinterface.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/USBinterface.jpg "USBinterface.jpg")

 插上USB连接线后就能自动给电池充电(红灯亮)，充满自停（绿灯亮），同时点亮LED点阵。此时也可以使用Mind+软件或者Arduino IDE编程，制作属于你自己的个性变化图案！

 **2.轻触按键**

 ![Button.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Button.jpg "Button.jpg")

 轻触一次，以改变心跳的速度。长按不放，以小变大快速闪烁。

 **3.开关按键**

 ![Switch.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Switch.jpg "Switch.jpg")

 往上拨，电源打开；往下拨，电源关闭。

 **4.震动感应**

 ![Throb.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Throb.jpg "Throb.jpg")

 使劲摇晃电子心时，内置的震动开关会感应到，随之点阵上的电子心会快速的由下而上消失。



## **编程简介**

这款跳动电子心使用Arduino IDE，你可以自由编程，定制你的创意心！


### 使用Arduino IDE编程

这款电子心基于Arduino Leonardo制作，如果你是Arduino玩家，那么一定能很快上手。下面是一段跳动心的代码，下载进电子心即可看到。相关文档中，有更加好玩的游戏代码。当然你可以自由修改程序，画出自己的创意图案！


**如果您还想添加震动感应功能，可用A0引脚控制，所给样例没有用的该功能。**

    /*
    # This sample code is for testing the Throbbing Heart. After uploaded the code, you will see a beating heart.
     # Platform : Arduino Leonardo
     # Editor   : YouYou
     # Date     : 2014.05.19
     # Ver      : 1.0
     # Product  : Throbbing Heart
     # SKU      : DFR0286
    */

    const byte row[8] = {9, 8, 4, A3, 3, 10, 11, 6};
    const byte col[8] = {2, 7, A5, 5, 13, A4, 12, A2};
    const unsigned int interval = 500;
    const byte picture[16][8] PROGMEM =
    {
        {0,0,0,0,0,0,0,0},
        {0,1,1,0,0,1,1,0},
        {1,1,1,1,1,1,1,1},
        {1,1,1,1,1,1,1,1},
        {1,1,1,1,1,1,1,1},
        {0,1,1,1,1,1,1,0},
        {0,0,1,1,1,1,0,0},
        {0,0,0,1,1,0,0,0},

        {0,0,0,0,0,0,0,0},
        {0,0,0,0,0,0,0,0},
        {0,0,1,0,0,1,0,0},
        {0,1,1,1,1,1,1,0},
        {0,1,1,1,1,1,1,0},
        {0,0,1,1,1,1,0,0},
        {0,0,0,1,1,0,0,0},
        {0,0,0,0,0,0,0,0},
    };
    void LED_Init(void)
    {
        for (byte thisPin = 0; thisPin < 8; thisPin++)
        {
            pinMode(col[thisPin], OUTPUT);
            pinMode(row[thisPin], OUTPUT);
            digitalWrite(row[thisPin], LOW);
            digitalWrite(col[thisPin], HIGH);
        }
    }
    void Draw_Pic(const byte *pict PROGMEM,byte number)
    {
        for (byte thisRow = 0; thisRow < 8; thisRow++)
        {
            pinMode(row[thisRow], OUTPUT);
            digitalWrite(row[thisRow], HIGH);
            for (byte thisCol = 0; thisCol < 8; thisCol++)
            {
              byte thisPixel= pgm_read_byte(pict+8*(thisRow+number*8)+thisCol);
                 pinMode(col[thisCol], OUTPUT);
                 digitalWrite(col[thisCol], !thisPixel);
                 if (thisPixel == HIGH)
                 {
                    delayMicroseconds(80);
                    digitalWrite(col[thisCol], HIGH);
                 }
            }
            digitalWrite(row[thisRow], LOW);
        }
    }
    void setup(void)
    {
      LED_Init();
    }
    void loop(void)
    {
      static unsigned long time=millis();
      static byte picnum = 0x00;
      Draw_Pic((byte *)picture,picnum);
      if(millis()-time>=interval)
      {
        time=millis();
        picnum ^= 0x01;
      }
    }




## 相关文档

  - [原理图](http://www.dfrobot.com/image/data/DFR0286/Heart%20V1.0%20SCH.pdf)
  - [出厂代码](http://www.dfrobot.com/image/data/DFR0286/Factory%20Code.zip)
  - [Flappy Bird](http://www.dfrobot.com/image/data/DFR0286/Flappy%20Bird.zip)