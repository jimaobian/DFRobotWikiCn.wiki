![IO Expansion HAT for Raspberry Pi](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFR0566.jpg "IO Expansion HAT for Raspberry Pi")

# 简介

IO Expansion HAT是一款专为Raspberry Pi开发的IO扩展板，扩展板将树莓派IO口均引出，包含数字端口、模拟端口、PWM端口、IIC端口、UART端口、SPI端口、IIS端口，完美兼容DFRobot的Gravity传感器系列产品，为使用树莓派省去繁琐的接线和故障排除，让学生、开发者、科研工作者可以专注实现自己的项目。 Raspberry Pi的GPIO电平最高为3.3V,该扩展板除了支持3.3V供电的传感器或功能模组外还支持更多产品的使用，以满足你的项目所需：

  - 支持5V供电、3.3V电平的传感器或功能模组（将电源接到5V电源端口）

<!-- end list -->

  - 支持PWM外部供电（6\~12V）

<!-- end list -->

  - 支持多路舵机控制




# 技术规格

  - 驱动主控：STM32
  - 工作电压：5V
  - PWM接口外接电压：6-12V
  - PWM引脚电压：5V
  - 传感器接口电压：3.3V
  - 通信接口：28组数字端口、4组PWM端口、4组模拟端口、3组IIC端口、1组UART端口、4组5V电源端口、1组SPI端口、1组IIS端口
  - 设备地址：0x10
  - 外形尺寸：65\*56mm




# 接口说明

<table>
<tbody>
<tr class="odd">
<td><p><img src="DFR0566-TOP.jpg" title="fig:正面示意图" alt="正面示意图" /> <img src="DFR0566-BOTTOM.jpg" title="fig:底面示意图" alt="底面示意图" /></p>
<table>
<tbody>
<tr class="odd">
</tr>
</tbody>
</table>
<table>
<tbody>
<tr class="odd">
<td><p>''' 丝印 '''</p></td>
<td><p>''' 标号 '''</p></td>
<td><p>''' 功能描述 '''</p></td>
</tr>
<tr class="even">
<td><p>+</p></td>
<td><p>+</p></td>
<td><p>3.3V电源正极</p></td>
</tr>
<tr class="odd">
<td><p>-</p></td>
<td><p>-</p></td>
<td><p>电源负极</p></td>
</tr>
<tr class="even">
<td><p>⊕</p></td>
<td><p>⊕</p></td>
<td><p>接线柱外接电源正极</p></td>
</tr>
<tr class="odd">
<td><p>㊀</p></td>
<td><p>㊀</p></td>
<td><p>接线柱外接电源负极</p></td>
</tr>
<tr class="even">
<td><p>Digital</p></td>
<td><p>0-27</p></td>
<td><p>树莓派GPIO0-GPIO27</p></td>
</tr>
<tr class="odd">
<td><p>PWM</p></td>
<td><p>0-3</p></td>
<td><p>PWM信号输出引脚0-3</p></td>
</tr>
<tr class="even">
<td><p>Analog</p></td>
<td><p>0-3</p></td>
<td><p>模拟信号输入引脚0-3</p></td>
</tr>
<tr class="odd">
<td><p>IIC</p></td>
<td><p>C</p></td>
<td><p>IIC接口时钟线</p></td>
</tr>
<tr class="even">
<td></td>
<td><p>D</p></td>
<td><p>IIC接口数据线</p></td>
</tr>
<tr class="odd">
<td><p>UART</p></td>
<td><p>T</p></td>
<td><p>UART接口发送端</p></td>
</tr>
<tr class="even">
<td></td>
<td><p>R</p></td>
<td><p>UART接口接收端</p></td>
</tr>
<tr class="odd">
<td><p>5V</p></td>
<td><p>5V</p></td>
<td><p>5V电源正极</p></td>
</tr>
<tr class="even">
<td><p>GND</p></td>
<td><p>GND</p></td>
<td><p>电源负极</p></td>
</tr>
<tr class="odd">
<td><p>IIS</p></td>
<td><p>SCK</p></td>
<td><p>IIS串行时钟线</p></td>
</tr>
<tr class="even">
<td></td>
<td><p>DIN</p></td>
<td><p>IIS串行数据输入线</p></td>
</tr>
<tr class="odd">
<td></td>
<td><p>LCK</p></td>
<td><p>IIS左右声道选择线</p></td>
</tr>
<tr class="even">
<td></td>
<td><p>BCK</p></td>
<td><p>IIS系统时钟线</p></td>
</tr>
<tr class="odd">
<td><p>SPI</p></td>
<td><p>MISO</p></td>
<td><p>SPI数据输出线</p></td>
</tr>
<tr class="even">
<td></td>
<td><p>SS</p></td>
<td><p>SPI使能脚</p></td>
</tr>
<tr class="odd">
<td></td>
<td><p>SCLK</p></td>
<td><p>SPI串行时钟线</p></td>
</tr>
<tr class="even">
<td></td>
<td><p>MOSI</p></td>
<td><p>SPI数据输入线</p></td>
</tr>
</tbody>
</table>
<p>
</p>
<table>
<tbody>
<tr class="odd">
<td><figure>
<img src="warning_yellow.png" title="warning_yellow.png" alt="" /><figcaption>warning_yellow.png</figcaption>
</figure></td>
<td><p>
注意：

此扩展板上GPIO编号采用BCM编玛

VP端未外部供电时，PWM端口 ⊕ 电压为5V

VP端外部供电时，PWM端口 ⊕ 电压为VP外部电压6~12V</p></td>
</tr>
</tbody>
</table>
<p>
 
 
 
</p>
<h1 id="教程">教程</h1>
<h3 id="端口及学习指导">端口及学习指导</h3>
<table>
<tbody>
<tr class="odd">
<td><figure>
<img src="DFR0566-1.png" title="数字端口：IO扩展板提供了D0~D27二十八组数字端口，通过树莓派GPIO口（BCM编码）的GPIO0~GPIO27引出。
GPIO学习指导" alt="" /><figcaption>数字端口：IO扩展板提供了D0~D27二十八组数字端口，通过树莓派GPIO口（BCM编码）的GPIO0~GPIO27引出。
<a href="https://www.raspberrypi.org/documentation/usage/gpio/python/README.md?tdsourcetag=s_pctim_aiomsg">GPIO学习指导</a></figcaption>
</figure></td>
<td></td>
<td><figure>
<img src="DFR0566-2.png" title="模拟端口：IO扩展板提供了A0~A3四组模拟端口，扩展板板载MCU STM32，提供12位的ADC，模拟传感器的电压输入12-bit ADC，在模拟数据转换成数字数据后，通过IIC通信将数据发送给树莓派。
下载例程" alt="" /><figcaption>模拟端口：IO扩展板提供了A0~A3四组模拟端口，扩展板板载MCU STM32，提供12位的ADC，模拟传感器的电压输入12-bit ADC，在模拟数据转换成数字数据后，通过IIC通信将数据发送给树莓派。
<a href="https://github.com/DFRobot/DFRobot_RaspberryPi_Expansion_Board.git">下载例程</a></figcaption>
</figure></td>
<td></td>
<td><figure>
<img src="DFR0566-3.png" title="PWM端口：IO扩展板提供了四组PWM端口，连接到STM32的PWM端，树莓派通过IIC通讯将数据发送给STM32实现控制。VP端可外部供电6~12V到PWM端口⊕，当未供电时⊕电压为3.3V。
下载例程" alt="" /><figcaption>PWM端口：IO扩展板提供了四组PWM端口，连接到STM32的PWM端，树莓派通过IIC通讯将数据发送给STM32实现控制。VP端可外部供电6~12V到PWM端口⊕，当未供电时⊕电压为3.3V。
<a href="https://github.com/DFRobot/DFRobot_RaspberryPi_Expansion_Board.git">下载例程</a></figcaption>
</figure></td>
<td></td>
<td><figure>
<img src="DFR0566-0.png" title="UART端口：IO扩展板提供一组UART接口，通过树莓派GPIO口（BCM编码）的GPIO14（TXD）和GPIO15（RXD）引出。
 UART学习指导" alt="" /><figcaption>UART端口：IO扩展板提供一组UART接口，通过树莓派GPIO口（BCM编码）的GPIO14（TXD）和GPIO15（RXD）引出。
 <a href="https://pypi.org/project/pyserial/?tdsourcetag=s_pctim_aiomsg">UART学习指导</a></figcaption>
</figure></td>
</tr>
</tbody>
</table>
<table>
<tbody>
<tr class="odd">
<td><figure>
<img src="DFR0566-4.png" title="IIC端口：IO扩展板提供了三组IIC接口，通过树莓派IIC（BCM编码）的GPIO2（SDA.1）和GPIO3（SCL.1）引出。
 IIC学习指导" alt="" /><figcaption>IIC端口：IO扩展板提供了三组IIC接口，通过树莓派IIC（BCM编码）的GPIO2（SDA.1）和GPIO3（SCL.1）引出。
 <a href="https://pypi.org/project/smbus2/?tdsourcetag=s_pctim_aiomsg">IIC学习指导</a></figcaption>
</figure></td>
<td></td>
<td><figure>
<img src="DFR0566-00.png" title="IIS端口： IO扩展板提供了一组IIS接口，通过树莓派GPIO口（BCM编码)的GIO21（SCK）、GPIO20(DIN)、GPIO19(LCK)、GPIO18(BCK)引出。" alt="" /><figcaption>IIS端口： IO扩展板提供了一组IIS接口，通过树莓派GPIO口（BCM编码)的GIO21（SCK）、GPIO20(DIN)、GPIO19(LCK)、GPIO18(BCK)引出。</figcaption>
</figure></td>
<td></td>
<td><figure>
<img src="DFR0566-7.png" title="SPI端口： IO扩展板直接引出树莓派的一组SPI接口，通过树莓派GPIO口（BCM编码)的GPIO10（MOSI）和GPIO9（MISO）、GPIO11（SCLK）、GPIO8(SS)引出。
 SPI学习指导" alt="" /><figcaption>SPI端口： IO扩展板直接引出树莓派的一组SPI接口，通过树莓派GPIO口（BCM编码)的GPIO10（MOSI）和GPIO9（MISO）、GPIO11（SCLK）、GPIO8(SS)引出。
 <a href="https://pypi.org/project/spidev/?tdsourcetag=s_pctim_aiomsg">SPI学习指导</a></figcaption>
</figure></td>
<td></td>
<td><figure>
<img src="DFR0566-8.png" title="5V电源端口： IO扩展板引出了四组5V电源供电端口，用于满足特殊传感器需要5V供电时使用。
" alt="" /><figcaption>5V电源端口： IO扩展板引出了四组5V电源供电端口，用于满足特殊传感器需要5V供电时使用。
</figcaption>
</figure></td>
</tr>
</tbody>
</table>
<h2 id="例程">例程</h2>
<p>本例程是讲如何在树莓派上扩展板上使用各类端口的传感器。</p>
<ul>
<li><strong>硬件</strong>
<ul>
<li>1 x 树莓派控制板</li>
<li>1 x IO Expansion HAT for Raspberry Pi</li>
<li>1 x HDMI线</li>
<li>1 x 显示屏</li>
<li>1 x 键盘鼠标</li>
</ul></li>
</ul>
<p>
</p>
<h3 id="iic使用步骤和程序运行介绍">IIC使用步骤和程序运行介绍</h3>
<ul>
<li>a.启动树莓派的I2C接口。（SPI开启方式与IIC相同）如已开启，可跳过该步骤。
</li>
</ul>
<p>打开终端（Terminal），键入如下指令，并回车：</p>
<p><code> sudo raspi-config</code></p>
<p>依次“键盘回车键”选择：【 Interfacing Options 】（或者【 Advanced Options 】）-&gt;【 I2C 】-&gt;【 Yes 】-&gt;【 OK 】-&gt;【 Finish 】： <img src="step1.png" title="fig:step 1" alt="step 1" /> <img src="step2.png" title="fig:step 2" alt="step 2" /> <img src="step3.png" title="fig:step 3" alt="step 3" /> <img src="step4.png" title="fig:step 4" alt="step 4" /></p>
<ul>
<li>b.安装Python依赖库与git，树莓派需要联网。如已安装，可跳过该步骤。
</li>
</ul>
<p>在终端中，依次键入如下指令，并回车：</p>
<p><code>sudo apt-get update</code><br />
<code>sudo apt-get install build-essential python-dev python-smbus git</code></p>
<p>
</p>
<ul>
<li>c.下载驱动库，并运行。</li>
</ul>
<p>在终端中，依次键入如下指令，并回车：</p>
<p><code>cd ~</code><br />
<code>git clone </code><a href="https://github.com/DFRobot/DFRobot_RaspberryPi_Expansion_Board.git"><code>https://github.com/DFRobot/DFRobot_RaspberryPi_Expansion_Board.git</code></a></p>
<ul>
<li>在安装好库后，可通过两种方式运行程序：</li>
</ul>
<p>方式1：输入命令</p>
<p><code> cd DFRobot_RaspberryPi_Expansion_Board/raspberry</code><br />
<code> python demo_adc.py</code></p>
<p>方式2：在树莓派系统打开Thonny Python IDE可在下载的文件夹看到下载后的库。 <img src="打开IDE.png" title="fig:打开软件" alt="打开软件" /></p>
<h3 id="iic使用例程">IIC使用例程</h3>
<p>Gravity：IO Expansion HAT for Raspberry Pi 有3路IIC端口，通过树莓派（BCM编码）直接引出。</p>
<p>以SEN0290 Gravity：闪电传感器为例, 点击下载<a href="https://github.com/DFRobot/DFRobot_AS3935.git">闪电传感器库文件</a> 
 或者在终端中，依次键入如下指令，并回车：</p>
<p><code>cd ~</code><br />
<code>git clone </code><a href="https://github.com/DFRobot/DFRobot_AS3935.git"><code>https://github.com/DFRobot/DFRobot_AS3935.git</code></a></p>
<p>下载后运行DFRobot_AS3935_ordinary程序</p>
<pre><code># -*- coding: utf-8 -*-

&#39;&#39;&#39;
 # file DFRobot_AS3935_ordinary.py
#
# SEN0290 Lightning Sensor
# This sensor can detect lightning and display the distance and intensity of the lightning within 40 km
# It can be set as indoor or outdoor mode.
# The module has three I2C, these addresses are:
# AS3935_ADD1  0x01   A0 = 1  A1 = 0
# AS3935_ADD2  0x02   A0 = 0  A1 = 1
# AS3935_ADD3  0x03   A0 = 1  A1 = 1
#
#
# Copyright    [DFRobot](http://www.dfrobot.com), 2018
# Copyright    GNU Lesser General Public License
#
# version  V1.0
# date  2018-11-28

import sys
sys.path.append(&#39;../&#39;)
import time
from DFRobot_AS3935_Lib import DFRobot_AS3935
import RPi.GPIO as GPIO
from datetime import datetime

#I2C address
AS3935_I2C_ADDR1 = 0X01
AS3935_I2C_ADDR2 = 0X02
AS3935_I2C_ADDR3 = 0X03

#Antenna tuning capcitance (must be integer multiple of 8, 8 - 120 pf)
AS3935_CAPACITANCE = 96
IRQ_PIN = 7

#Indoor/outdoor mode selection
AS3935_INDOORS = 0
AS3935_OUTDOORS = 1
AS3935_MODE = AS3935_INDOORS

#Enable/disable disturber detection
AS3935_DIST_DIS = 0
AS3935_DIST_EN = 1
AS3935_DIST = AS3935_DIST_EN

GPIO.setmode(GPIO.BOARD)

sensor = DFRobot_AS3935(AS3935_I2C_ADDR3, bus = 1)
if (sensor.reset()):
    print(&quot;init sensor sucess.&quot;)
else:
    print(&quot;init sensor fail&quot;)
    while True:
        pass

#Configure sensor
sensor.manualCal(AS3935_CAPACITANCE, AS3935_MODE, AS3935_DIST)

# Connect the IRQ and GND pin to the oscilloscope.
# uncomment the following sentences to fine tune the antenna for better performance.
# This will dispaly the antenna&#39;s resonance frequency/16 on IRQ pin (The resonance frequency will be divided by 16 on this pin)
# Tuning AS3935_CAPACITANCE to make the frequency within 500/16 kHz plus 3.5% to 500/16 kHz minus 3.5%
#
# sensor.setLcoFdiv(0)
# sensor.setIrqOutputSource(3)

#view all register data
#sensor.printAllRegs()

def callback_handle(channel):
    global sensor
    time.sleep(0.005)
    intSrc = sensor.getInterruptSrc()
    if intSrc == 1:
        lightningDistKm = sensor.getLightningDistKm()
        print(&#39;Lightning occurs!&#39;)
        print(&#39;Distance: %dkm&#39;%lightningDistKm)

        lightningEnergyVal = sensor.getStrikeEnergyRaw()
        print(&#39;Intensity: %d &#39;%lightningEnergyVal)
    elif intSrc == 2:
        print(&#39;Disturber discovered!&#39;)
    elif intSrc == 3:
        print(&#39;Noise level too high!&#39;)
    else:
        pass
#Set to input mode
GPIO.setup(IRQ_PIN, GPIO.IN)
#Set the interrupt pin, the interrupt function, rising along the trigger
GPIO.add_event_detect(IRQ_PIN, GPIO.RISING, callback = callback_handle)
print(&quot;start lightning detect.&quot;)

while True:
    time.sleep(1.0)</code></pre></td>
</tr>
</tbody>
</table>

  - 当发生闪电时，中断报警引脚IRQ产生中断脉冲，触发主控显示闪电报警中断“Lightning occurs\!”，并显示闪电发生距离和强度。
  - 当模块附近有电磁干扰，模块会提示附近有干扰源“Disturber discovered\!”，若干扰噪声过大，模块也会发出干扰噪声过大的警报“Noise level too high\!”。




  -
    ![SEN0290_RP3_result.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/SEN0290_RP3_result.png "SEN0290_RP3_result.png")




### 舵机控制例程

Gravity：IO Expansion HAT for Raspberry Pi拥有4路PWM接口，方便用户在树莓派上使用

在终端依次键入如下指令回车安装库：

`cd ~`
`git clone `<https://github.com/DFRobot/DFRobot_RaspberryPi_Expansion_Board.git>

下载后运行demo_servo程序 结果可观察到舵机从0°到180°和180°到0°转动，退出运行可点击键盘:ctrl+c

    # -*- coding:utf-8 -*-

    '''
      # demo_servo.py
      #
      # Connect board with raspberryPi.
      # Run this demo.
      #
      # Connect servo to one of pwm channels
      # All or part servos will move to 0 degree, then move to 180 degree, then loop
      # Test Servo: https://www.dfrobot.com/product-255.html
      # Warning: Servos must connect to pwm channel, otherwise may destory Pi IO
      #
      # Copyright   [DFRobot](http://www.dfrobot.com), 2016
      # Copyright   GNU Lesser General Public License
      #
      # version  V1.0
      # date  2019-3-28
    '''

    import time

    from DFRobot_RaspberryPi_Expansion_Board import DFRobot_Expansion_Board_IIC as Board
    from DFRobot_RaspberryPi_Expansion_Board import DFRobot_Expansion_Board_Servo as Servo

    board = Board(1, 0x10)    # Select i2c bus 1, set address to 0x10
    servo = Servo(board)

    ''' print last operate status, users can use this variable to determine the result of a function call. '''
    def print_board_status():
      if board.last_operate_status == board.STA_OK:
        print("board status: everything ok")
      elif board.last_operate_status == board.STA_ERR:
        print("board status: unexpected error")
      elif board.last_operate_status == board.STA_ERR_DEVICE_NOT_DETECTED:
        print("board status: device not detected")
      elif board.last_operate_status == board.STA_ERR_PARAMETER:
        print("board status: parameter error")
      elif board.last_operate_status == board.STA_ERR_SOFT_VERSION:
        print("board status: unsupport board framware version")

    if __name__ == "__main__":

      while board.begin() != board.STA_OK:    # Board begin and check board status
        print_board_status()
        print("board begin faild")
        time.sleep(2)
      print("board begin success")

      servo.begin()   # servo control begin

      while True:
        print("servo move to 0")
        servo.move(board.ALL, 0)
        time.sleep(1)
        print("servo move to 180")
        servo.move(board.ALL, 180)
        time.sleep(1)

        print("part servos move to 0")
        servo.move(0, 0)  #pwm0
        #servo.move(1, 0)  #pwm1
        #servo.move(2, 0)  #pwm2
        #servo.move(3, 0)  #pwm3
        time.sleep(1)
        print("part servos move to 180")
        servo.move(0, 180)  #pwm0
        #servo.move(1, 180)  #pwm1
        #servo.move(2, 180)  #pwm2
        #servo.move(3, 180)  #pwm3
        time.sleep(1)




### 数字端口例程

  - 此时在扩展板27脚插上LED灯可观察到LED不停亮灭

<!-- end list -->

    import RPi.GPIO as GPIO
    import time
    import atexit
    blinkPin=27
    atexit.register(GPIO.cleanup)
    GPIO.setmode(GPIO.BCM)
    GPIO.setup(blinkPin,GPIO.OUT)
    while True:
        GPIO.output(blinkPin,GPIO.HIGH)
        time.sleep(1)
        GPIO.output(blinkPin,GPIO.LOW)
        time.sleep(1)




### UART串口例程

Gravity：IO Expansion HAT for Raspberry Pi 有1路UART端口，通过树莓派（BCM编码）直接引出。

以SEN0285 Gesture\&Touch Sensor传感器为例, 点击下载[DFRobot_Gesture_Touch库文件](https://github.com/DFRobot/DFRobot_Gesture_Touch) 
 或者在终端中，依次键入如下指令，并回车：

`cd ~`
`git clone `<https://github.com/DFRobot/DFRobot_Gesture_Touch.git>

下载后运行demo_gesture_touch程序 


### 模拟端口例程

Gravity：IO Expansion HAT for Raspberry Pi拥有4路模拟端口, 在终端中，依次键入如下指令回车安装库：

`cd ~`
`git clone `<https://github.com/DFRobot/DFRobot_RaspberryPi_Expansion_Board.git>

下载后运行demo_adc程序

    # -*- coding:utf-8 -*-

    '''
      # demo_adc.py
      #
      # Connect board with raspberryPi.
      # Run this demo.
      #
      # All or part adc channels value will print on terminal
      #
      # Copyright   [DFRobot](http://www.dfrobot.com), 2016
      # Copyright   GNU Lesser General Public License
      #
      # version  V1.0
      # date  2019-3-28
    '''

    import time

    from DFRobot_RaspberryPi_Expansion_Board import DFRobot_Expansion_Board_IIC as Board

    board = Board(1, 0x10)    # Select i2c bus 1, set address to 0x10

    def board_detect():
      l = board.detecte()
      print("Board list conform:")
      print(l)

    ''' print last operate status, users can use this variable to determine the result of a function call. '''
    def print_board_status():
      if board.last_operate_status == board.STA_OK:
        print("board status: everything ok")
      elif board.last_operate_status == board.STA_ERR:
        print("board status: unexpected error")
      elif board.last_operate_status == board.STA_ERR_DEVICE_NOT_DETECTED:
        print("board status: device not detected")
      elif board.last_operate_status == board.STA_ERR_PARAMETER:
        print("board status: parameter error")
      elif board.last_operate_status == board.STA_ERR_SOFT_VERSION:
        print("board status: unsupport board framware version")

    if __name__ == "__main__":

      board_detect()    # If you forget address you had set, use this to detected them, must have class instance

      # Set board controler address, use it carefully, reboot module to make it effective
      '''
      board.set_addr(0x10)
      if board.last_operate_status != board.STA_OK:
        print("set board address faild")
      else:
        print("set board address success")
      '''

      while board.begin() != board.STA_OK:    # Board begin and check board status
        print_board_status()
        print("board begin faild")
        time.sleep(2)
      print("board begin success")

      board.set_adc_enable()
      # board.set_adc_disable()

      while True:
        val = board.get_adc_value(board.A0)   # A0 channels read
        #val = board.get_adc_value(board.A1)   # A1 channels read
        #val = board.get_adc_value(board.A2)   # A2 channels read
        #val = board.get_adc_value(board.A3)   # A3 channels read
        print("channel: A0, value: %d" %val)
        print("")

        time.sleep(2)

### PWM例程

Gravity：IO Expansion HAT for Raspberry Pi拥有4路PWM端口 在终端中，依次键入如下指令回车安装库：

`cd ~`
`git clone `<https://github.com/DFRobot/DFRobot_RaspberryPi_Expansion_Board.git>

下载后运行demo_pwm程序

```

# -*- coding:utf-8 -*-

'''
  # demo_pwm.py
  #
  # Connect board with raspberryPi.
  # Run this demo.
  #
  # All pwm channel will set frequency to 1000HZ, duty to 50%, attention: PWM voltage depends on independent power supply
  # If there is DC motors connect to pwm channle, they will move slow to fast, then loop
  #
  # Copyright   [DFRobot](http://www.dfrobot.com), 2016
  # Copyright   GNU Lesser General Public License
  #
  # version  V1.0
  # date  2019-3-28
'''

import time

from DFRobot_RaspberryPi_Expansion_Board import DFRobot_Expansion_Board_IIC as Board

board = Board(1, 0x10)    # Select i2c bus 1, set address to 0x10

def board_detect():
  l = board.detecte()
  print("Board list conform:")
  print(l)

''' print last operate status, users can use this variable to determine the result of a function call. '''
def print_board_status():
  if board.last_operate_status == board.STA_OK:
    print("board status: everything ok")
  elif board.last_operate_status == board.STA_ERR:
    print("board status: unexpected error")
  elif board.last_operate_status == board.STA_ERR_DEVICE_NOT_DETECTED:
    print("board status: device not detected")
  elif board.last_operate_status == board.STA_ERR_PARAMETER:
    print("board status: parameter error")
  elif board.last_operate_status == board.STA_ERR_SOFT_VERSION:
    print("board status: unsupport board framware version")

if __name__ == "__main__":

  board_detect()    # If you forget address you had set, use this to detected them, must have class instance

  # Set board controler address, use it carefully, reboot module to make it effective
  '''
  board.set_addr(0x10)
  if board.last_operate_status != board.STA_OK:
    print("set board address faild")
  else:
    print("set board address success")
  '''

  while board.begin() != board.STA_OK:    # Board begin and check board status
    print_board_status()
    print("board begin faild")
    time.sleep(2)
  print("board begin success")

  board.set_pwm_enable()                # Pwm channel need external power
  # board.set_pwm_disable()
  board.set_pwm_frequency(1000)         # Set frequency to 1000HZ, Attention: PWM voltage depends on independent power supply

  while True:
    print("set all pwm channels duty to 30%")
    board.set_pwm_duty(board.ALL, 30)   # Set all pwm channels duty
    time.sleep(1)

    print("set part pwm channels duty to 60%")
    board.set_pwm_duty(0, 60)   # Set pwm0 channels duty
    #board.set_pwm_duty(1, 70)  # Set pwm1 channels duty
    #board.set_pwm_duty(2, 80)  # Set pwm2 channels duty
    #board.set_pwm_duty(3, 90)  # Set pwm3 channels duty
    time.sleep(1)
```

### SPI端口例程

DFR0413 0.96 Inch OLED Display Module For Raspberry Pi [WIKI链接](http://wiki.dfrobot.com.cn/index.php?title=_SKU:DFR0413_0.96_Inch_OLED_Display_Module_For_Raspberry_Pi)

## 常见问题

还没有客户对此产品有任何问题，欢迎通过qq或者论坛联系我们！

|                                                                                        |
| -------------------------------------------------------------------------------------- |
| 
更多问题及有趣的应用，可以 [**访问论坛**](http://www.dfrobot.com.cn/community/forum.php) 进行查阅或发帖。 |




## 更多

  - 有趣的应用链接
  - 相关下载链接
  - 推荐阅读链接
  - 旧版本维库的链接


 ![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") [DFRobot商城购买链接](http://www.dfrobot.com.cn/goods-2041.html)