## 概述

WIFI Webserver Shield是DFRrobot开发的一款基于ad hoc模式的微型wifi服务器，接口兼容Arduino，可以堆叠到Arduino上使用，当然也可以独立使用，只需要供电电源即可。

用户只需要在浏览器中输入IP地址169.254.1.1，即可轻松进入服务器页面，点击web上的相应的点切换点的颜色，同时可以产生一个对应串口的数据流。

用户可以利用这些数据流来控制相应的设备。当然，你也可以通过串口发出一些字符信息到web上显示。

## Web界面


 ![Web_shield.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Web_shield.png "Web_shield.png") 


## web区域功能和指令介绍

### 1、Pionts:模拟开关量控制

`  该区域有20个点，模拟20个开关量。用户可以点击web上的相应的点切换点的颜色，同时可以产生一个对应串口的数据流。<br>`

输出命令格式及参数：
 指令格式：55AA01003002
 指令头：55AA
 指令类型：01（保留）
 Web响应位置：00（参数取值范围0\~20）
 Web响应位置的值：30（参数取值为01、02）
 校验和：02


### 2、Joystick: 模拟摇杆控制

`  该区域有4个点，模拟摇杆的四个方向。用户可以点击web上的相应的点短时间切换点的颜色后恢复，同时可以产生一个对应串口的数据流。<br>`

输出命令格式及参数:
 指令格式：55AA0177DE57
 指令头：55AA
 指令类型：01（保留）
 Web响应位置：77（参数取值范围为W、X、Y、Z的sacii码）
 Web响应位置的值：DE（保留）
 校验和：57


### 3、Display:模拟lcd显示

`   该区域模拟20*4 的lcd，用户可以通过串口发出一些数字，在web上显示。<br>`

输入命令格式及参数：
 指令格式：55AA01024170
 指令头：55AA
 指令类型：01（保留）
 Web响应位置：02（参数取值范围为0\~80）
 Web响应位置的值：41（参数取值数字、字母大小写、\*，当输入数字、字母大小写时可以直接显示，输入\*号时出为空白，可以用来清楚模拟的lcd）
 校验和：70


## 实例演示

### Pionts:模拟开关量控制

1、点击01对应的点,响应结果图片。
 
 ![Web_dj.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Web_dj.png "Web_dj.png") 


2、串口输出（55AA0010102FD，响应结果图片。
 
 ![Web_ck.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Web_ck.png "Web_ck.png") 
 3、再次点击01对应的点,响应结果图片。
 
 ![Web_shield.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Web_shield.png "Web_shield.png") 
 4、串口输出(55AA010103FC)，响应结果图片。
 
 ![Web_ck1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Web_ck1.png "Web_ck1.png") 


### Joystick: 模拟摇杆控制

点击Joystick区域的点，web上点会短时间改变后恢复。在串口有数据输出（55AA0177DE57），响应结果图片
 
 ![Web_yg.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Web_yg.png "Web_yg.png") 


### Display:模拟lcd显示

1、串口输入55aa01024170图片
 
 ![Web_ds1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Web_ds1.png "Web_ds1.png") 
 2、在web的Display的区域第一行第三个地方打印出A,响应图片
 
 ![Web_ds2.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Web_ds2.png "Web_ds2.png") 
 3、串口输入55aa01022A06图片
 
 ![Web_ds3.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Web_ds3.png "Web_ds3.png") 
 4、web将会清楚刚刚显示的字符,响应图片
 
 ![Web_shield.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Web_shield.png "Web_shield.png") 
