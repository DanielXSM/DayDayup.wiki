## Paxos算法：**一种基于消息传递且具有高度容错特性的一致性算法。分布式一致性算法**  
## Hadoop中的ZooKeeper也使用了Paxos算法   分布式一致性算法 

### 在paxos算法中，分为4种角色：

 * Proposer ：提议者

 * Acceptor：决策者

 * Client：产生议题者

 * Learner：最终决策学习者  
#### 上面4种角色中，提议者和决策者是很重要的，其他的2个角色在整个算法中应该算做打酱油的，Proposer就像Client的使者，由Proposer使者拿着Client的议题去向Acceptor提议，让Acceptor来决策。这里上面出现了个新名词：最终决策。现在来系统的介绍一下paxos算法中所有的行为：

* Proposer提出议题 
* Acceptor初步接受 或者 Acceptor初步不接受 
* 如果上一步Acceptor初步接受则Proposer再次向Acceptor确认是否最终接受 
* Acceptor 最终接受 或者Acceptor 最终不接受   

## 可参考此文章  https://www.cnblogs.com/endsock/p/3480093.html


