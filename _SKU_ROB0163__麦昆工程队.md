![主图](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/麦昆工程队-主图.png "主图")

## 产品简介








## 功能图解

![功能概览](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/功能概览.png "功能概览")

## 零件清单

![零件清单](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/零件清单.png "零件清单") 


## 产品安�

### 铲车

![铲车安装](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/铲车安装.png "铲车安装") 


### 推土机

![推土机安装](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/推土机安装.png "推土机安装") 


### 叉车

![叉车安装](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/叉车安装.png "叉车安装") 


### 机械甲虫

![机械甲虫安装](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/机械甲虫安装.png "机械甲虫安装") 


### 机械甲虫（带云台）

![机械甲虫（带云台）安装](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/机械甲虫（带云台）安装.png "机械甲虫（带云台）安装") 


### 叉车（带云台）

![叉车（带云台）安装](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/叉车（带云台）安装.png "叉车（带云台）安装") 


### 铲车（带云台）

![铲车（带云台）安装](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/铲车（带云台）安装.png "铲车（带云台）安装") 


### 装载机

![装载机安装](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/装载机安装.png "装载机安装") 


### 旋转叉车

![旋转叉车安装](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/旋转叉车安装.png "旋转叉车安装") 


### 升降机械甲虫

![升降机械甲虫安装](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/升降机械甲虫安装.png "升降机械甲虫安装") 


### 多功能工程车

![多功能工程车安装](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/多功能工程车安装.png "多功能工程车安装") 


## 麦昆工程队编程实例(MakeCode)

### 导入makecode图形化库

makecode图形化在线编程平台：[makecode.microbit.org](https://makecode.microbit.org/) （注：第一次加载会比较慢，请耐心等待） 
 Maqueen库链接地址：https://github.com/DFRobot/pxt-maqueen 
 


### 麦昆铲车工

参考组装说明，先组装如下图的机械结构：
 ![铲车](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/铲车.png "铲车") 程序功能说明：
 使用红外遥控器控制麦昆小车移动，以及控制铲车斗搬运货物和卸货。 
 配件准备：
 1、麦昆4.0以上小车 ×1
 2、舵机×1
 3、铲车相关的机械零件 若干
 4、迷你红外线遥控器 ×1
 ![红外键值](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/红外键值.png "红外键值")

程序图形化代码：<https://makecode.microbit.org/_7496so5qRH82>

![麦昆铲车工-CN](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/rob0163-麦昆铲车工-CN.png "麦昆铲车工-CN")

### 麦昆场地清理工（多人或单人）

参考组装说明，先组装如下图的机械结构：
 ![推车](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/推车.png "推车") 配件准备：
 1、麦昆4.0以上小车 ×1
 2、推车相关的机械零件 若干
 3、小盒子若干 ×1
 程序功能说明：
 如下图所示，将圈内的物品全部推出圈外，谁推的物品最多为胜。 ![麦昆工程队-清理场地](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/麦昆工程队-清理场地.png "麦昆工程队-清理场地") ![麦昆工程队-清理场地](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/麦昆工程队-清理场地.gif "麦昆工程队-清理场地") 


程序图形化代码：<https://makecode.microbit.org/_AmT5EU5MHDEf>

![麦昆工程队-清理场地-CN](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/麦昆工程队-清理场地-CN.png "麦昆工程队-清理场地-CN")

### 麦昆夹持搬砖比赛（多人或单人比赛）

程序说明：麦昆只能在白色区域内或者圆圈内行驶。同学在麦昆前方用手放置物品，当麦昆的超声波检测到前方有物品的时候，就打开夹持器，夹住物品，同时，该同学松开手上的物品，麦昆夹住物品并将物品运送到区域外，然后松开夹持器，放置物品。
 最终，看谁在规定的时间内搬运的物品多的为胜利。在比赛中，同学们需要优化程序，提高程序效率和错误率。并且，在放置物品的时候，需要位置合理，能培养同学们的编程思维能力，协调配合能力。 
 配件准备：
 麦昆4.0至少一台
 夹持器相关配件×1
 超声波传感器×1
 舵机×1
 组装如下图的功能：
 ![麦昆搬砖比赛-安装](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/麦昆搬砖比赛-安装.png "麦昆搬砖比赛-安装") ![麦昆搬砖比赛](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/麦昆搬砖比赛.gif "麦昆搬砖比赛")

程序图形化代码：<https://makecode.microbit.org/_Juh5h8RD76h8>

![麦昆搬砖比赛-CN](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/麦昆搬砖比赛-CN.png "麦昆搬砖比赛-CN")

### 麦昆趣味接力（人工及自动）

程序效果展示： 
 配件准备：

### 麦昆杯足球赛

程序效果展示： 
 配件准备：

### 小搬运工大比赛

程序效果展示： 
 配件准备：

### 小麦昆大擂台（人工）

程序效果展示： 
 配件准备：

## 疑难解答

## 更多

![DFshopping_car1.png](http://imgtest.dfrobot.com.cn/DFRobotCnWikiImage/DFshopping_car1.png "DFshopping_car1.png") [DFRobot商城购买链接](http://www.dfrobot.com.cn/goods.php?id=1802)