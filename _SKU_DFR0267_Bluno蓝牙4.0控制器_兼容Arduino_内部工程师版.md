![BLuno 控制器(SKU:DFR0267）](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/BLuno.jpg "BLuno 控制器(SKU:DFR0267）")

## 概 述

蓝牙4.0作为一项全新推出的技术，现在已经获得了广泛的支持。其中的BLE（Bluetooth Low Energy）功能更是为小数据低功耗传输提供了很大的便利，一般一颗纽扣电池可以支持一个BLE设备工作半年以上时间。在医疗电子，可穿戴设备和物联网领域拥有广阔的前景。 相对于wifi，BLE设备可以在没有路由器的情况下与蓝牙主机（如iOS设备，Android手机，PC等）进行连接，传输数据，具有价格更低，功耗更低，使用更便捷的优势。 相对于zigbee，二者功耗类似。但蓝牙4.0现在已经成为了手机的标配，所以BLE在网络节点较少的时候，拥有更便捷的优势。 BLUno（布鲁诺）是DFRobot开发的一款板载支持BLE（蓝牙4.0 Bluetooth Low Energy）的arduino兼容板，BLUno在从机模式下可以通过蓝牙4.0与其他任何支持蓝牙4.0的设备（例如iOS设备，Android PC等）进行数据通信。BLUno采用板载支持BLE的方式，相对于其他支持BLE的Arduino模块，具有非常高的性价比与易用性。

## 性能描述

  - CPU:Atmega 328
  - BLE芯片:CC2540
  - 工作电源：+4.5V至+5.3V
  - 工作电流：最大500mA
  - 工作温度范围：-10℃～＋50℃

## 硬件特性

  - 支持AT指令

把开关拨到AT模式，arduino即可用AT指令控制BLE芯片，这种模式下也可以使PC的usb串口发送AT指令控制BLE芯片。

  - 支持主从机切换

可以通过AT指令使BLuno工作在主机模式下或从机模式下。

  - 支持串口透�

把开关拨到NORM模式下，这个模块就是一个蓝牙透传模块。

  - 支持蓝牙远程更新Arduino程序

在NORM模式可以使用主机模式为另一个BLUno下载Arduino程序。

  - 支持蓝牙HID

在AT模式下，可以把模块配置成支持HID模式，在这种模式下，可以与支持蓝牙4.0的主机进行HID连接，作为蓝牙主机的键盘使用。

  - 支持通过usb更新BLE芯片程序

可以通过u盘方式直接对BLE芯片的程序进行更新，方便用户操作。

## 硬件介绍

  - 模式转换开关的使用方法

当开关拨到AT的时候，arduino串口与usb串口通过AT命令方式控制BLE芯片。 当开关拨到NORM的时候，arduino串口与usb串口的数据直接被BLE芯片转发。

  - Boot按钮的使用方法

使用Boot按钮的目的是让用户使用usb串口直接更新BLE芯片的程序。想要进入Boot模式，那么先让BLUno断电，再按住Boot按钮，然后插入usb口，大概1s后松开Boot按钮，即进入了Boot模式。之后的操作参考后面章节 通过USB方式升级固件

  - LINK和PAIR指示灯

当BLUno与其他BLE设备建立连接后，Link指示灯将点亮，当BLUno与其他BLE设备断开连接后，Link指示灯将熄灭。 当BLUno与其他BLE设备建立配对后，PAIR灯将点亮。当BLUno与其他BLE设备解除配对后，PAIR灯将熄灭。

  - 传输距离

BLUno与Nexus 4连接的实测距离大于70m BLUno与BLUno连接的实测距离大于120m BLUno无线下载实测距离大于70m

## AT指令介绍

需要把模式切换开关拨到AT，BLE芯片重启后AT指令生效

  - 1\. AT+FSM

这是设置BLE芯片工作模式的命令，使用参数如下：

AT+FSM=FSM_TRANS_USB_COM_BLE\\r\\n
 设置USB转串口模式，开启BLE功能。

AT+FSM=FSM_HID_USB_COM_BLE_AT\\r\\n
 设置USB转串口模式，开启BLE HID功能

AT+FSM=？ 查询当前BLE芯片的工作模式

部分工作模式暂时不向用户公开，仅做内部调试使用。 默认值为FSM_TRANS_USB_COM_BLE\\r\\n


  - 2\. AT+ROLE

设置BLE芯片工作模式，使用参数如下：

AT+ROLE=ROLE_CENTRAL\\r\\n
 设置BLE工作在主机状态下。

AT+ROLE=ROLE_PERIPHERAL\\r\\n
 设置BLE工作在从机状态下。

AT+ROLE=?\\r\\n
 查询当前BLE芯片的主从机状态。 默认值为ROLE_PERIPHERAL

  - 3\. AT+UART

设置BLE芯片物理串口的波特率，使用参数如下：

AT+UART=9600\\r\\n
 设置BLE芯片物理串口波特率为9600（这个参数还可以是19200/ 38400/57600/115200）。

AT+UART=？ 查询当前BLE芯片物理串口的波特率。 默认值为115200,8,N,1

  - 4\. AT+CMODE

设置BLE芯片连接模式，使用参数如下：

AT+CMODE=UNIQUE\\r\\n
 设置BLE芯片连接模式为指定蓝牙地址连接模式（指定蓝牙地址由BIND命令设置）。

AT+CMODE=ANYONE\\r\\n
 设置BLE芯片连接模式为任意蓝牙地址连接模式（不受BIND命令设置地址的约束）。

AT+CMODE=?\\r\\n
 查询当前BLE芯片连接模式。 默认值为ANYONE

  - 5\. AT+BIND

设置BLE芯片绑定蓝牙地址，使用参数如下：

AT+BIND=蓝牙地址(如0x0017ea9397e1)\\r\\n
 设置BLE芯片连接模式为指定蓝牙地址连接模式（指定蓝牙地址由BIND命令设置）。

AT+BIND=?\\r\\n
 查询当前BLE芯片绑定蓝牙地址。 默认值为0x000000000000

  - 6\. AT+MAC

查询BLE芯片MAC地址，使用参数如下：

AT+MAC=?\\r\\n
 查询当前BLE芯片MAC地址。

  - 7\. AT+NAME

设置和查询当前设备名称，使用参数如下：

AT+NAME=用户指定的设备名称\\r\\n
 设置模块名称。ascii码形式，小于等于13字节
 AT+NAME=?\\r\\n
 查询当前模块名称
 默认值为DFBLEduinoV1.0。这个值会根据不同的版本更新。


  - 7\. AT+SETTING

快速配置命令，使用参数如下:
 AT+SETTING=DEFAULT\\r\\n 将系统设置为默认从机模式，一切使用默认配置。
 AT+SETTING=DEFPERIPHERAL\\r\\n 将系统设置为默认从机模式，一切使用默认配置。
 AT+SETTING=DEFCENTRAL\\r\\n 设置成默认主机,参数使用默认配置。


AT+SETTING=?\\r\\n
 查询当前模块的配置
 根据上面的设置，返回值为DEFPERIPHERAL或DEFCENTRAL。
 当用户更改了其他选项后，便不再是默认配置了，返回值会变为UNKNOWN\\r\\n


  - 8\. AT+RSSI

返回当前的RSSI值。使用参数如下：
 AT+RSSI=?\\r\\n
 未连接状态下返回-000,连接后返回真是的RSSI值。


  - 9\. AT+MAJOR

设置iBeacons的MAJOR号，使用参数如下：

AT+MAJOR=数字（0-65535）\\r\\n
 设置iBeacons的MAJOR号。

AT+MAJOR=?\\r\\n 查询当前iBeacons的MAJOR号。 默认值为0

  - 10\. AT+MINOR

设置iBeacons的MINOR号，使用参数如下：

AT+MINOR=数字（0-65535）\\r\\n
 设置iBeacons的MAJOR号。

AT+MINOR=?\\r\\n 查询当前iBeacons的MINOR号。 默认值为0

  - 11\. AT+USBDEBUG

控制蓝牙数据是否通过USB口打印出来，使用参数如下：


AT+USBDEBUG=ON\\r\\n
 开启蓝牙数据通过USB串口打印开关。


AT+USBDEBUG=OFF\\r\\n
 关闭蓝牙数据通过USB串口打印开关。

AT+USBDEBUG=?
 查询当前蓝牙数据开关的状态。返回值为ON\\r\\n或OFF\\r\\n
 默认值为OFF

  - 12\. AT+BLUNODEBUG

控制蓝牙已连接状态下，BLE芯片串口接收到的数据是否通过usb串口打印出来。 AT+BLUNODEBUG=ON\\r\\n
 控制蓝牙已连接状态下，BLE芯片串口接收到的数据通过usb串口打印出来。


AT+BLUNODEBUG=OFF\\r\\n
 控制蓝牙已连接状态下，BLE芯片串口接收到的数据不通过usb串口打印出来。


AT+BLUNODEBUG=?
 查询蓝牙已连接状态下，BLE芯片串口接收到的数据是否通过usb串口打印出来。返回值为ON\\r\\n或OFF\\r\\n
 默认值为ON

  - 13\. AT+IBEACONS

控制蓝牙数据是否通过USB口打印出来，使用参数如下：


AT+IBEACONS=ON\\r\\n
 开启ibeacons广播。


AT+IBEACONS=OFF\\r\\n
 关闭ibeacons广播。

AT+USBDEBUG=?
 查询当前ibeacons广播的状态。返回值为ON\\r\\n或OFF\\r\\n
 默认值为ON

  - 14\. AT+TXPOWER

设置蓝牙发射功率，使用参数如下：


AT+TXPOWER=4或0或-6或-23\\r\\n
 设置发设功率。


AT+TXPOWER=?
 查询当前发射功率。返回值为上面设置的值，默认为000\\r\\n


  - 15\. AT+VERSION

查看固件版本，使用参数如下：


AT+VERSION=?\\r\\n
 返回值为当前固件版本，如V1.6\\r\\n。


AT+TXPOWER=?
 查询当前发射功率。返回值为上面设置的值，默认为000\\r\\n


  - 16\. AT+RESTART

AT+RESTART\\r\\n
 重启BLE芯片

## 功能演示

  - 1\. 两块BLUno串口透�

1\. 准备两块BLUno模块A和模块B
 2. 将模块A的模式开关拨到AT模式，连接usb口供电
 3. 打开此usb串口
 4. 发送AT+ROLE=ROLE_CENTRAL\\r\\n命令
 5. 发送AT+FSM=FSM_TRANS_USB_COM_BLE\\r\\n命令(4.5两部也可使用一个快捷命令AT+SETTING=DEFCENTRAL\\r\\n)
 6. 关闭usb串口，拔下usb插头，将模块A的模式开关拨到NORM模式
 7. 将模块B的模式开关拨到AT模式，连接usb口供电
 8. 打开此usb串口
 9. 发送AT+ROLE=ROLE_PERIPHERAL\\r\\n命令
 10. 发送AT+FSM=FSM_TRANS_USB_COM_BLE\\r\\n命令(9.10两部也可使用一个快捷命令AT+SETTING=DEFAULT\\r\\n)
 11. 关闭usb串口，拔下usb插头，将模块B的模式开关拨到NORM模式
 12. 插入模块A和模块B的usb插头，等待两个Link的灯都亮起来。这是，两边便可建立起蓝牙透明串口通信了


  - 2\. 两块BLUno远程下载Arduino程序

1\. 先建立两块BLUno串口透传
 2. 打开Arduino IDE
 3. 打开一个应用Arduino程序
 4. 选中使用BLE主机的usb串口
 5. 点击Upload，即可为从机更新此Arduino程序


  - 3\. BLUno与Android手机通信

1\. 将BLUno的模式开关拨到AT模式，连接usb口供电
 2. 打开此usb串口
 3. 发送AT+ROLE=ROLE_PERIPHERAL\\r\\n命令
 4. 发送AT+FSM=FSM_TRANS_USB_COM_BLE\\r\\n命令(3.4两部也可使用一个快捷命令AT+SETTING=DEFAULT\\r\\n)
 5. 关闭usb串口，拔下usb插头，将BLUno的模式开关拨到NORM模式
 6. 插入BLUno的usb插头。启动手机App，双方即可通信


  - 4\. BLUno与iOS设备通信

1\. 将BLUno的模式开关拨到AT模式，连接usb口供电


2\. 打开此usb串口
 3. 发送AT+ROLE=ROLE_PERIPHERAL\\r\\n命令
 4. 发送AT+FSM=FSM_TRANS_USB_COM_BLE\\r\\n命令(3.4两部也可使用一个快捷命令AT+SETTING=DEFAULT\\r\\n)
 4. 关闭usb串口，拔下usb插头，将BLUno的模式开关拨到NORM模式
 5. 插入BLUno的usb插头。启动手机App，双方即可通信


  - 5\. BLUno与PC建立蓝牙HID连接(目前测试win7和win8都可以实现此功能,xp搜索不到设备)

1\. 将BLUno的模式开关拨到AT模式，连接usb口供电
 2. 打开此usb串口
 3. 发送AT+ROLE=ROLE_PERIPHERAL\\r\\n命令
 4. 发送AT+FSM= FSM_HID_USB_COM_BLE_AT\\r\\n命令
 6. 关闭usb串口，拔下并重新插入BLUno的usb插头。或者发送AT+RESTART\\r\\n命令
 7. 安装CSR蓝牙驱动程序
 ![搜索设备](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/csr_driver_version.png "搜索设备")
 8. 在电脑上插入CSR的蓝牙适配器(如下图)
 ![搜索设备](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/CSR_BT_ADAPTER.png "搜索设备")
 9. 在计算机中上点击 "我的蓝牙设备" 在添加设备下拉菜单中选择 "全部"
 ![搜索设备](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/bluno_hid_search.png "搜索设备")
 10. 在外设栏中,我们看到了一个DFBLEduinoV1.0的设备,显示图标是一个键盘
 ![搜索设备](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/bluno_hid_conn1.png "搜索设备")
 11. 选中键盘,点击下一步
 ![搜索设备](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/bluno_hid_conn2.png "搜索设备")
 12. 配对后,双方的连接便建立起来了
 ![搜索设备](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/bluno_hid_conn_finish.png "搜索设备")


  - 6\. 使用BLUno控制PC的nes模拟器

1\. 把DFBLE库复制到Arduino的Libraries里边
 2. 用Arduino IDE打来blehid.ino文件，为BLUno的Arduino下载这个程序。在BLUno上插入input shield V2板子
 ![搜索设备](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/bluno_Image009.jpg "搜索设备")
 3. 使用上面的方法，与PC建立连接
 4. 打开nes模拟器，设置按键如下
 ![搜索设备](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/bluno_Image010.jpg "搜索设备")
 5. 之后，开启你的nes游戏之旅吧


  - 7\. 通过USB方式升级固件

1\. 按下Boot按钮后，插入usb线，供电后松开Boot按键，模块便进入usb升级方式，这是，pc上会弹出一个u盘
 ![搜索设备](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/bluno_Image011.jpg "搜索设备")
 2. 双击打开这个u盘，可以看到里边有两个文件，删除掉里边的bin文件，删除后，u盘会重启，重新进入u盘模式
 ![搜索设备](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/bluno_Image012.jpg "搜索设备")
 3. 再次弹出u盘后，将新发布的bin文件拷贝到u盘中，完成后，系统自动重启，新的固件便可以使用了
 4. 将开关拨到AT模式，启动我们的解密器软件（确认可以连接到互联网），点击解密。新的固件将被解密，用户可以正常使用了。（除非重大升级，否则不用解密即可直接使用）。


## 相关资料

## V1.6版本之后的新固件特性

  - 1\. V1.7以及以后的版本需要使用专用软件进行升级，不能再用U盘模式升级了，对于使用u盘boot的老用户，可以用下面的方法升级bootloader。

1\. 将UBL2SBL.bin拷贝到U盘中。 2. 等待一下，可以看到LINK和PAIR灯交替亮，这表明bootloader升级成功了。 3. 按住boot按键，usb连接到PC或MAC。 4. 打开blunoFWDownloader软件，选择对应的串口和文件，点击下载按钮即可完成升级。

  - 2\. V1.7版本固件增加和改变的功能


1\. 添加命令AT+PASSWORD，密码长度不超过8位，密码名称不能使FORBID默认密码是DFRobot
 使用范例：
 AT+PASSWORD=?（此命令USB和串口为查询密码，BLE为不可用，返回OPERATE FORBID）
 AT+PASSWORD=abc（此命令USB和串口为设置新密码，BLE为匹配密码，匹配成功返回OK，失败返回PASSWORD ERROR）
 2. USB和串口可以设置和查询密码。
 3. 通过DFB2可以发送AT指令，在没有匹配密码前，发AT指令返回AT FORBID 。匹配密码后，正常返回。 


  - 3\. V1.8版本固件增加和改变的功能


1\. 通过+++切换到AT模式（COM和USB都支持，并且互补影响）。
 2. 多主机多从机通过BIND实现固定连接，保证不连错（10台测试通过）。（Bug fixed）
 3. malloc导致heap不足，蓝牙连接失败的Bug。（Bug Fixed）
 4. AT开关失效（焊接了开关的板子不要使用AT+P07+OUT=1或AT+P07+OUT=1指令来设置IO口）。
 5. 打开USB串口，COM口将自动切回到Normal模式（退出AT模式），并清空所有CC2540缓存的数据。这是为了完成下载。
 6. 添加命令CURRUART命令，用于设置临时的波特率。在无线下载的时候用于动态波特率切换。比如1280使用的是57600波特率，2560和uno使用的是115200波特率下载。我们的BLE-Link要做成万金油，插到什么上面，上位机直接就可以下载的目的。
 7. 优化程序，heap段增加到1550 bytes。这个版本的固件可以为1280和2560下载程序。
 8. 使用自己的avrdude.exe，替换官方的，来实现无线下载。
 9. 增加AT控制GPIO的指令，支持GPIO输入输出，ADC读取。读取ADC示例：AT+P06+ADC=? 读取数字IO口示例AT+P06+IN=? 控制数据IO口示例AT+P06+OUT=? 

 

