    void analogReference (uint8_t type)

配置参考电压 


配置模式引脚的参考电压. 函数 analogRead 在读取模拟值之后, 将根据参考电压将 模拟值转换到\[0,1023\]区间. 有以下类型:


DEFAULT : 默认5V. INTERNAL: 低功耗模式. ATmega168和ATmega8对应1.1V到2.56V. EXTERNAL: 扩展模式. 通过AREF引脚获取参考电压.

参数:


  - type 参考类型(DEFAULT/INTERNAL/EXTERNAL)