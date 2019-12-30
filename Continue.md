continue语句跳过一个循环的余下的迭代部分(do，for，或while)。通过检查循环中的测试条件，并继续进行后续迭代。

**【示例】**


    for (x = 0; x < 255; x ++)
    {
        if (x > 40 && x < 120){      //当x在40与120之间时，跳过后面两句，即迭代。
            continue;
        }

        digitalWrite(PWMpin, x);
        delay(50);
    }

翻译自：[Arduino Language Reference](http://arduino.cc/en/Reference/HomePage)

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")[返回Arduino语法手册首页](http://wiki.dfrobot.com.cn/index.php/Arduino%E7%BC%96%E7%A8%8B%E5%8F%82%E8%80%83%E6%89%8B%E5%86%8C%EF%BC%88%E5%A4%9A%E9%A1%B5%E9%9D%A2%E7%89%88%EF%BC%89)

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")更多建议，指正，或者文档分享欢迎进入[DF创客社区](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=10940)