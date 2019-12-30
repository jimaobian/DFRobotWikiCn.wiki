##### STEP1 连接电脑

将主控板通过micro USB数据线连接电脑，打开主控板上的开关 :\[\[[File:开关.png|开关](File:开关.png%7C开关)

\]\]，会显示如下安装驱动的提示界面，请等待安装完成。

  -
    ![自动安装驱动](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/自动安装驱动.png "自动安装驱动")

安装结束后，打开“电脑控制面板-设备管理器”可以看到已经显示端口COM4（不同的电脑显示的数字不同）。

  -
    ![设备管理器界面](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/设备管理器界面.png "设备管理器界面")

如果没有成功安装，你可能遇到以下问题： [COM口不存在或不出现](COM口不存在或不出现 "wikilink") [设备管理显示感叹号](设备管理显示感叹号 "wikilink")

##### STEP2 打开Arduino软件

双击“arduino.exe”即可运行软件。

  -
    ![双击Arduino](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/双击Arduino.png "双击Arduino")
    ![IDE初始界面](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/IDE初始界面.png "IDE初始界面")

##### STEP3 选择对应的主控板和COM口

  -
    ![选择板型](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/选择板型.png "选择板型")
    ![选择端口](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/选择端口.png "选择端口")

你可能会遇到以下问题：
 *[COM口不存在或不出现](COM口不存在或不出现 "wikilink")*

##### STEP4 进入ArduBlock

打开ArduBlock界面，单击进入

  -
    ![进入ArduBlock](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/进入ArduBlock.png "进入ArduBlock")
    ![ArduBlock初始界面](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/ArduBlock初始界面.png "ArduBlock初始界面")

注意，这时同时存在以上两个窗口的。

你可能遇到以下问题： 在IDE界面没有ArduBlock的选项，那么请去下载推荐的软件安装包[ardublock软件安装包（点击下载）](http://pan.baidu.com/s/1slfn14D)


##### STEP5 编写Blink程序

编写一个简单的**Blink样例程序**。 a. 在“引脚”中找到“设定针脚数字值”这个块。

  -
    ![找到设定针脚数字值模块](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/找到设定针脚数字值模块.png "找到设定针脚数字值模块")

b. 用鼠标点击该块，拖入到编辑栏中，注意，块与块之间的拼接类似于拼图拼接方法。

  -
    ![拼接模块](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/拼接模块.png "拼接模块")

c. 点击上图中“D2”的位置，会出现下拉菜单，这里选择“D13”；这里的“HIGH”代表的是板载LED亮的意思。

  -
    ![选择D13引脚](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/选择D13引脚.png "选择D13引脚")

d. 在“实用命令”中，找到“延迟 毫秒”这个块，拖入编辑栏中，拼接在“设定针脚数字值”下方。

  -
    ![找到延迟模块](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/找到延迟模块.png "找到延迟模块")

e. 拼接成功后，显示的是“1000毫秒”，这里的数字点击一下，就可以进行更改。

  -
    ![设定毫秒值](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/设定毫秒值.png "设定毫秒值")

f. 重复上述步骤，得到如下的程序。

  -
    ![重复模块](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/重复模块.png "重复模块")

g. 需要将第二个“设定针脚数字值”中的“HIGH”改成“LOW”，点击，在下拉菜单中，选择“低”。

  -
    ![改变针脚状态](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/改变针脚状态.png "改变针脚状态")

h. 最终完成的程序如下图：

  -
    ![BLink程序](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BLink程序.png "BLink程序")

##### STEP6 程序下载及实现

如果你编写好程序，需要下载到主控板中才能实现，点击上传按钮 ![上传至Arduino](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/上传至Arduino "上传至Arduino") 等待程序上传至主控板。
 上传成功后可以显示如下界面

  -
    ![上传成功界面](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/上传成功界面.png "上传成功界面")

**样例代码实现效果：**
 如图所示的LED灯隔1秒（1000毫秒）闪烁一次。

  -
    ![Blink效果](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Blink效果.png "Blink效果")

你可能遇到以下问题：
 [程序上传失败](程序上传失败 "wikilink")