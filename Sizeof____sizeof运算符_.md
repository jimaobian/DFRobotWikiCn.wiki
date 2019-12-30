描述


sizeof操作符返回一个变量类型的字节数，或者该数在数组中占有的字节数。
 语法


    sizeof(variable)

参数


  - variable: 任何变量类型或数组（如int，float，byte）

示例代码


sizeof操作符用来处理数组非常有效，它能很方便的改变数组的大小而不用破坏程序的其他部分。


这个程序一次打印出一个字符串文本的字符。尝试改变一下字符串。


    char myStr[] = "this is a test";
    int i;

    void setup(){
      Serial.begin(9600);
    }

    void loop() {
      for (i = 0; i < sizeof(myStr) - 1; i++){
        Serial.print(i, DEC);
        Serial.print(" = ");
        Serial.write(myStr[i]);
        Serial.println();
      }
      delay(5000); // slow down the program
    }

请注意sizeof返回字节数总数。因此，较大的变量类型，如整数，for循环看起来应该像这样。


    for (i = 0; i < (sizeof(myInts)/sizeof(int)) - 1; i++) {
      //用myInts[i]来做些事
    }