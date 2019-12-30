    void digitalWrite (uint8_t pin, uint8_t value)

写数字引脚


写数字引脚, 对应引脚的高低电平. 在写引脚之前, 需要将引脚设置为OUTPUT模式.


参数:


  - pin 引脚编号
  - value HIGH 或 LOW

用法:


    int ledPin = 13;                 // LED connected to digital pin 13

    void setup()
    {
      pinMode(ledPin, OUTPUT);      // sets the digital pin as output
    }

    void loop()
    {
      digitalWrite(ledPin, HIGH);   // 点亮LED
      delay(1000);                  // 等待1秒
      digitalWrite(ledPin, LOW);    // 关
      delay(1000);                  // waits for a second
    }

注解:


  - 模拟引脚也可以当作数字引脚使用, 编号为14(对应模拟引脚0)到19(对应模拟引脚5).