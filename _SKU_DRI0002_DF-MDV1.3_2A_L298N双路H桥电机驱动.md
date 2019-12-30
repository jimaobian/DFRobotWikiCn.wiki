![DF-MD_V1.3.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-MD_V1.3.jpg "DF-MD_V1.3.jpg")

## 概 述

这个直流电机驱动模块是为了做ROBOT而开发的东东。当然，如果你有更好的想法，比如用于驱动步进电机也行。 我们做ROBOT的想法是：把大部分功能集成化，使得做机器人更加方便。 DF-MD V1.3是续DF-MD V1.0之后的第3次改版，每一次改版其性能方面有很大的提升，DF-MDV1.3在原来的基础上增加了散热器，可以承受更大的电流；控制端口由原来的6个改为4个，不但可以节约控制器端口，而且控制方式也更为简单。DF-MD V1.3大功率直流电机驱动器采用LGS公司优秀大功率电机专用驱动芯片L298N，可直接驱动直流电机，驱动电流达2A。该电路线路布线合理、均采用贴元件片、体积小、方便安装，输出端采用高速肖特基二极管作为保护。

## 性能描述

1．逻辑部分输入电压VD：6.5～12 V

2．驱动部分输入电压VS：4.8～35V

3．逻辑部分工作电流Iss：≤36mA

4．驱动部分工作电流Io：≤2A

5．最大耗散功率：25W（T=75℃）

6．控制信号输入电平：

高电平：2.3V≤Vin≤5V

低电平：-0.3V≤Vin≤1.5V

7．工作温度：-25℃～＋130℃

8．驱动形式：双路大功率H桥驱动

9．模块尺寸：47 mm × 53mm

10．模块重量：约29g

## 引脚定义

![DF-MD V1.3_1.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-MD_V1.3_1.jpg "DF-MD V1.3_1.jpg")

## DF-MD V1.3的使用

电路板上有4个Φ3的螺丝孔，可以很方便的安装在机器人硬件上。模块最大能输出2A电流，整机功耗达25W（T=75℃），使用功率较大时，注意要给L298加散热器。

电机接线座：

![<File:DF-MD> V1.3_2.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-MD_V1.3_2.jpg "File:DF-MD V1.3_2.jpg")

如上图所示，M1和M2分别为左右两边的蓝色电机接线座，其中标注了“+”、“-”表示两个电机的正负极。

电源接线座：

![<File:DF-MD> V1.3_3.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-MD_V1.3_3.jpg "File:DF-MD V1.3_3.jpg")

如上图所示，电源接线座有三个接口，左边VD为逻辑电源输入，输入电压范围建议为6.5V～12V ；中间GND为逻辑电源和电机驱动电源的公共地；右边VS为电机驱动电源输入，输入电压范围建议为4.8～46V。

逻辑电源选择跳线：

![<File:DF-MD> V1.3_4.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-MD_V1.3_4.jpg "File:DF-MD V1.3_4.jpg")

此跳线作用是把电源接线柱的逻辑电源输入（VD）和电机驱动电源（VS）连通，当电机驱动电源（VS）输入小于12V时，就可以将此跳线短接。

信号控制端：

![<File:DF-MD> V1.3_5.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-MD_V1.3_5.jpg "File:DF-MD V1.3_5.jpg")

如上图所示， E1、E2分别是2个电机控制接口的使能端（可使用PWM调速），M1、M2是正反转控制信号输入端，M1=0，M1电机正转；M1=1，M1电机反转；M2=0，M2电机正转；M2=1，M2电机反转。

控制信号真值表：

` E1      M1               E2   M2`
` L   X 电机1控制禁止 L   X   电机2控制禁止`
` H   H 电机1反转   H   H   电机2反转`
` H   L 电机1正转   H   L   电机2正转`
` PWM     X 对电机1调速  PWM X   对电机2调速`

**注：H表示高电平1；L表示低电平0；PWM表示脉宽调制信号；X表示任意电平。**

直流电机的接法：

![<File:DF-MD> V1.3_6.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-MD_V1.3_6.png "File:DF-MD V1.3_6.png")

## DF-MD V1.3的调试

最好的调试方法是把DF-MDV1.3连接到Arduino控制器上，程序编写也很简单，当然也可以使用其他控制器。请按照下图连线，M1、M2表示2个电机；电源分别使用9V电池和电机动力电池。*注意：控制器的电源地必须和电机驱动共地。*

![<File:DF-MD> V1.3_7.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-MD_V1.3_7.jpg "File:DF-MD V1.3_7.jpg")

根据上图的连线方法，我们可以控制 M1和M2两个直流电机的正转，反转，停止，以及PWM调速。 Arduino PWM调速测试代码：

    int E1 = 6;
    int M1 = 7;
    int E2 = 5;
    int M2 = 4;
    void setup()
    {
       pinMode(M1, OUTPUT);
       pinMode(M2, OUTPUT);
    }
    void loop()
    {
       int value;
       for(value = 0 ; value <= 255; value+=5)
    {
       digitalWrite(M1,HIGH);
       digitalWrite(M2, HIGH);
       analogWrite(E1, value);   //PWM调速
        analogWrite(E2, value);   //PWM调速
        delay(30);
    }

PWM调速是通过调整空占比来模拟不同电压值，从而控制加到电机两端的电压高低来实现调速。

![<File:DF-MD> V1.3_8.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DF-MD_V1.3_8.jpg "File:DF-MD V1.3_8.jpg")



 ![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 [L298N直流电机驱动模块DF-MD V1.3(SKU: DRI0002)](http://www.dfrobot.com.cn/index.php?route=product/product&filter_description=true&filter_sub_category=true&product_id=208) 

