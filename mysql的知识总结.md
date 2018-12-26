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