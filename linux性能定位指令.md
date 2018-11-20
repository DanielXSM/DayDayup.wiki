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



