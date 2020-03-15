1、一切组件皆作为服务接入
* 如zuul、config server，都作为一个服务注册到eureka上
* 甚至eureka的集群，各个节点均作为服务注册到其他eureka上
* 组件：更多的是静态的概念。服务：组件的动态化，加入了很多运行时的功能

2、eureka和zk的不同
* e注重可用性ap，z注重一致性c
* e以p2p结构为主，见1；zk以主从结构为主

3、和netflix的龌龊
* zuul的不及时更新，导致自研gateway
* 后续版本，springcloud的netflix套件只留了个eureka。现在搞了个springcloud zk，估摸以后eureka也换掉
* freign变成了openfreign
* 自研的circuit breaker替换了hystrix

4、和各大云厂商的集成
* 直接配置化使用az、aws、ali上面的一些组件，本身就剩个springboot了
* 有点serverless的味道
* 组件，也可以当成一种服务。如注册发现、网关接入、日志跟踪、配置
* 缺点，绑定太死，当要迁移或者实施多云化的时候成本高

![简单架构图](SC-1.png)