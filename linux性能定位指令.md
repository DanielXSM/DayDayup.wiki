## linux的问题追踪

### top命令： **top**  
### 查看内存：**free -m** 
### 查看日志： **cat catalina.out|egrep '出金|全部出金' --color=auto** 
### 查看日志：**cat catalina.out|egrep '2017-07-21 03:12:0[0-2] --color=auto'** 
### 查看端口： **netstat -lntup** 
### 查看io情况：**iostat** 
### 防火墙的设置功能：**iptables -nL** 
### 查看端口信息：**lsof -i:  端口号** 
### 查看虚拟机情况： **jmap -heap** 进程 
### 进程  查看历史虚拟机 **jmap -histo** 
### **top 查看** 
### 根据进程查看**top -H -p查看某个进程内部线程占用情况分析: pstack显示每个进程的栈跟踪**  
### 下载当前的java线程栈 **sudo -u tomcat jstack -l 384>/1.txt** 
### dump java堆数据 **sudo -u tomcat jmap -dump:live,format=b,file=/dump201612271310.dat 384** 
### 1：死锁：Deadlock 2:执行中Runnable 3:等待资源Waiting on condition 4:等待获取监视器 Waiting on monitor entry 暂停：Suspended  对象等待中：Object.wait()或TIMED_WAITING 阻塞：Blocked 停止:Parked
### uptime **21:42:47 up 24 days,  7:40,  2 users,  load average: 0.33, 0.67, 0.46 — 系统已经运行了24天7小时40分钟（在这期间系统没有重启过的吆！users — 当前有2个用户登录系统）load average后面的三个数分别是1分钟、5分钟、15分钟的负载情况。load average数据是每隔5秒钟检查一次活跃的进程数，然后按特定算法计算出的数值。如果这个数除以逻辑CPU的数量，结果高于5的时候就表明系统在超负荷运转了。** 
### **Tasks: 112 total,   1 running, 111 sleeping,   0 stopped,   0 zombie** **系统现在共有112个进程，其中处于运行中的有1个，111个在休眠（sleep），stoped状态的有0个，zombie状态（僵尸）的有0个**  
### **%Cpu(s):  0.3 us,  0.7 sy,  0.0 ni, 98.8 id,  0.0 wa,  0.0 hi,  0.0 si,  0.2 st**  **** 
### 
* 5.9%us — 用户空间占用CPU的百分比。
* 3.4% sy — 内核空间占用CPU的百分比。
* 0.0% ni — 改变过优先级的进程占用CPU的百分比
* 90.4% id — 空闲CPU百分比
* 0.0% wa — IO等待占用CPU的百分比
* 0.0% hi — 硬中断（Hardware IRQ）占用CPU的百分比
* 0.2% si — 软中断（Software Interrupts）占用CPU的百分比 
### **第四行,内存状态，具体信息如下：**
* 32949016k total — 物理内存总量（32GB）
* 14411180k used — 使用中的内存总量（14GB）
* 18537836k free — 空闲内存总量（18GB）
* 169884k buffers — 缓存的内存量 （169M）
### **第五行，swap交换分区信息，具体信息说明如下：**
* 32764556k total — 交换区总量（32GB）
* 0k used — 使用的交换区总量（0K）
* 32764556k free — 空闲交换区总量（32GB）
* 3612636k cached — 缓冲的交换区总量（3.6GB） 

## **第四行中使用中的内存总量（used）指的是现在系统内核控制的内存数，空闲内存总量（free）是内核还未纳入其管控范围的数量。纳入内核管理的内存不见得都在使用中，还包括过去使用过的现在可以被重复利用的内存，内核并不把这些可被重新使用的内存交还到free中去，因此在linux上free内存会越来越少，但不用为此担心。**
**如果出于习惯去计算可用内存数，这里有个近似的计算公式：第四行的free + 第四行的buffers + 第五行的cached，按这个公式此台服务器的可用内存：18537836k +169884k +3612636k = 22GB左右。
对于内存监控，在top里我们要时刻监控第五行swap交换分区的used，如果这个数值在不断的变化，说明内核在不断进行内存和swap的数据交换，这是真正的内存不够用了** 
## **第七行以下：各进程（任务）的状态监控，项目列信息说明如下：**
* PID — 进程id
* USER — 进程所有者
* PR — 进程优先级
* NI — nice值。负值表示高优先级，正值表示低优先级
* VIRT — 进程使用的虚拟内存总量，单位kb。VIRT=SWAP+RES
* RES — 进程使用的、未被换出的物理内存大小，单位kb。RES=CODE+DATA
* SHR — 共享内存大小，单位kb
* S — 进程状态。D=不可中断的睡眠状态 R=运行 S=睡眠 T=跟踪/停止 Z=僵尸进程
* %CPU — 上次更新到现在的CPU时间占用百分比
* %MEM — 进程使用的物理内存百分比
* TIME+ — 进程使用的CPU时间总计，单位1/100秒
* COMMAND — 进程名称（命令名/命令行）** 
### 在top基本视图中，按键盘数字“1”，可监控每个逻辑CPU的状况： 
### 2.高亮显示当前运行进程，敲击键盘“b”（打开/关闭加亮效果），top的视图变化如下： 
### **我们发现进程id为2570的“top”进程被加亮了，top进程就是视图第二行显示的唯一的运行态（runing）的那个进程，可以通过敲击“y”键关闭或打开运行态进程的加亮效果。**  
###  进程字段排序 **敲击键盘“x”（打开/关闭排序列的加亮效果）** **通过”shift + >”或”shift + <”可以向右或左改变排序列，下图是按一次”shift + >”的效果图,视图现在已经按照%MEM来排序。** 
### 查看磁盘 **df -m **  **df-h** 



### 虚拟机参数查询：**jmap -heap pid**  
``` java
Heap Configuration:
   MinHeapFreeRatio         = 0
   MaxHeapFreeRatio         = 100
   MaxHeapSize              = 2051014656 (1956.0MB)
   NewSize                  = 42991616 (41.0MB)
   MaxNewSize               = 683671552 (652.0MB)
   OldSize                  = 87031808 (83.0MB)
   NewRatio                 = 2
   SurvivorRatio            = 8
   MetaspaceSize            = 21807104 (20.796875MB)
   CompressedClassSpaceSize = 1073741824 (1024.0MB)
   MaxMetaspaceSize         = 17592186044415 MB
   G1HeapRegionSize         = 0 (0.0MB)

Heap Usage:
PS Young Generation
Eden Space:
   capacity = 304087040 (290.0MB)
   used     = 206032904 (196.48828887939453MB)
   free     = 98054136 (93.51171112060547MB)
   67.75458237220501% used
From Space:
   capacity = 1048576 (1.0MB)
   used     = 1024872 (0.9773941040039062MB)
   free     = 23704 (0.02260589599609375MB)
   97.73941040039062% used
To Space:
   capacity = 14155776 (13.5MB)
   used     = 0 (0.0MB)
   free     = 14155776 (13.5MB)
   0.0% used
PS Old Generation
   capacity = 139984896 (133.5MB)
   used     = 56755656 (54.12641143798828MB)
   free     = 83229240 (79.37358856201172MB)
   40.54412841796875% used 

各参数介绍：MaxHeapFreeRatio=100 //对应jvm启动参数 -XX:MaxHeapFreeRatio设置JVM堆最大空闲比率(default 70)  
 MaxHeapSize=1956.0MB //对应jvm启动参数-XX:MaxHeapSize=设置JVM堆的最大大小 
NewSize = 1.0MB //对应jvm启动参数-XX:NewSize=设置JVM堆的‘新生代’的默认大小 
MaxNewSize =4095MB //对应jvm启动参数-XX:MaxNewSize=设置JVM堆的‘新生代’的最大大小 
 OldSize = 4.0MB //对应jvm启动参数-XX:OldSize=<value>:设置JVM堆的‘老生代’的大小 
 NewRatio = 8//对应jvm启动参数-XX:NewRatio=:‘新生代’和‘老生代’的大小比率 
SurvivorRatio = 8 //对应jvm启动参数-XX:SurvivorRatio=设置年轻代中Eden区与Survivor区的大小比值 
PermSize= 16.0MB //对应jvm启动参数-XX:PermSize=<value>:设置JVM堆的‘永生代’的初始大小  

MaxPermSize=64.0MB //对应jvm启动参数-XX:MaxPermSize= :设置JVM堆的‘永生代’的最大大小
Heap Usage: //堆内存分步 
PS Young Generation 
Eden Space: //Eden区内存分布

capacity = 20381696(19.4375MB) //Eden区总容量 
used = 20370032 (19.426376342773438MB) //Eden区已使用 

free = 11664(0.0111236572265625MB) //Eden区剩余容量 

99.94277218147106% used //Eden区使用比率 
From Space: //其中一个Survivor区的内存分布 

capacity = 8519680(8.125MB)
 used = 32768(0.03125MB)      
free = 8486912(8.09375MB) 

0.38461538461538464% used 
To Space: //另一个Survivor区的内存分布 
capacity = 9306112 (8.875MB) 
used = 0 (0.0MB)

free = 9306112(8.875MB)      0.0% used  

PS Perm Generation //当前的 “永生代” 内存分布 
capacity = 32243712 (30.75MB) 
used = 28918584 (27.57891082763672MB) 

1 free = 3325128(3.1710891723632812MB) 

jmap -histo pid
查看堆内存(histogram)中的对象数量，大小
```





