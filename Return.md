终止该函数，并从调用该函数的地方，返回一个值。

**【语法】**
 return;

return value; // 两种形式都是合法的

**【参数】**
 value: 任何类型的变量或常量

**【示例】**
 该函数用于对传感器输入值与阈值进行比较

```
 int checkSensor(){
    if (analogRead(0) > 400) {
        return 1;
    else{
        return 0;
    }
}
```

关键字return可灵活应用于对测试一段代码，不需“注释掉”大段的可能错误的代码。

    void loop(){

    //可在此测试代码

    return;

    // 可能有问题的代码
    // 这段代码将不会被执行
    }

**【更多可见】**
 [“//”和“/\*...\*/ ”](http://wiki.dfrobot.com.cn/index.php/%E6%B3%A8%E9%87%8A)

翻译自：[Arduino Language Reference](http://arduino.cc/en/Reference/HomePage)

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")[返回Arduino语法手册首页](http://wiki.dfrobot.com.cn/index.php/Arduino%E7%BC%96%E7%A8%8B%E5%8F%82%E8%80%83%E6%89%8B%E5%86%8C%EF%BC%88%E5%A4%9A%E9%A1%B5%E9%9D%A2%E7%89%88%EF%BC%89)

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")更多建议，指正，或者文档分享欢迎进入[DF创客社区](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=10940)