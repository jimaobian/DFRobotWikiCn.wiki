## 产品简介

此款灯带中一个IC控制一颗LED，组成一个回路(一组)，控制器通过控制IC对FPCB里面的电路进行控制，从而控制LED灯条变化不同的效果，如闪烁，追逐，跳变，顺时针跑马，逆时针跑马，单色跑马，变色跑马，单颗追逐从头到尾，流水，模拟闪电等。变化效果不限于目前控制器内置的94种效果，可以根据用户需要，自行编写。排成屏的形式可以显示文字、字母、图片、动画等等。
 此款灯带还具有以下特点：


  - 环保安全，采用优质高亮SMD 5050 LED。具有耗电小、产生热量小、无眩光，耐冲击等特点。低电压直流5V供电，安全可靠性高。
  - 色彩丰富多样，可根据客户需要通过控制器任意调节。
  - 寿命长，平均寿命达5万小时。
  - 裁剪、焊接方便自由，每一组LED即可组成一个回路，可以沿着上面切线任意截断和焊接达到客户要求的各种灯条长度的需求。
  - 采用柔软的FPCB板为基板，可随意对接，弯曲，裁剪及任意固定在凹凸表面。
  - 轻、薄，适合在窄小的空间里面安装。

## 技术规格

  - 工作电压：3.3V到5V
  - 工作电流：1A@5V(请保证电源能供应足够的电流，否则灯带显示的颜色将不正确)
  - 只需要一根信号线输入
  - 控制器IC:WS2812
  - 60个灯珠，每个LED灯珠独立控制
  - **注意：**灯带在可以在3.3V到5V的环境下工作，但是亮度有所不同。

## 连线图

![<File:800px-WS2812connectguide01.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/800px-WS2812connectguide01.png "File:800px-WS2812connectguide01.png")
 这款1米长的灯带需要至少1A电流，因此需要一个5V1A的电源。Arduino也可以用这个电源来供电，上图的接法就是用这个5V1A电源给Arduino和灯带供电。

## 样例代码

**注意:** 你首先需要先下载库文件[Libraries for LED Strip](http://www.dfrobot.com/image/data/KIT0069/libraries_for_LEDStrip.zip)并且安装它！

    /*
     This code can be a good test code for your strip
     function: leds.setPixelColor(i,y) can be used to let number i of your led turn on with color of y
     and you can draw your idea easily with this function but never forget function: led.show()
    */

    #include <Adafruit_NeoPixel.h>

    #define PIN 6     //The signal pin connected with Arduino
    #define LED_COUNT 60 // the amount of the leds of your strip(60 LEDs per meter)

    // Create an instance of the Adafruit_NeoPixel class called "leds".
    // That'll be what we refer to from here on...
    Adafruit_NeoPixel leds = Adafruit_NeoPixel(LED_COUNT, PIN, NEO_GRB + NEO_KHZ800);

    void setup()
    {
      leds.begin();  // Call this to start up the LED strip.
      clearLEDs();   // This function, defined below, turns all LEDs off...
      leds.show();   // ...but the LEDs don't actually update until you call this.
    }

    void loop()
    {
        for (int i=0; i<LED_COUNT; i++)
      {
        rainbow(i);
        delay(50);  // Delay between rainbow slides
      }
    }


    // Sets all LEDs to off, but DOES NOT update the display;
    // call leds.show() to actually turn them off after this.
    void clearLEDs()
    {
      for (int i=0; i<LED_COUNT; i++)
      {
        leds.setPixelColor(i, 0);
      }
    }

    // Prints a rainbow on the ENTIRE LED strip.
    //  The rainbow begins at a specified position.
    // ROY G BIV!
    void rainbow(byte startPosition)
    {
      // Need to scale our rainbow. We want a variety of colors, even if there
      // are just 10 or so pixels.
      int rainbowScale = 192 / LED_COUNT;

      // Next we setup each pixel with the right color
      for (int i=0; i<LED_COUNT; i++)
      {
        // There are 192 total colors we can get out of the rainbowOrder function.
        // It'll return a color between red->orange->green->...->violet for 0-191.
        leds.setPixelColor(i, rainbowOrder((rainbowScale * (i + startPosition)) % 192));
      }
      // Finally, actually turn the LEDs on:
      leds.show();
    }

    // Input a value 0 to 191 to get a color value.
    // The colors are a transition red->yellow->green->aqua->blue->fuchsia->red...
    //  Adapted from Wheel function in the Adafruit_NeoPixel library example sketch
    uint32_t rainbowOrder(byte position)
    {
      // 6 total zones of color change:
      if (position < 31)  // Red -> Yellow (Red = FF, blue = 0, green goes 00-FF)
      {
        return leds.Color(0xFF, position * 8, 0);
      }
      else if (position < 63)  // Yellow -> Green (Green = FF, blue = 0, red goes FF->00)
      {
        position -= 31;
        return leds.Color(0xFF - position * 8, 0xFF, 0);
      }
      else if (position < 95)  // Green->Aqua (Green = FF, red = 0, blue goes 00->FF)
      {
        position -= 63;
        return leds.Color(0, 0xFF, position * 8);
      }
      else if (position < 127)  // Aqua->Blue (Blue = FF, red = 0, green goes FF->00)
      {
        position -= 95;
        return leds.Color(0, 0xFF - position * 8, 0xFF);
      }
      else if (position < 159)  // Blue->Fuchsia (Blue = FF, green = 0, red goes 00->FF)
      {
        position -= 127;
        return leds.Color(position * 8, 0, 0xFF);
      }
      else  //160 <position< 191   Fuchsia->Red (Red = FF, green = 0, blue goes FF->00)
      {
        position -= 159;
        return leds.Color(0xFF, 0x00, 0xFF - position * 8);
      }
    }


 这些代码改自www.adafruit.com的样例代码，库文件从http://www.adafruit.com下载。如果涉及到版权问题，请给我发电子邮件：Holiday.jin@dfrobot.com.谢谢！

## 相关文档

  - [Libraries for LED Strip](http://www.dfrobot.com/image/data/KIT0069/libraries_for_LEDStrip.zip)
  - [RGB LED Strip Datasheet](http://www.dfrobot.com/image/data/FIT0352/WS2812_en.pdf)