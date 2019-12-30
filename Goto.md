程序将转到一个已有标记点开始运行


**【语法】**
 label:

goto label; // 直接跳转到label处

**【提示】**
 在C程序中不建议使用*goto*，更有一些编写C语言书的作者强烈反对使用goto语句，不过客观的说，goto确实能简化代码。之所以许多程序员反对使用goto的原因是，无限制地使用*goto*语句很容易使代码进入不确定状态，一旦出现问题，很难调试。

尽管如此，不得不说goto语句使用起来很灵活，大大的简化了代码。比如在某些特定条件下，高度嵌套的for语句，或者if逻辑块可以用到goto。

**【示例】**


```
 for(byte r = 0; r < 255; r++){
    for(byte g = 255; g > -1; g--){
        for(byte b = 0; b < 255; b++){
            if (analogRead(0) > 250){ goto bailout;}
            // 其它语句...
        }
    }
}
bailout:
```

翻译自：[Arduino Language Reference](http://arduino.cc/en/Reference/HomePage)

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")[返回Arduino语法手册首页](http://wiki.dfrobot.com.cn/index.php/Arduino%E7%BC%96%E7%A8%8B%E5%8F%82%E8%80%83%E6%89%8B%E5%86%8C%EF%BC%88%E5%A4%9A%E9%A1%B5%E9%9D%A2%E7%89%88%EF%BC%89)

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")更多建议，指正，或者文档分享欢迎进入[DF创客社区](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=10940)