![DC Motor Driver HAT](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0592.jpg "DC Motor Driver HAT")

# 简介

       这是一款树莓派直流电机驱动板，板载编码器接口，能同时驱动2路直流电机或带编码器的直流电机，通过I2C与树莓派通信，可以对各个电机接口进行配置和驱动。此款树莓派电机驱动板，采用STM32作为电机驱动微处理器，负责解析由上位机发送的指令，通过计算后转换成电机驱动信号。采用TB6612FNG高性能电机驱动芯片，单通道持续电流1.2A，峰值电流高达2A，电机驱动支持7\~12V宽电压（电机驱动供电）输入。 


# 技术规格

  - 驱动主控：STM32
  - 控制电路工作电压：5V
  - 电机驱动芯片：TB6612FNG
  - 电机驱动电压：7-12V
  - 通信接口：I2C接口
  - 设备地址：0x10
  - 1.2A持续驱动能力
  - 峰值电流：2A
  - 工作模式：2路直流电机或2路带编码器直流电机
  - 2个指示灯
      - 电源指示灯
      - 通信状态指示灯
  - 外形尺寸：65x30mm




# 接口说明

<table>
<tbody>
<tr class="odd">
<td><figure>
<img src="DFR0592-TOP-2.jpg" title="正面示意图" alt="" /><figcaption>正面示意图</figcaption>
</figure>
<figure>
<img src="DFR0592-BOTTOM.jpg" title="底面示意图" alt="" /><figcaption>底面示意图</figcaption>
</figure>
<table>
<caption>]DC Motor Driver HAT</caption>
<tbody>
<tr class="odd">
<td><p><strong>标号</strong></p></td>
<td><p><strong>名称</strong></p></td>
<td><p><strong>功能描述</strong></p></td>
</tr>
<tr class="even">
<td><p>1</p></td>
<td><p>+</p></td>
<td><p>外接电源输入正极（7-12V）</p></td>
</tr>
<tr class="odd">
<td><p>2</p></td>
<td><p>-</p></td>
<td><p>外接电源输入负极</p></td>
</tr>
<tr class="even">
<td><p>3</p></td>
<td><p>E1+</p></td>
<td><p>编码器E1正极</p></td>
</tr>
<tr class="odd">
<td><p>4</p></td>
<td><p>E1-</p></td>
<td><p>编码器E1负极</p></td>
</tr>
<tr class="even">
<td><p>5</p></td>
<td><p>E1A</p></td>
<td><p>编码器E1 A相输出</p></td>
</tr>
<tr class="odd">
<td><p>6</p></td>
<td><p>E1B</p></td>
<td><p>编码器E1 B相输出</p></td>
</tr>
<tr class="even">
<td><p>7</p></td>
<td><p>M1+</p></td>
<td><p>电机M1正极</p></td>
</tr>
<tr class="odd">
<td><p>8</p></td>
<td><p>M1-</p></td>
<td><p>电机M1负极</p></td>
</tr>
<tr class="even">
<td><p>9</p></td>
<td><p>M2-</p></td>
<td><p>电机M2负极</p></td>
</tr>
<tr class="odd">
<td><p>10</p></td>
<td><p>M2+</p></td>
<td><p>电机M2正极</p></td>
</tr>
<tr class="even">
<td><p>11</p></td>
<td><p>E2B</p></td>
<td><p>编码器E2 B相输出</p></td>
</tr>
<tr class="odd">
<td><p>12</p></td>
<td><p>E2A</p></td>
<td><p>编码器E2 A相输出</p></td>
</tr>
<tr class="even">
<td><p>13</p></td>
<td><p>E2-</p></td>
<td><p>编码器E2负极</p></td>
</tr>
<tr class="odd">
<td><p>14</p></td>
<td><p>E2+</p></td>
<td><p>编码器E2正极</p></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p>
</p>
<h1 id="尺寸图">尺寸图</h1>
<figure>
<img src="DFR0592-SIZE.jpg" title="尺寸图" alt="" /><figcaption>尺寸图</figcaption>
</figure>
<h1 id="功能配置">功能配置</h1>
<ul>
<li>控制方式： I2C命令控制。</li>
<li>驱动信号：100Hz~12750Hz的PWM信号</li>
<li>编码器电机功能（仅限带编码器直流电机使用）：
<ul>
<li>编码器使能/失能</li>
<li>减速比配置</li>
<li>获取编码器电机的转速</li>
</ul></li>
<li>基本功能
<ul>
<li>设置驱动信号频率</li>
<li>设置占空比</li>
<li>设置电机正反转</li>
<li>调速
<ul>
<li>PWM调速（频率一定，改变占空比大小，越大转速越快）</li>
<li>调频（改变驱动信号频率）</li>
</ul></li>
</ul></li>
</ul>
<h1 id="树莓派使用教程">树莓派使用教程</h1>
<p><strong>硬件</strong></p>
<ul>
<li>1 x 树莓派</li>
<li>1 x DC Motor Driver HAT</li>
<li>2 x 带编码器L型直流减速电机[<a href="http://www.dfrobot.com.cn/goods-1272.html">http://www.dfrobot.com.cn/goods-1272.html</a><em>' 点此链接购买</em>']</li>
<li>2 x 直流电机[<a href="http://www.dfrobot.com.cn/goods-362.html">http://www.dfrobot.com.cn/goods-362.html</a><em>' 点此链接购买</em>']</li>
</ul>
<table>
<tbody>
<tr class="odd">
<td><figure>
<img src="warning_yellow.png" title="warning_yellow.png" alt="" /><figcaption>warning_yellow.png</figcaption>
</figure></td>
<td><p>
<strong>注：额定工作电压在7~12V，电流不超过2A的直流电机均可！</strong></p></td>
</tr>
</tbody>
</table>
<p><strong>软件</strong></p>
<ul>
<li><a href="https://github.com/DFRobot/DFRobot_RaspberryPi_Motor">DFRobot_RaspberryPi_Motor库</a></li>
</ul>
<p><strong>接线图</strong> <img src="DFR0592_123.png" title="fig:接线图" alt="接线图" /></p>
<h2 id="准备步骤">准备步骤</h2>
<p>step1：将DC Motor Driver HAT直插到树莓派主板上，连接电机板和电机，上电.
 step2：检测I2C接口是否使能。输入命令<strong>i2cdetect -y 1</strong>，若未使能，会显示如下图所示提示：
 <img src="SEN0302_14_1.png" title="fig:I2C接口失能提示" alt="I2C接口失能提示" /> step3:使能I2C接口。<font color=red>（若已开启可忽略此步）</font>键入命令<strong>sudo raspi-config</strong>,进入配置界面，操作流程如下所示：
 <img src="SEN0302_12.png" title="fig:步骤1" alt="步骤1" /> <img src="SEN0302_13.png" title="fig:步骤2" alt="步骤2" /> <img src="SEN0302_16.png" title="fig:步骤3" alt="步骤3" />
 配置完成后，键入命令<strong>sudo reboot</strong>重启树莓派。
 step4：检测I2C地址。键入命令<strong>i2cdetect -y 1</strong>检查设备I2C地址，如下图所示：
 <img src="DFR0592_1.png" title="fig:检测I2C地址为0x10" alt="检测I2C地址为0x10" /> 
 step5:下载DFRobot_RaspberryPi_Motor库。键入命令<em>'sudo git clone <a href="https://github.com/DFRobot/DFRobot_RaspberryPi_Motor">https://github.com/DFRobot/DFRobot_RaspberryPi_Motor</a> <strong>,输入</strong>ls</em>'查看命令，如下图所示：</p>
<figure>
<img src="DFR0592_2.png" title="下载DFRobot_RaspberryPi_Motor库" alt="" /><figcaption>下载DFRobot_RaspberryPi_Motor库</figcaption>
</figure>
<h2 id="样例程序">样例程序</h2>
<p>进入DFRobot_RaspberryPi_Motor库python所在目录</p>
<p><code>   cd /DFRobot_RaspberryPi_Motor/raspberry</code></p>
<h3 id="如何驱动一个带编码器直流电机">如何驱动一个带编码器直流电机？</h3>
<p><font color= red> <strong>id参数可用使用变量M1，M2，ALL，分别表示电机M1，电机M2，M1和M2</strong></font>
</p>
<ul>
<li>step1.使能编码器；</li>
</ul>
<p><code>   set_encoder_enable(self, id)</code><br />
<code>   例：</code><br />
<code>     board = Board(1,0x10)</code><br />
<code>     set_encoder_enable（[board.M1]）#使能编码器电机M1</code><br />
<code>     set_encoder_enable（[board.M2]）#使能编码器电机M2</code><br />
<code>     set_encoder_enable（[board.M1,board.M2]）#使能编码器电机M1和M2</code><br />
<code>     set_encoder_enable（board.ALL）#使能编码器电机M1和M2</code></p>
<ul>
<li>step2.设置电机减速比（demo默认43:1）<font color= red> <strong>跟电机的减速比有关</strong></font></li>
</ul>
<p><code>   set_encoder_reduction_ratio(self, id, reduction_ratio)</code></p>
<ul>
<li>step3.设置PWM信号的频率（demo默认为1000Hz）</li>
</ul>
<p><code>   set_moter_pwm_frequency(self, frequency)</code></p>
<ul>
<li>step4.指定M1，M2或M1和M2的转向（正转或反转），和速度（占空比0~100）</li>
</ul>
<p><code>   motor_movement(self, id, orientation, speed)</code></p>
<ul>
<li>step5.获取编码器电机的速度</li>
</ul>
<p><code>   get_encoder_speed(self, id)</code></p>
<table>
<tbody>
<tr class="odd">
<td><figure>
<img src="warning_yellow.png" title="warning_yellow.png" alt="" /><figcaption>warning_yellow.png</figcaption>
</figure></td>
<td><p>
<strong>注：使用不同电机，其减速比参数不同，在运行demo之前，需修改所用电机的减速比！</strong></p></td>
</tr>
</tbody>
</table>
<p><a href="https://github.com/DFRobot/DFRobot_RaspberryPi_Motor/blob/master/readme.md">更多功能配置及使用方法说明</a>'''</p>
<p>运行DC_Motor_Demo.py示例（所用电机减速比为120：1，已修改为120），打印编码器电机的占空比和转速。</p>
<p><code>   python DC_Motor_Demo.py</code></p>
<p>程序代码如下所示：</p></td>
<td><pre><code># -*- coding:utf-8 -*-
&#39;&#39;&#39;
  # DC_Motor_Demo.py
  #
  # Connect board with raspberryPi.
  # Make board power and motor connection correct.
  # Run this demo.
  #
  # Motor 1 will move slow to fast, orientation clockwise,
  # motor 2 will move fast to slow, orientation count-clockwise,
  # then fast to stop. loop in few seconds.
  # Motor speed will print on terminal
  #
  # test motor: https://www.dfrobot.com/product-634.html
  #
  # Copyright   [DFRobot](http://www.dfrobot.com), 2016
  # Copyright   GNU Lesser General Public License
  #
  # version  V1.0
  # date  2019-3-26
&#39;&#39;&#39;
import time
from DFRobot_RaspberryPi_DC_Motor import DFRobot_DC_Motor_IIC as Board
board = Board(1, 0x10)    # Select bus 1, set address to 0x10
def board_detect():
  l = board.detecte()
  print(&quot;Board list conform:&quot;)
  print(l)
&#39;&#39;&#39; print last operate status, users can use this variable to determine the result of a function call. &#39;&#39;&#39;
def print_board_status():
  if board.last_operate_status == board.STA_OK:
    print(&quot;board status: everything ok&quot;)
  elif board.last_operate_status == board.STA_ERR:
    print(&quot;board status: unexpected error&quot;)
  elif board.last_operate_status == board.STA_ERR_DEVICE_NOT_DETECTED:
    print(&quot;board status: device not detected&quot;)
  elif board.last_operate_status == board.STA_ERR_PARAMETER:
    print(&quot;board status: parameter error, last operate no effective&quot;)
  elif board.last_operate_status == board.STA_ERR_SOFT_VERSION:
    print(&quot;board status: unsupport board framware version&quot;)
if __name__ == &quot;__main__&quot;:
  board_detect()    # If you forget address you had set, use this to detected them, must have class instance
  # Set board controler address, use it carefully, reboot module to make it effective
  &#39;&#39;&#39;
  board.set_addr(0x10)
  if board.last_operate_status != board.STA_OK:
    print(&quot;set board address faild&quot;)
  else:
    print(&quot;set board address success&quot;)
  &#39;&#39;&#39;
  while board.begin() != board.STA_OK:    # Board begin and check board status
    print_board_status()
    print(&quot;board begin faild&quot;)
    time.sleep(2)
  print(&quot;board begin success&quot;)
  board.set_encoder_enable(board.ALL)                 # Set selected DC motor encoder enable
  # board.set_encoder_disable(board.ALL)              # Set selected DC motor encoder disable
  board.set_encoder_reduction_ratio(board.ALL, 120)    # Set selected DC motor encoder reduction ratio, test motor reduction ratio is 43.8
  board.set_moter_pwm_frequency(1000)   # Set DC motor pwm frequency to 1000HZ
  while True:
    for duty in range(5, 95, 10):   # slow to fast
      board.motor_movement([board.M1], board.CW, duty)    # DC motor 1 movement, orientation clockwise
      board.motor_movement([board.M2], board.CCW, duty)   # DC motor 2 movement, orientation count-clockwise
      time.sleep(1)
      speed = board.get_encoder_speed(board.ALL)      # Use boadrd.all to get all encoders speed
      print(&quot;duty: %d, M1 encoder speed: %d rpm, M2 encoder speed %d rpm&quot; %(duty, speed[0], speed[1]))
    for duty in range(95, 5, - 10):   # fast to low
      board.motor_movement([board.M1], board.CW, duty)    # DC motor 1 movement, orientation clockwise
      board.motor_movement([board.M2], board.CCW, duty)   # DC motor 2 movement, orientation count-clockwise
      time.sleep(1)
      speed = board.get_encoder_speed(board.ALL)      # Use boadrd.all to get all encoders speed
      print(&quot;duty: %d, M1 encoder speed: %d rpm, M2 encoder speed %d rpm&quot; %(duty, speed[0], speed[1]))
    print(&quot;stop all motor&quot;)
    board.motor_stop(board.ALL)   # stop all DC motor
    print_board_status()
    time.sleep(4)</code></pre></td>
</tr>
</tbody>
</table>

程序功能：电机驱动板产生一个频率为1KHz，占空比在5%\~95%范围内变化的信号，以驱动编码器电机M1顺时针先加速后减速，电机M2逆时针先加速后减速，再停止，并串口打印编码器电机的转速，如此循环。 ![串口打印](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0592_3.png "串口打印")

### 如何驱动一个直流电机？

只需将直流电机连接到M1+、M1-或M2+、M2-接口上，按照上述demo屏蔽编码器相关的功能，设置好频率、占空比、运转方向即可。

|                                                                 |                                         |
| --------------------------------------------------------------- | --------------------------------------- |
| ![warning_yellow.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/Warning_yellow.png "warning_yellow.png") | 
**注：不带编码器的直流电机无法获取速度，只能通过PWM调速！** |

# 兼容性测试




|           |      |      |     |      |
| --------- | ---- | ---- | --- | ---- |
| MCU       | 测试通过 | 测试失败 | 未测试 | 特别标注 |
| 树莓派4B     | √    |      |     |      |
| 树莓派3B     | √    |      |     |      |
| 树莓派3B+    | √    |      |     |      |
| 树莓派Zero W | √    |      |     |      |
| 树莓派2B+    | v    |      |     |      |

# 更多

  - [原理图](https://github.com/Strictus/DFRobot/blob/master/DFR0592/%5BDFR0592%5D_V1.0_-SCH.pdf)


 ![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") [DFRobot商城购买链接](http://www.dfrobot.com.cn/goods-2013.html)