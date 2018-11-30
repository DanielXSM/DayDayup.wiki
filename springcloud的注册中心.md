## 注册中心的配置文件
``` java
server:
  port: 8761
eureka:
  server:
    #是否开启自我保护（运行期间spring会统计信条失败的比例在15分钟之内是否低于85%，如果不低于85%，Eureka会将实例注册信息保护起来，让这些实例不会过期）
    enable-self-preservation: false
    eviction-interval-timer-in-ms: 3000      #3秒钟自动剔除失效的节点
    response-cache-update-interval-ms: 3000  #eureka server刷新readCacheMap的时间
                                             #注意，client读取的是readCacheMap，这个时间决定了多久会把readWriteCacheMap的缓存更新到readCacheMap上
  client:
    register-with-eureka: false #自己也注册到注册中心
    fetch-registry: false #需要从其他eureka节点获取注册信息
    service-url:
      default-zone: http://10.100.2.145:8761/eureka #设置与eureka交互的地址
  instance:
    hostname: produce2
    prefer-ip-address: true 
``` 
## 注册中心很简单，这里主要说一下注册中心的高可用配置 这里看到我设置了node-1，node-2两个配置文件，就是在启动应用的时候，分别启动不同的配置。 node-1的端口为9010，并向node-2注册，配置如下
``` java 
server:
  port: 9010
spring:
  application:
    name: mss-eureka
eureka:
  instance:
    hostname: mss-eureka
  client:
    register-with-eureka: false
    fetch-registry: false
    service-url:
      defaultZone: http://${eureka.instance.hostname}:${server.port}/eureka/
  server:
  #### 清理间隔（单位毫秒，默认是60*1000），开发环境设置如下可快速移除不可用的服务
    eviction-interval-timer-in-ms: 5000
    enable-self-preservation: false
###actuator监控点 start####
endpoints:
  health:
    sensitive: false
    enabled: true
##默认情况下很多端点是不允许访问的，会返回401:Unauthorized
management:
  security:
    enabled: false
###actuator监控点 end####
```
## node-1 
``` java 
server:
  port: 9010
spring:
  application:
    name: register ##name必须一样，不然高可用会导致unavailable-replicas
eureka:
  instance:
    hostname: register1
  client:
    register-with-eureka: true 
    fetch-registry: true 
    service-url:
      defaultZone: http://register2:9011/eureka/
```
## node-2
``` java 
server:
  port: 9011
spring:
  application:
    name: register 
eureka:
  instance:
    hostname: register2
  client:
    register-with-eureka: true 
    fetch-registry: true 
    service-url:
      defaultZone: http://register1:9010/eureka/
``` 
**这里注意一下：spring.application.name需要一致，不然会出现unavailable-replicas的情况**
