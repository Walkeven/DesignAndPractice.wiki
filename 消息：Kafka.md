1、Sequence IO和random access的考虑
* 利用了os cache的顺序磁盘读写，未必就比内存的随机读写慢。基于发展的观点，disk越来越快，ssd越来越廉价

2、stream的一些概念，和spark很像
* source、sink

3、通过使用offset以及不同partition绑定不同consumer，保证分区内消息的顺序性
* 保证每个group只消费一次
* 流计算里的exactly once
* offset在分区内unique

4、每个分区的follower通过消费leader的消息，完成replication
* 内外统一方式，类似eureka集群