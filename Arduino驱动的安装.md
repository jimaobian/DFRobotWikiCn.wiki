
Arduino驱动的安装


## 下载Arduino IDE

打开网页输入网址 <http://arduino.cc/en/Main/Software> 
 Arduino IDE老版本下载链接：https://www.arduino.cc/en/Main/OldSoftwareReleases\#previous 
 
 进入到页面后，找到下图显示部分。
 ![IDE_download.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/IDE_download.png "IDE_download.png")
 Windows用户，点击下载Windows(ZIPfile)，如果Mac，Linux用户则选择相应的系统。
 下载完成后，解压文件，把整个Arduino文件夹放到你电脑熟悉的位置，便于你之后查找。打开Arduino文件夹，就是下图看到的内容。 
 ![IDE_open.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/IDE_open.png "IDE_open.png")
 


## 方法一：使用官方提供的一键安装程序安�

　　打开Arduino在你电脑上的位置
 　　如果你的电脑是32位系统，就运行dpinst-x86.exe
 　　如果是64位系统，就运行dpinst-amd64.exe
 　　然后在弹出的对话框中点击“下一步”，即可完成安装，如下图：
 
 ![driver1](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/driver1.png "driver1") 
 ![driver2](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/driver2.png "driver2") 
 ![driver3](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/driver3.png "driver3") 
 　　 　　

## 方法二：传统的安装驱动的方法

第一步：如果你使用的是旧的板子，解压Old_Arduino_Drivers.zip ![driver_1](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/driver_1.png "driver_1") 


第二步：把USB一端插到UNO上，另一端连到电脑。连接成功后，UNO板的红色电源指示灯ON亮起。然后，打开控制面板，选择设备管理器。 ![driver_2](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/driver_2.png "driver_2") 


第三步：找到其它设备 --\>Arduino-xx，右击选择更新驱动程序软件。 ![driver_3](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/driver_3.png "driver_3") 


第四步：在弹出的对话框中选择下面一项 --\> 手动查找并安装驱动程序软件。 ![driver_4](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/driver_4.png "driver_4") 


第五步：打开到Arduino IDE安装位置，就是上面那个解压文件的位置，选择搜索路径到drivers，点击下一步。 ![driver_5](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/driver_5.png "driver_5") 


第六步：选择始终安装此驱动程序软件，直至完成。 ![driver_6](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/driver_6.png "driver_6") 


第七步：出现下图，说明驱动安装成功。 ![driver_7](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/driver_7.png "driver_7") 


第八步：此时，设备管理器端口会显示一个串口号。 ![driver_8](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/driver_8.png "driver_8") 


## 可能遇到的问题

1、问题：“这个INF中的服务安装段落无效”、“系统找不到指定文件”

`  原因：您使用了精简版系统，缺少系统文件`
`  解决办法1：`[`【图文教程】驱动安装故障解决办法之系统文件缺失`](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=23706&fromuid=724121)
`  解决办法2：`[`Arduino无法安装驱动找不到指定文件问题的解决方法`](http://mc.dfrobot.com.cn/forum.php?mod=viewthread&tid=361&fromuid=724121)

2、问题：“Windows无法验证此设备所需的驱动程序的数字签名”

`    原因：win7及以上版本系统安装驱动需要签名`
`    解决办法1：`[`win7禁用驱动数字签名的方法-组策略管理器`](http://jingyan.baidu.com/article/3f16e003cb7d0f2590c10345.html)
`    解决办法2：`[`win7禁用驱动数字签名的方法-高级启动项`](http://jingyan.baidu.com/article/3d69c5518ca3fdf0cf02d7c9.html)
`    解决办法3：`[`win8/win8.1禁用驱动数字签名的一种方法`](http://jingyan.baidu.com/article/3f16e003d1f4612591c103ce.html)
`    解决办法4：`[`Win10系统遇到驱动需要数字签名无法安装问题的解决方法`](http://www.jb51.net/os/win10/366701.html)
`    解决办法5：`[`Win10禁用驱动程序强制签名`](http://jingyan.baidu.com/article/5553fa82c560bf65a2393486.html)

3、问题：“在win7 32&64 下识别为未知设备”

`  解决办法：`[`win7``   ``32&64``   ``下强行安装Arduino图解(by``   ``NumB)`](http://www.arduino.cn/thread-5514-1-1.html)

4、其他解决办法：

`  a)`[`Arduino驱动问题一键修复工具`](http://www.arduino.cn/forum.php?mod=viewthread&tid=12349&highlight=%E9%A9%B1%E5%8A%A8)
`  b)`[`安装老版本1.5.6``   ``ide的驱动`](https://www.arduino.cc/en/Main/OldSoftwareReleases#previous)
`  c)`[`安装CH341SER的驱动`](http://www.wch.cn/download/CH341SER_EXE.html)

5、leonardo主控板没有串口：


`   `[`Arduino``   ``Leonardo的串口消失了，该怎么办呢？`](http://mc.dfrobot.com.cn/forum.php?mod=viewthread&tid=2687&fromuid=724121)


 **<font color="#FF0000">注意：如果以上均无法解决，建议重装[完整原版系统](http://www.itellyou.cn)</font>
**