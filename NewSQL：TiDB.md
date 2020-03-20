1、sql。。nosql。。newsql
* 螺旋上升的发展路径。。。
* sql这门特别的编程语言深入人心，大数据框架、流计算框架纷纷支持，感觉日后一些AI框架也会支持。方佛工业标准。

2、一些join操作，会导致tidb high cpu假死
* 多个表的join有时候不能下推到kv层，导致大量数据在tidb层连接，直接oom
* 但是在mysql却能很快出来