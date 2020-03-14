1、一切组件皆作为服务接入
* 如zuul、config server，都作为一个服务注册到eureka上
* 甚至eureka的集群，各个节点均作为服务注册到其他eureka上

2、eureka和zk的不同
* e注重可用性ap，z注重一致性c
* e以p2p结构为主，见1；zk以主从结构为主

![简单架构图](SC-1.png)