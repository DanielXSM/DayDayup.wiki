# springcloud 详解  https://github.com/babylikebird/Micro-Service-Skeleton
# 疑问随笔
## IDEA中的.iml文件和.idea文件夹 是什么？
* 初次使用IDEA，创建一个maven工程，发现在目录结构中产生了两个不一样的东西——.iml文件和.idea文件夹。

非常好奇，所以立刻上网查找了这两个东西的信息。

iml是 intellij idea的工程配置文件，里面是当前project的一些配置信息。.Idea存放项目的配置信息，包括历史记录，版本控制信息等。其实可以不用理它。

如果觉得看着麻烦的话，我们可以配置隐藏。点击file->Settings->File types,在右下角的Ignore files and folders中可以将.idea隐藏，但是似乎不可以隐藏.iml文件。

# 注解的理解

## @FrameworkEndpoint : 
* @Controller的同义词，但仅用于框架提供的端点（因此它永远不会与用@Controller定义的用户自己的端点冲突）。
与@RequestMapping和所有其他@Controller功能一起使用（and match with a FrameworkEndpointHandlerMapping in the servlet context）

## @JsonInclude(value=Include.NON_NULL)
* 是用再实体类的方法类的头上  作用是实体类的参数查询到的为null的不显示
## @JsonFormat(pattern="yyyy-MM-dd HH:mm", timezone="GMT+8")
* private Date regisDate; //注册时间 
## @DateTimeFormat
* 用于接收 前端传的时间值自动转换 可以是Date 可以是string   注意  格式要一样 如yyyy-MM-dd   yyyy/MM/ddd

## Eureka的server端会发出5个事件通知，分别是： 

* EurekaInstanceCanceledEvent 服务下线事件
* EurekaInstanceRegisteredEvent 服务注册事件
* EurekaInstanceRenewedEvent 服务续约事件
* EurekaRegistryAvailableEvent Eureka注册中心启动事件
* EurekaServerStartedEvent Eureka Server启动事件




