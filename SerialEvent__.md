描述：
 当串口有数据到达时该函数将被调用（然后使用Serial.read()捕获该数据）。
 注意：目前serialEvent()并不兼容于Esplora, Leonardo, 或 Micro。


语法：


```

void serialEvent(){
//statements
}

Arduino Mega only:
void serialEvent1(){
//statements
}

void serialEvent2(){
//statements
}

void serialEvent3(){
//statements
}
```

statements可以是任何有效的语句。