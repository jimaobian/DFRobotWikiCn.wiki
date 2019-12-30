![Digital RGB LED(SKU:FIT0401)](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/FIT0401_Digitial_RGB_LED.jpg "Digital RGB LED(SKU:FIT0401)")

## 概 述

这是一个集控制电路与发光电路于一体的智能外控LED光源。其外型与一个普通F8直插LED灯珠相同，每个元件即为一个像素点。像素点内部包含了智能数字接口数据锁存信号整形放大驱动电路，还包含有高精度的内部振荡器和12V高压可编程定电流控制部分，有效保证了像素点光的颜色高度一致。 
 数据协议采用单线归零码的通讯方式，像素点在上电复位以后，DIN端接受从控制器传输过来的数据，首先送过来的24bit数据被第一个像素点提取后，送到像素点内部的数据锁存器，剩余的数据经过内部整形处理电路整形放大后通过DO端口开始转发输出给下一个级联的像素点，每经过一个像素点的传输，信号减少24bit。像素点采用自动整形转发技术，使得该像素点的级联个数不受信号传送的限制，仅仅受限信号传输速度要求。
 LED具有低电压驱动，环保节能，亮度高，散射角度大，一致性好，超低功率，超长寿命等优点。将控制电路集成于LED上面，电路变得更加简单，体积小，安装更加简便。

## 特 点

  - 智能反接保护，电源反接不会损坏IC
  - IC控制电路与LED点光源公用一个电源
  - 控制电路与RGB芯片集成在一个F8直插LED灯珠封装的元器件中，构成一个完整的外控像素点
  - 内置信号整形电路，任何一个像素点收到信号后经过波形整形再输出，保证线路波形畸变不会累�
  - 内置上电复位和掉电复位电路
  - 每个像素点的三基色颜色可实现256级亮度显示，完成16777216种颜色的全真色彩显示，扫描频率不低于400Hz/s
  - 串行级联接口，能通过一根信号线完成数据的接收与解码
  - 任意两点传传输距离在不超过5米时无需增加任何电路
  - 当刷新速率30帧/秒时，级联数不小于1024点
  - 数据发送速度可达800Kbps
  - 光的颜色高度一致，性价比高

## 技术规格

  - 驱动IC灰度等级: 256灰度等级
  - 工作电压: 3.3V到5V
  - 工作电流: 20mA
  - 驱动IC通道:三通道
  - 驱动IC信号传输: 单线传输
  - 封装: 直插式LED

### 灯珠亮度

|    |         |         |         |
| -- | ------- | ------- | ------- |
| 颜色 | 波长nm    | 亮度mcd   | 电压V     |
| 蓝光 | 465-467 | 180-200 | 3.0-3.2 |
| 绿光 | 522-525 | 660-720 | 2.8-3.0 |
| 红光 | 620-625 | 390-420 | 1.9-2.1 |

## 引脚定义

![FIT0401_Pins.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/FIT0401_Pins.jpg "FIT0401_Pins.jpg") 1 DIN 
 2 VDD 
 3 GND 
 4 DOUT

## 应用教程

### 连接图

![FIT0401_Connection.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/FIT0401_Connection.png "FIT0401_Connection.png")

### 样例代码

请先下载并安装相关的Arduino库： [Adafruit_NeoPixel](http://www.dfrobot.com.cn/images/upload/File/20150417184505h9a96w.rar)

```

#include <Adafruit_NeoPixel.h>

#define PIN 6

// Parameter 1 = number of pixels in strip
// Parameter 2 = pin number (most are valid)
// Parameter 3 = pixel type flags, add together as needed:
//   NEO_RGB     Pixels are wired for RGB bitstream
//   NEO_GRB     Pixels are wired for GRB bitstream
//   NEO_KHZ400  400 KHz bitstream (e.g. FLORA pixels)
//   NEO_KHZ800  800 KHz bitstream (e.g. High Density LED strip)
Adafruit_NeoPixel strip = Adafruit_NeoPixel(60, PIN, NEO_GRB + NEO_KHZ800);

void setup() {
  strip.begin();
  strip.show(); // Initialize all pixels to 'off'
}

void loop() {
  // Some example procedures showing how to display to the pixels:
  colorWipe(strip.Color(255, 0, 0), 50); // Red
  colorWipe(strip.Color(0, 255, 0), 50); // Green
  colorWipe(strip.Color(0, 0, 255), 50); // Blue
  rainbow(20);
  rainbowCycle(20);
}

// Fill the dots one after the other with a color
void colorWipe(uint32_t c, uint8_t wait) {
  for(uint16_t i=0; i<strip.numPixels(); i++) {
    strip.setPixelColor(i, c);
    strip.show();
    delay(wait);
  }
}

void rainbow(uint8_t wait) {
  uint16_t i, j;

  for(j=0; j<256; j++) {
    for(i=0; i<strip.numPixels(); i++) {
      strip.setPixelColor(i, Wheel((i+j) & 255));
    }
    strip.show();
    delay(wait);
  }
}

// Slightly different, this makes the rainbow equally distributed throughout
void rainbowCycle(uint8_t wait) {
  uint16_t i, j;

  for(j=0; j<256*5; j++) { // 5 cycles of all colors on wheel
    for(i=0; i< strip.numPixels(); i++) {
      strip.setPixelColor(i, Wheel(((i * 256 / strip.numPixels()) + j) & 255));
    }
    strip.show();
    delay(wait);
  }
}

// Input a value 0 to 255 to get a color value.
// The colours are a transition r - g - b - back to r.
uint32_t Wheel(byte WheelPos) {
  if(WheelPos < 85) {
    return strip.Color(WheelPos * 3, 255 - WheelPos * 3, 0);
  }
  else if(WheelPos < 170) {
    WheelPos -= 85;
    return strip.Color(255 - WheelPos * 3, 0, WheelPos * 3);
  }
  else {
    WheelPos -= 170;
    return strip.Color(0, WheelPos * 3, 255 - WheelPos * 3);
  }
}
```





![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")购买 \[ 数字RGB LED (SKU:FIT0401)\] 

