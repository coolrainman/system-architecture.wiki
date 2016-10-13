Monolithic缺点:

    开发效率低：所有的开发在一个项目改代码，递交代码相互等待，代码冲突不断
    代码维护难：代码功能耦合在一起，新人不知道何从下手
    部署不灵活：构建时间长，任何小修改必须重新构建整个项目，这个过程往往很长
    稳定性不高：一个微不足道的小问题，可以导致整个应用挂掉
    扩展性不够：无法满足高并发情况下的业务需求

Microservice:

    微服务的目的是有效的拆分应用，实现敏捷开发和部署 。

    一些列的独立的服务共同组成系统
    单独部署，跑在自己的进程里
    每个服务为独立的业务开发
    分布式的管理

![分库](http://mmbiz.qpic.cn/mmbiz/LaW7jDBKBg3G7TxZibN3wJZn14JHLTlGAu8QGkYDxibGzhKgmt8xNnq5uLctAxGetk9cIv0OBrlN9wktVzarjswg/640?wx_fmt=jpeg&wxfrom=5&wx_lazy=1)
