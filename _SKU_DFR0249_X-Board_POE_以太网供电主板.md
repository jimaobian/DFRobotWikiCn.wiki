![X-Board POE](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/X-Board_POE.jpg "X-Board POE")

# 概述

X-Board POE是一款支持POE网线供电的以太网模块，该模块兼容Maple IDE。该模块具有5个外接引脚（可实现I/O、模拟输入、IIC、UART）、板上带有XBEE接口、TF卡插槽及RJ45网口。

# 供电

该模块提供两种供电方式：

1.  通过支持POE供电的路由或交换机连接网口实现供电；
2.  通过MicroUsb接口通过USB供电。

# 指示灯

  - POWER：电源指示灯（红色）
  - TEST：主板启动指示灯（绿色）
  - LINK：网口数据传输指示灯（绿色）
  - SPEED：网口连接速度指示灯（高速：黄色）
  - XBEE：XBEE模块工作指示灯（蓝色）

# 按键及开关

1.  按键：复位按钮
2.  开关：3V/5V切换输出

# 引脚及功能

排针三排五列，其中三排分别为：GND（未接入模块提供地）、3V/5V（为接入模块供电）、I/O引脚（D3、D10、D11可做I/O与模拟输入，D0、D1可做I/O，UART3、IIC2）。

# XBEE与FT卡插槽

XBEE通过UART实现无线传输数据，TF卡通过SPI实现数据存储。

# 测试方法

1.  通过USB线或网线连接支持POE供电设备为XX-Board POE供电，如供电成功，XX-Board POE主板上红色Power灯点亮。
2.  将W5200与TF卡库文件解压并复制到Maple IDE安装目录下的”libraries“文件夹中。
3.  使用USB线连接主板与电脑，按下rest键短接BOOT0，松开rest键，保持BOOT0短接直到test灯一直慢闪，运行Maple IDE，选择主板类型“Tools”--\>“Board”--\>“leaflabs Maple Mini Rev 2 to Flash”，打开测试代码并下载到主板。
4.  程序下载成功后，主板连接路由会自动获取ip（如没有自动获取，rest复位主板即可），通过Maple IDE的虚拟串口看待主板反馈的信息，在虚拟串口输入ip并发送后，虚拟串口会返回主板获得的ip地址。
5.  处于同一局域网的PC通过浏览器访问主板的ip，可以看到主板上I/O接口上D11、D10、D3输入的模拟量，同时主板将PC机发来的访问信息保存到SD卡“aa.txt”上。

# 代码

    #include <Ethernet.h>
    #include <SD_SPI.h>

    byte mac[] = { 0x0E, 0xAD, 0xBE, 0xEF, 0xFE, 0x1D };  //定义网卡MAC地址
    unsigned char readip[] = {0,0,0,0};  //用于存放网卡通过DHCP获取的ip地址
    char ipbuf[20];  //存放字符串格式的ip
    char cmdbuf[30];  //存放从虚拟串口获取的指令
    int cmdcount =0;  //从虚拟串口获取字符个数

    FATFS fs;  //定义TF卡设备
    FIL file;  //定义文件指针
    FRESULT res;  //定义文件操作返回结果

    EthernetServer server(80);  //HTTP默认端口号80

    void setup()
    {
      pinInit();

      //TF卡初始化
      SD_SPI_Configuration();
      res = f_mount(0,&fs);
      if(res != FR_OK)
      {
        SerialUSB.println("SD card mount fail!");
      }

      // 网卡通过DHCP方式获取IP地址，并通过虚拟串口显示
      Ethernet.begin(mac);
      W5100.getIPAddress(readip);
      int iplen = sprintf(ipbuf,"%d.%d.%d.%d",readip[0],readip[1],readip[2],readip[3]);
      *(ipbuf + iplen) = '\0';
      SerialUSB.println(ipbuf);
      server.begin();
    }

    void loop()
    {
      getCmd();  //获取并执行串口控制指令（暂只具有显示IP指令）

      EthernetClient client = server.available();//创建网络监听

      //当创建监听网络后，在SD卡打开“aa.txt”（不存在即创建并打开）文件，以存储将要接受到的数据
      if (client)
      {
        toggleLED();
        res = f_open(&file,"aa.txt",FA_OPEN_ALWAYS | FA_WRITE);
        if(res != FR_OK)
        {
          SerialUSB.println("error : creat file!");
        }

        boolean currentLineIsBlank = true;
        while (client.connected())  //与客户端建立连接
        {
          if (client.available())  //客户端有数据要发送
          {
            char c = client.read();  //读取客户端数据
            if(res == FR_OK )
            {
              fputc(c,&file);  //将接收的数据写入SD“aa.txt”中
            }
            if (c == '\n' && currentLineIsBlank) {
              // 发送HTTP数据到客户端
              client.println("HTTP/1.1 200 OK");
              client.println("Content-Type: text/html");
              client.println();

              // 发送3个模拟输入口读取的数据到客户端
              client.print("analog input ");
              client.print("1");
              client.print(" is ");
              client.print(analogRead(11));
              client.println("<br />");
              client.print("analog input ");
              client.print("2");
              client.print(" is ");
              client.print(analogRead(10));
              client.println("<br />");
              client.print("analog input ");
              client.print("3");
              client.print(" is ");
              client.print(analogRead(3));
              client.println("<br />");
              break;
            }
            if (c == '\n') {
              currentLineIsBlank = true;
            }
            else if (c != '\r') {
              currentLineIsBlank = false;
            }
          }
        }

        f_close(&file);  //关闭“aa.txt”文件
        delay(1);//等待客户端接收数据
        client.stop(); //断开与客户端连接
      }
    }

    //引脚初始化
    void pinInit()
    {
      pinMode(31,OUTPUT);
      pinMode(27,OUTPUT);
      pinMode(22,OUTPUT);
      pinMode(21,INPUT);
      pinMode(11,INPUT_ANALOG);
      pinMode(10,INPUT_ANALOG);
      pinMode(3,INPUT_ANALOG);
      pinMode(BOARD_LED_PIN, OUTPUT);

      digitalWrite(22,LOW);
      digitalWrite(27,LOW);
      delay(10);
      digitalWrite(27,HIGH);
      delay(200);
    }

    //获取并执行虚拟串口指令
    void getCmd()
    {
      cmdcount =  SerialUSB.available();
      if(cmdcount != 0)
      {
        int i;
        for(i=0;i < cmdcount;i++)
        {
           cmdbuf[i] = SerialUSB.read();
        }
        cmdbuf[cmdcount] = '\0';
        if(strcmp("ip",cmdbuf) == 0)
        {
          cmdbuf[0] = '\0';
          SerialUSB.println(ipbuf);
        }
        cmdcount = 0;
      }
    }

# 资料下载

[POE Ethernet.rar Ethernet库文件](http://www.dfrobot.com/image/data/X-Board) [POE SD_SPI.rar TF卡库文件](http://www.dfrobot.com/image/data/X-Board) [POE sch.pdf 原理图](http://www.dfrobot.com/image/data/X-Board) [POE pcb1.pdf PCB正面](http://www.dfrobot.com/image/data/X-Board) [POE pcb2.pdf PCB背面](http://www.dfrobot.com/image/data/X-Board)