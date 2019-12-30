\#include用于调用代码以外的库。这允许代码能够访问大量的标准C库，同样包含Arduino自带的库。


AVR C库(Arduino基于AVR标准语法)语法手册请点击[这里](http://www.nongnu.org/avr-libc/user-manual/modules.html)。


**注意: \#include与\#define相类似，不需要使用";"。同样，如果加了，编译器会提示错误。**


**【示例】**
 该示例使用了一个库，可将数据放入程序flash而不是ROM中。可以大大节省出更多存储空间派其他用途。。


    #include <avr/pgmspace.h>

    prog_uint16_t myConstants[] PROGMEM = {0, 21140, 702  , 9128,  0, 25764, 8456,
    0,0,0,0,0,0,0,0,29810,8968,29762,29762,4500};

翻译自：[Arduino Language Reference](http://arduino.cc/en/Reference/HomePage)

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")[返回Arduino语法手册首页](http://wiki.dfrobot.com.cn/index.php/Arduino%E7%BC%96%E7%A8%8B%E5%8F%82%E8%80%83%E6%89%8B%E5%86%8C%EF%BC%88%E5%A4%9A%E9%A1%B5%E9%9D%A2%E7%89%88%EF%BC%89)

![<File:nextredirectltr.png>](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Nextredirectltr.png "File:nextredirectltr.png")更多建议，指正，或者文档分享欢迎进入[DF创客社区](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=10940)