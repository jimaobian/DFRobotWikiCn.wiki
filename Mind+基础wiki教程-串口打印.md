## 功能介绍

串行接口，简称串口，也就是COM接口，是采用串行通信协议的扩展接口。在Mind+中可以用来接收传感器的信号以及数值。 软件右下角黑色区域即是串口打印功能区。 ![1串口打印功能区.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/1串口打印功能区.png "1串口打印功能区.png")

以下数字对应功能：

`   1.打开串口`
`   2.关闭串口`
`   3.清除数据`
`   4.键入指令框`
`   5.发送指令按钮`
`   6.菜单栏：设置波特率和段落`

![2串口打印功能区介绍.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/2串口打印功能区介绍.png "2串口打印功能区介绍.png")

## 指令代码

在“主程序开始”下首先设置波特率，图形化编程代码中“设置串口波特率”需要与6号按钮菜单中“设置波特率数值”一致。 本图以返回micro:bit 光线传感器数值为例。

在串口输出指令中，可以设置“字符串输出”，“原始输出”与“十六进制输出”，还可设置段落“换行”或“不换行”。 ![3代码指令介绍.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/3代码指令介绍.png "3代码指令介绍.png")

## 操作流程

1.在“上传执行”模式下连接设备。

![32效果演示.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/32效果演示.png "32效果演示.png") 点击1号按钮“打开串口”，即可看到从传感器返回的数值。如需关闭串口打印数值，点击2号按钮“关闭串口”。




 ![edu_home.jpg](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/edu_home.jpg "edu_home.jpg") [返回导航首页](http://wiki.dfrobot.com.cn/MindPlus)