![Analog Gas Sensor(MQ2) SKU：SEN0127](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Sen0127_pic.JPG "Analog Gas Sensor(MQ2) SKU：SEN0127")

## 简介

DFRobot的传感器模块系列是目前国内最为齐全的Arduino传感器模块系列。模块都采用最优质的传感器元件直接焊接在PCB小板上，并配以必要的保护电路。用户只要用3P线将其与传感器扩展板上的3P端口连接即可。从PCB设计到选料，再到丝印、焊接和包装，我们注重模块的每个细节。制作模块的目标在于让用户更加方便的使用，让制作Arduino项目也能成为一种享受。

采用厚实的PCB板，加以细致的涂层和电路纹理，体现真个模块的厚重感。 精细、鲜明的丝印。不仅看得很清楚，而且其中包含很多提示的图标和说明。大大减少用户使用的难度。 进口波峰焊和回流焊设备焊接，杜绝人工的虚焊和假焊。整齐的切脚、均匀的UV涂层。不仅美观，而且能够减少短路现象，延长使用寿命。 3色的连接线，能够与DFRobot 传感器扩展板上的接口颜色对应。即使你毫无电子学知识，也不会接错电路。 全部产品采用防静电包装袋和精美印刷外壳。你收到不是冷冰冰的电子元件，而是实现你创意的法宝。

## 产品参数

  - 具有输出调节电位器：顺时针调节大，逆时针调节小。
  - 传感器类型：模拟
  - 快速响应和高灵敏度
  - 简单电路板
  - 5V供电
  - 尺寸：36.4x26.6mm

## 应用

  - 烟雾报警器

## 使用教程

### 连线图

![Sen0127_Connect.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Sen0127_Connect.png "Sen0127_Connect.png")

### 样例代码

    ///Arduino Sample Code
    void setup()
    {
      Serial.begin(9600); //Set serial baud rate to 9600 bps
    }
    void loop()
    {
    int val;
    val=analogRead(0);//Read Gas value from analog 0
    Serial.println(val,DEC);//Print the value to serial port
    delay(100);
    }

### 结果

![Sen0127_result_pic.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Sen0127_result_pic.png "Sen0127_result_pic.png")

## 疑难解答

更多问题及有趣的应用，请访问[论坛](http://www.dfrobot.com.cn/community/forum.php)

## 更多

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")Go Shopping [DFRobot商城购买链接](http://www.dfrobot.com.cn/goods-539.html)