1、API包里自带cosumer xml
* 优点：方便调用方，只要引入和配置下dubbo property就可使用
* 缺点：不够灵活

2、group和dubbo.registry.register联合使用
* 优点：开发本地可直连QA环境服务，而不发布自己的provider
* 缺点：开发人员频繁更改dubbo proeprty文件，提交到svn影响他人；如果将dubbo proeprty文件ignore，有些新加的属性就要其他开发都人手加

3、timeout设置
* 全局设置，粒度太粗；每个service设置，又略显麻烦
* 全局设置一个较小的，适用大部分；特别长时间的service，单独设置。有些service在不同环境中性能不一致，需要不断观察优化