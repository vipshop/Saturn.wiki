## Saturn产品路线图规划

特别声明：该规划只是目前的一个产品演进说明，Saturn团队所努力的方向！

#### New Features

- RabbitMQ消息作业的支持(一个分片一个队列，处理结果支持发送回队列等)
- 集群级别的Dashboard(Executor、Job等维度)
- 与Marathon集成，支持Executor容器的定时排班的方式伸缩、容器资源的无缝迁移、支持CMD方式进入容器debug
- 多业务版本支持，支持业务灰度发布、灰度升级
- 数据上报到console
- 新增作业可以同时上传作业实现jar
- 支持消息作业／定时作业调用HTTP/HTTPS接口以及作业结束将结果回送HTTP/HTTPS接口
- 支持一次性定时调度作业

...
