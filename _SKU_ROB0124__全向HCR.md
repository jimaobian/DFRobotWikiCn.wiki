## 部分程序功能说明

**系统初始化及主函数**



```
#include "MsTimer2.h"

#define DeviceAddress 0x11//设备地址

/*系统相关变量*/
#define DropSensor0 28//跌落传感器引脚
#define DropSensor1 29
#define DropSensor2 30
#define DropSensor3 31
#define DropSensor4 32
#define DropSensor5 33
#define ON_OFF 27//模式控制引脚。HIGH->自动避障模式；LOW->蓝牙手柄遥控模式
int Counter_1ms=0,Counter_1ms_Last=0;//定时计数器
boolean Running=false;//正在运动
int Drop_counter=0;//跌落传感器动作计数器
int AutoRun_HandControl_counter=0;//自动运行或手动控制计数器、标志
int Last_trigger_Sensor[3]={12,12,12};//上一次触发传感器编号

void setup(void)//系统初始化
{ 
  for(byte i=4;i<=9;i++)//电机控制引脚初始化为输出模式
    pinMode(i, OUTPUT);  
  pinMode(DropSensor0, INPUT); //设置跌落传感器引脚为输入模式
  pinMode(DropSensor1, INPUT);
  pinMode(DropSensor2, INPUT);
  pinMode(DropSensor3, INPUT);
  pinMode(DropSensor4, INPUT);
  pinMode(DropSensor5, INPUT);

  pinMode (IR_Distance0, INPUT);//设置红外测距传感器引脚为输入模式
  pinMode (IR_Distance1, INPUT);
  pinMode (IR_Distance2, INPUT);
  pinMode (IR_Distance3, INPUT);
  pinMode (IR_Distance4, INPUT);
  pinMode (IR_Distance5, INPUT);

  pinMode (ON_OFF, INPUT);//设置模式控制引脚为输入模式

  Serial3.begin(19200);//设置串口3波特率为19200bps
  Serial.begin(19200);//设置串口0波特率为19200bps
  Serial.println("System running......");
  digitalWrite(M1_PWM,LOW);//初始为停机状态
  digitalWrite(M2_PWM,LOW);
  digitalWrite(M3_PWM,LOW);

  MsTimer2::set(1, Timer_1ms); //1ms软定时器中断入口
  MsTimer2::start();//启动定时器
  
  counter=0;
  WillReceiveCNT=11;
  for(byte i=0;i<34;i++)
    DigitalKey[i]=0;
  for(byte i=0;i<16;i++)
    AnalogKey[i]=0;
} 

void loop(void) 
{
  Drop();//判断跌落传感器是否动作
  get_KEY();//接收串口数据
  Keys_function_output();//按键功能输出
  Get_URM4Distance();//超声波测距
  Get_IRDistance();//红外测距
    
  if(AutoRun_HandControl_counter==0&&Drop_counter==0)
    AutoRun();//自动运行
  else if(Drop_counter==200)//跌落传感器动作
    stop();//停机
}
```



''' **部分无线手柄接收演示程序**

程序功能：解析从蓝牙4.0无线手柄传来的按键个数与按键键值，为进一步手柄控制做准备。

```
/*蓝牙手柄相关变量*/
int counter=0;//记录蓝牙手柄发来的数据个数
int incomingByte[30];//用于存储蓝牙手柄发来的数据
int WillReceiveCNT=11;//预计将要接收的数据最小个数
boolean ReceivingFlag=false;//正在接收
boolean ReceiveOK=false;//接收完毕
int Timer_1frame_ms=0;//1帧数据接收时间
int Timeout=0;//接收超时
uint8_t DigitalKey[34];//数字按键寄存器
uint8_t AnalogKey[16];//模拟按键寄存器

/*蓝牙手柄相关函数*/
void Get_KEY(void);//解析从蓝牙4.0无线手柄传来的按键个数与按键键值

void Get_KEY(void)//接收来自蓝牙手柄的数据，解析相应的按键值，详见“http://wiki.dfrobot.com.cn/index.php/(SKU:DFR0304)BLE_Wireless_Gamepad无线手柄”
{
  if(Serial.available())//
    {
      if(ReceivingFlag==false)//若正处于准备接收中
        {
          ReceivingFlag=true;//启动一帧接收
          Timer_1frame_ms=10;//设置一帧接收时间为10ms
          counter=0;//复位数据个数计数器
        }
      incomingByte[counter] = Serial.read();//读取数据
      //Serial.println(incomingByte[counter],DEC);
      
      counter++;//计数器自加
      if(incomingByte[0]==0x55)//帧头
        {
          if(counter>1)
            if(incomingByte[1]==0xaa)//帧头
              {
                if(counter>2)
                  if(incomingByte[2]==DeviceAddress)//设备地址
                    {
                      if(counter>3)
                        {
                          if(counter==4)
                            WillReceiveCNT=incomingByte[3]+10;//将要接收的数据个数，详见“http://wiki.dfrobot.com.cn/index.php/(SKU:DFR0304)BLE_Wireless_Gamepad无线手柄”
                          if(counter==WillReceiveCNT)
                            {
                              int Sum=0;
                              for(int i=0;i<WillReceiveCNT-1;i++)
                                {
                                   Sum+=incomingByte[i];//数据累加
                                }
                              if(incomingByte[counter-1]==Sum%256)//和校验
                                {
                                  ReceiveOK=true;//接收成功标志置位
                                  Timeout=400;//400ms未接收到有效帧，则停止运转。
                                  //for(int i=0;i<counter;i++)
                                  //  Serial.println(incomingByte[i],DEC);
                                  Serial.println("Received OK");//打印接收成功标志
                                }
                              else
                               {
                                  for(int i=0;i<11;i++)
                                      {
                                         incomingByte[i]=0; 
                                      } 
                                  ReceiveOK=false;
                                  ReceivingFlag=false;//启动下一帧接收
                                  counter=0;//复位数据计数器
                               } 
                            }
                        }
                    }
              }
        }
      else
        {
          for(byte i=0;i<11;i++)
              {
                 incomingByte[i]=0; 
              } 
          ReceivingFlag=true;//启动一帧接收
          counter=0;//复位数据计数器
        }
    }
}
```



''' **部分电机驱动演示程序**

程序功能：通过获到的速度和方向值来控制3个直流电机的运动速度和运动方向。

    /*电机驱动相关变量*/
    int M1_EN = 4;     //M1_PWM Speed Control
    int M2_EN = 5;     //M2_PWM Speed Control
    int M3_EN = 6;     //M3_PWM Speed Control
    int M1_PWM = 7;    //M1_PWM Run/Stop Control
    int M2_PWM = 8;    //M2_PWM Run/Stop Control
    int M3_PWM = 9;    //M3_PWM Run/Stop Control
    #define zero_speed 127//127时速度为0
    float Move_Direction=0,Move_Direction_Last=0;//相对1号轮子的角度
    float Direction_increment=0;//出现原路返回时角度的增量，保证不原路返回
    float Move_Speed;//运动速度，范围0-127
    int delta_change_degree=90;//自动避障模式下，单次方向角度改变量
    
    /*电机驱动相关函数*/
    void stop(void);//带刹车功能停机
    void MotorDrive(void);//给3个直流电机输出对应关系的速度和方向PWM信号
    void Turn_Left_Right (char a,char b,char c);//原地顺时针和原地逆时针旋转
    
    void stop(void)//停止运动
    {
      Move_Speed=0;
      Move_Direction=0;
      for(byte i=0;i<34;i++)//复位键值
        DigitalKey[i]=0;
      if(Running==true)//刹车
        {
          analogWrite(M1_EN,zero_speed);
          digitalWrite(M1_PWM,HIGH);
          analogWrite(M2_EN,zero_speed);
          digitalWrite(M2_PWM,HIGH);
          analogWrite(M3_EN,zero_speed);
          digitalWrite(M3_PWM,HIGH);
          delay(10000);
        }
      Running=false;
      analogWrite(M1_EN,zero_speed);
      digitalWrite(M1_PWM,LOW);
      analogWrite(M2_EN,zero_speed);
      digitalWrite(M2_PWM,LOW);
      analogWrite(M3_EN,zero_speed);
      digitalWrite(M3_PWM,LOW);
    }
    void MotorDrive(float Speed,float Direction)
    {
      float Speed_1=0,Speed_2=0,Speed_3=0;
    
      Speed_1=Speed*sin((Direction- 0 -90)*PI/180);
      Speed_2=Speed*sin((Direction-120-90)*PI/180);
      Speed_3=Speed*sin((Direction-240-90)*PI/180);
    
      Speed_1 = constrain(Speed_1, -127, 127);
      Speed_2 = constrain(Speed_2, -127, 127);
      Speed_3 = constrain(Speed_3, -127, 127);
    
      analogWrite (M1_EN,zero_speed+Speed_1);//(zero_speed+Speed_1)在127时速度为0，在0和255时速度最高
      digitalWrite(M1_PWM,HIGH);
      analogWrite (M2_EN,zero_speed+Speed_2);
      digitalWrite(M2_PWM,HIGH);
      analogWrite (M3_EN,zero_speed+Speed_3);
      digitalWrite(M3_PWM,HIGH);
    }
    void Turn_Left_Right (char a,char b,char c)
    {
      analogWrite (M1_EN,a);
      digitalWrite(M1_PWM,HIGH);
      analogWrite (M2_EN,b);
      digitalWrite(M2_PWM,HIGH);
      analogWrite (M3_EN,c);
      digitalWrite(M3_PWM,HIGH);
    }

''' **部分红外测距演示程序**

程序功能：获取6个红外测距传感器测量到的距离值。

    /*红外测距相关变量*/
    #define IR_Distance0 A6//红外测距传感器引脚
    #define IR_Distance1 A7
    #define IR_Distance2 A8
    #define IR_Distance3 A9
    #define IR_Distance4 A10
    #define IR_Distance5 A11
    
    int IR_Distance_AD_Data[6]={0,0,0,0,0,0};//红外传感器AD值寄存器
    int IR_Distance_Data[6]={0,0,0,0,0,0};
    int Default_IR_degree[6]={150-36,150+36,270-36,270+36,30-36,30+36};//各个红外测距传感器与坐标0度角度差
    
    void getDistance_gp2d12 (void);//获取6个红外测距传感器测量到的距离值
    
    void getDistance_gp2d12 (void)
    {
      IR_Distance_AD_Data[0] = analogRead (IR_Distance0);//读取红外测距模块模拟值信号
      IR_Distance_AD_Data[1] = analogRead (IR_Distance1);
      IR_Distance_AD_Data[2] = analogRead (IR_Distance2);
      IR_Distance_AD_Data[3] = analogRead (IR_Distance3);
      IR_Distance_AD_Data[4] = analogRead (IR_Distance4);
      IR_Distance_AD_Data[5] = analogRead (IR_Distance5);
      for(int i=0;i<6;i++)
        {
          if (IR_Distance_AD_Data[i] < 30)//限制最小有效AD值
            IR_Distance_AD_Data[i] = 30;
          IR_Distance_Data[i] = ((67870.0 / (IR_Distance_AD_Data[i] - 3.0)) - 40.0);//计算真实距离值
          IR_Distance_Data[i] = constrain(IR_Distance_Data[i], 80, 800);//限幅，限制距离值有效范围在8cm到80cm之间
          IR_Distance_Data[i] = IR_Distance_Data[i]/10;
    //      Serial.print (i,DEC);
    //      Serial.print ("  IR_Distance = ");
    //      Serial.println (IR_Distance_Data[i],DEC);
        }
    }

''' **部分超声波测距演示程序**

程序功能：分时触发和获取6个超声波测距传感器测量到的距离值。

    /*超声测距相关变量*/
    #define startAddr 0x20//超声传感器起始地址
    #define CommMAXRetry 40//超声数据接收超时等待次数
    #define URM4Account 6//超声传感器个数
    
    int URM4_Distance_Data[URM4Account];//超声距离值寄存器
    int Ultrasonic_Counter_Last=0;//超声命令间隔标志
    int Get_URM4_counter0=0,Get_URM4_counter1=0;//超声触发/读取循环计数器
    byte cmdst[10]={0x55,0xaa,0,0,0,0,0,0,0,0};//超声命令寄存器
    boolean Get_Over = true;//循环读取结束标志
    
    void URM_Init();//初始化
    void URM4Trigger(int id);//触发超声波传感器测量
    void URM4Reader(int id);//读取超声波传感器距离值
    void transmitCommands();//发送命令
    void decodeURM4(void);//接收来自对应串口的超声传感器数据
    void analyzeURM4Data(byte cmd[]);//计算实际的距离值
    
    void URM_Init()
    {
      Serial3.begin(19200);//设置串口3波特率为19200bps
    }
    void URM4Trigger(int id)//触发超声波传感器测量
    {
      cmdst[2] = id;
      cmdst[3] = 0x00;
      cmdst[4] = 0x01;
      transmitCommands();
    }
    void URM4Reader(int id)//读取超声波传感器距离值
    {
      cmdst[2] = id;
      cmdst[3]=0x00;
      cmdst[4]=0x02;
      transmitCommands();
    }
    
    void transmitCommands()//发送命令
    {
      cmdst[5]=cmdst[0]+cmdst[1]+cmdst[2]+cmdst[3]+cmdst[4];
      delay(1);
      for(int j = 0; j < 6; j++)
        {
          Serial3.write(cmdst[j]);
        }
      delay(3);
    //  for(int j = 0; j < 6; j++)
    //    {
    //      Serial.println (cmdst[j],DEC);
    //    }
    }
    
    void decodeURM4(void)//接收来自对应串口的超声传感器数据
    {
      if(Serial3.available())
      {
        unsigned long timerPoint = millis();
        int RetryCounter = 0;
        byte cmdrd[10];
        for(int i = 0 ;i < 10; i++)
          cmdrd[i] = 0;
        int i=0;
    
        boolean flag = true;
        boolean valid = false;
        byte headerNo = 0;
    
        while(RetryCounter < CommMAXRetry && flag)
        {
          if(Serial3.available())
          {
            cmdrd[i]= Serial3.read();
            //Serial.println (cmdrd[i],DEC);
            if(i > 7)
            {
              flag=false;
              Serial3.flush();
              Serial.println ("Receive error.");
              break;
            }
            if(cmdrd[i] == 0xAA)
            {
              headerNo = i;
              valid = true;
            }
            if(valid && i == headerNo + 6)
            {
              flag = false;
              break;
            }
            i ++;
            RetryCounter = 0;
          }
          else
          {
            RetryCounter++;
            delayMicroseconds(15);
          }
        }
    
        if(valid)
          analyzeURM4Data(cmdrd);
        else
          Serial.println("Receive error..........");  //Get an invalid error command
      }
    }
    
    void analyzeURM4Data(byte cmd[])//计算实际的距离值
    {
      byte sumCheck = 0;
      for(int h = 0;h < 7; h ++)
        {
          sumCheck += cmd[h];
        }
      if(sumCheck == cmd[7] && cmd[3] == 2 && cmd[4] == 2)
        {
          byte id = cmd[2] - startAddr;
          URM4_Distance_Data[id] = cmd[5] * 256 + cmd[6];
          if(cmd[5]==0xff)
            URM4_Distance_Data[id]=500;
    //      Serial.print (id,HEX);
    //      Serial.print ("  Distance = ");
    //      Serial.println (URM4_Distance_Data[id],DEC);
          Get_Over=true;//读取超声距离结束，切数据正常
        }
      else if(cmd[3] == 2 && cmd[4] == 2)
        {
          Serial.println ("Sum error!");
          Get_Over=true;//读取超声距离结束，只是数据不正确而已
        }
    }

'''