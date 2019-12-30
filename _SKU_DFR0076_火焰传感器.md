![Flame sensor V2](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Flame_sensor_v2.jpg "Flame sensor V2")

## 产品简介

火焰传感器可以用来探测火源或其它波长在760纳米～1100纳米范围内的光源。在灭火机器人比赛中，火焰探头起着非常重要的作用，它可以用作机器人的眼睛来寻找火源或足球。利用它可以制作灭火机器人、足球机器人等。

火焰传感器的探测角度达60度，对火焰光谱特别灵敏，2个M3安装孔，可以稳定模块不会旋转。

这款火焰传感器能在-25到85摄氏度下工作，性能稳定可靠。尽管这款传感器是用来感知火焰，但是它并不防火。因此使用时请与火焰保持距离，以免烧坏传感器。

**注意事项:新版模拟传感器的端口布局具备以下两项改进。请参考我们博客中[如何更改数据线接头布局](http://www.dfrobot.com/community/trick-for-changing-sensor-cable-pin-mapping.html)的说明，当在IO扩展板上使用该传感器时，你可能会需要调整接头的布局。为了方便您的使用，我们将会做出更多改进，尽请关注。**

![change1.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/change1.jpg "change1.jpg")

## 技术规格

  - 外形尺寸:30x22mm
  - 类型：模拟信号
  - 电源要求: 3.3V到5V DC
  - 探测距离:20cm（4.8V）\~ 100cm（1V）
  - 能够探测的光谱带：760nm到1100nm
  - 反馈时间：15us
  - 接口模式：模拟




## 连接图

![connection diagram](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0076_Diagram1.png "connection diagram") 


## 样例代码

    /*
     # Product: Flame sensor
     # SKU    : DFR0076
     # Description:
     # 当火焰传感器检测得到火源之火，在串口中可观察点数值的变化。
    */

    void setup() {
      Serial.begin(9600);
    }

    void loop() {
      int sensorValue = analogRead(A0);
      Serial.println(sensorValue);
    }

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 [Flame sensor火焰传感器 V2(SKU:DFR0029)](http://www.dfrobot.com.cn/index.php?route=product/product&filter_name=dfr0076&product_id=124)

[category: Product Manual](category__Product_Manual "wikilink") [category: DFR Series](category__DFR_Series "wikilink")