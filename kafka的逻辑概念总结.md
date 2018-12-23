## 消协队列的使用越来的越普遍，kafka 是天然的分布式服务，scala语言开发。
### kafaka 架构
 * （1）Broker：和RabbitMQ中的Broker概念类似。一个kafka服务器就是一个Broker，而一个kafka集群包含一 
       个或多个Broker。Broker会持久化数据到相应的Partition中，不会有cache压力。
 * 2）Topic：主题。每条消息都有一个类别，这个类别就叫做Topic。Kafka的Topic可以理解为RabbitMQ的 
      Queue消息队列，相同类别的消息被发送到同一个Topic中，然后再被此Topic的Consumer消费。Topic是逻 
      辑上的概念，而物理上的实现就是Partition。
 * （3）Partition：分区。分区是物理上的概念，每个Topic包含一个或者多个Partition，每个Partition都是 
       一个有序队列。发送给Topic的消息经过分区算法（可以自定义），决定消息存储在哪一个Partition当中。 
       每一条数据都会被分配一个有序id：Offset。注意：kafka只保证按一个partition中的顺序将消息发给 
       Consumer，不保证一个Topic的整体（多个partition间）的顺序。
 * （4）Replication：备份。Replication是基于Partition而不是Topic的。每个Partition都有自己的备 
      份，且分布在不同的Broker上。
 * （5）Offset：偏移量。kafka的存储文件都是用offset来命名，用offset做名字的好处是方便查找。例如你想 
      找位于2049的位置，只要找到2048.log的文件即可。当然the first offset就是00000000000.log。注 
      意：每个Partition中的Offset都是各不影响的从0开始的有序数列。
 * （6）Producer：消息生产者。
 *  （7）Consumer：消息消费者。Consumer采用pull的方式从Broker获取消息，并且Consumer要维护消费状 
      态，因此Kafaka系统中，业务重心一般都在Consumer身上，而不像RabbitMQ那样Broker做了大部分的情。
 * （8）Consumer Group：消费组。每个Consumer属于一个特定的Consumer Group（可为每个Consumer指定 
      group name，若不指定group name则属于默认的group）。每个Topic可以被多个Group订阅，每个Group 
      中可以有多个Consumer。发送到Topic的一条消息会被每个Group中的一个Consumer消费，多个Consumer之 
      间将交错消费整个Topic的消息，实现负载均衡。
 * （9）Record：消息。每一个消息由一个Key、一个Value和一个时间戳构成。
 ### 注意：同一个partition内的消息只能被同一个组中的一个consumer消费，不过一个Consumer可以同时消费多 
          个partitions中的消息.。当消费者数量多于partition的数量时，多余的消费者将会空闲。也就是说如 
          果只有一个partition你在同一组启动多少个consumer都没用，partition的数量决定了此topic在同 
          一组中被可被均衡的程度，例如partition=4，则可在同一组中被最多4个consumer均衡消费。

## https://blog.csdn.net/leixiaotao_java/article/details/80019456
