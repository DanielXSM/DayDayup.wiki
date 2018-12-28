# mysql 
## 索引是什么？
### mysql-->底层--》数据结构---》B+Tree 
 * 索引是帮助高效获取数据的数据结构
   * table  
    id   name
    1     james
    2     tom
    3     mic
   文件


时间局部性原理 和空间局部性原理
Engine
Innodb myisam
IO的渐进复杂度
h--->高度

索引的类型：
hash: 范围查询不支持
平衡二叉树 
红黑树：
BE -TREE :二元组 key-data 
BE +TREE：叶子节点有指向（范围查找很方便）。只有叶子节点存储二元组
 * 索引也可能是一个文件

myisam    frm,myi,myd
myi(索引)    myd（数据）
* 非聚集索引
存储的是 16进制的磁盘地址
innodb （frm,ibd）
ibd-->以主键为为索引来组织数据的
是否必须设置主键呢？可视化工具做了校验，如果没有设置会自动生成一个objectId作为有个主键
mysqlworkbench-->可视化工具
* 聚集索引
存储的是 主键

### 为什么要用自增id作为主键？
自增id vs uuid
uuid 插入的时候不是按照顺序插入的，而是会移动其他数据的位置。消耗性能
查询时候的比较也没有纯数字的快。
crud

#### 教学软件
www.cs.usfca.edu/~galles/visualization/BPlusTree.html
bst.html

snowflake long 数字

## mycat 的分库分表


# 内存
## jmm java memory model(java 内存模型)
基于线程共享的---》堆和方法区
线程私有的---》虚拟机栈本地方法栈 程序计数器

虚拟机栈-》栈帧： 动态链接，方法返回地址，局部变量表，操作数栈

堆：对象

线程的 工作内存（本地内存）和主内存
cpu 和    ram main memory(主内存)之间有 高速缓存
内存和cpu 有三级缓存 l1 ,l2,l3离用户越来越远
解决缓存一致性问题--》在cpu层面提供了两个解决方法--》总线锁，缓存锁--》汇编指令 Lock
缓存一致性协议：MESI，嗅探协议，cpu厂商提供的
  线程对于共享变量修改的可见性问题
Java 怎么解决的  ：java  的 volatile

概念：指令重排，内存屏障（memory barrier）
cpu 的内存屏障  --》 load 强制加载store强制更新内存
java  的内存屏障--》loadload  storestore loadstore storeload  

volatile 加的内存屏障 storeload
DCL 对象不完整问题
 # 阿里面试问题
## 并发编程，（线程，future,excutor,锁，fork/join,volatile,信号量，cas(原子性，可见性，顺序一致性),临界区）

java内存模型的内存原理jmm
1，堆内存，方法区---》线程共享的
2.线程私有的：虚拟机栈，本地方法栈

# http 协议
http 协议是无状态的
ip-->tcp--->ssl-->http 
ip-->tcp--->tls-->http 

对称加密算法
非对称加密算法（公钥，私钥）
协商秘钥

ca 机构，颁发证书
ca->购买证书--》域名，子域名
1：生成公钥 s.pub，私钥 s.pri--》服务端保存，用来最后解密。
2:服务端将s.pub 传给 CA,CA 生成自己的c.pub/c.pri 
3：c.pri(s.pub)签名生成CA证书，返回给服务端。
4：CA的根证书CA的公钥c.pub(内置到浏览器)
5：TCP的三次握手协议
  * 返回给客户端CA证书c.pri（s.pub）,颁发机构，有效期
  * 客户端对证书进行性验证(证书)，摘要算法，sh256sa，校验通过。
  * 生成随机的对称秘钥（s.pub加密），发送给服务器（s.pub加密的对称秘钥）
  *  服务端根据s.pri进行解密获取到对称加密的随机秘钥  
  * 会话秘钥
# spring mvc 知识点
什么是Spring框架，
Beafactory 和ApplicationContext有什么区别？
请解释springBean 的生命周期？
SpringBean 的各种作用域之间有什么区别？
Spring框架中的单例Beans 是线程安全的么？


### 配置阶段 
* web.xml
* dispatcherServlet  springmvc的总入口
* 用于配置初始化参数 classpath:application.xml 配置了无数个bean
* /* .json
### 初始化阶段
* init方法 被web容器调用 如tomcat
* 加载application.xml内容
* 扫描相关联的class 根据用户配置的包名去扫描
* IOC 容器的初始化  说白了，就是map  ,BeanId  实例
* 依赖注入DI 如果声明的类中定义了成员变量，而且用需要赋值
* 初始化一个handlermapping  将我们的url 和@controller中的某一个方 
  法进行一对一的关联。也是一个map
### 运行阶段
 * service 方法 dopost/doget 方法
 * 调用一个doDispatch方法，根据用户请求的url去匹配初始化的handlermapping method
 * 通过反射机制，动态调用
 * 通过response 输出 



## dispatcherservlet -->重写init方法 初始化阶段
//1 加载配置文件
//2 扫描所有相关的类
//3 初始化所有相关class的实例，并且将其保存到IOC容器中
//4 自动化依赖注入
//5初始化handlerzmapping

## 运行的阶段 
 



