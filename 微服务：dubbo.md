1、API包里自带cosumer xml
* 优点：方便调用方，只要引入和配置下dubbo property就可使用
* 缺点：不够灵活

2、group和dubbo.registry.register联合使用
* 优点：开发本地可直连QA环境服务，而不发布自己的provider
* 缺点：开发人员频繁更改dubbo proeprty文件，提交到svn影响他人；如果将dubbo proeprty文件ignore，有些新加的属性就要其他开发都人手加

3、timeout设置
* 全局设置，粒度太粗；每个service设置，又略显麻烦
* 全局设置一个较小的，适用大部分；特别长时间的service，单独设置。有些service在不同环境中性能不一致，需要不断观察优化
* 大部分时候，开发都会整个service配置，懒得在method level设置，而service里方法各不相同

4、retries设置
* 类似timeout，因为大部分为读操作，幂等，故全局设置了(instance总数-1)；非幂等操作单独设置
* 大部分时候，开发都会整个service配置，懒得在method level设置，service里有读有写

5、线程池问题
* 默认的dubbo协议使用线程数默认为200，当服务实例里的某个服务被频繁调用后，其他服务无法进入，服务器资源正常，实例类似假死
* 要么将大流量服务单独实例，要么在改服务商限制线程数

6、日志跟踪
* 可通过加入filter和透传参数，在调用链上传播traceid
* 日志汇总到elastic后，能够以traceid拎出调用日志

7、配置中心
* 实例多了后，靠property文件优点繁琐，可考虑引入一些配置组件，类似springcloud config，作统一管理
* 但是，引入多一个config server，出问题时又得多一层排查，不如本地文件来的直接