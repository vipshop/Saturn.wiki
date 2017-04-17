## 1 查询域下的作业

1.1 请求地址：`/rest/v1/{namespace}/jobs`
 
1.2 请求方式：`GET`

1.3 参数说明：

| 参数名 | 类型 | 是否可选 | 描述 |
|:-----:|:----:|:--------:|:----:|
| namespace | String | 必填 | 域名 |

1.4 返回内容格式：application/json;charset=UTF-8
  
1.5 返回结果：

1.5.1 状态码200，返回内容为JSON字符串，内容demo如下：
```
[
    {
        "jobName": "DemoShellJob", // 作业名称
        "description": "shell作业例子", // 作业描述
        "runningStatus": "READY", // 作业运行状态
        "enabled": true, // 作业启用状态
        "jobConfig": {
            "channelName": "", // 发送返回结果的Channel名称
            "cron": "0/5 * * * * ?", // 作业调度的cron表达式
            "jobClass": "", // 作业类
            "jobParameter": "", // 作业参数
            "jobType": "SHELL_JOB", // 作业类型
            "loadLevel": 1, // 作业负荷
            "localMode": false, // 是否为本地模式
            "pausePeriodDate": "", // 暂停时间日期段
            "pausePeriodTime": "", // 暂停时间时分段
            "preferList": "@yfb-saturn-java.vip.vip.com-xptest1", // 优先Executor列表
            "queueName": "", // MSG作业消费的Queue名称
            "shardingItemParameters": "0=echo 0,1=echo 1", // 分片参数对照表
            "shardingTotalCount": 2, // 分片总数
            "timeout4AlarmSeconds": 0, // 作业超时（告警）时间
            "timeoutSeconds": 0, // 作业超时（Kill线程/进程）时间
            "useDispreferList": true, // 是否使用非优先Executor
            "useSerial": false, // MSG作业是否串行消费
            "jobDegree": 0, // 作业重要等级：0:没有定义,1:非线上业务,2:简单业务,3:一般业务,4:重要业务,5:核心业务
            "dependencies": "" // 依赖的作业
        },
        "statistics": {
            "lastBeginTime": 1479810720246, // 作业最近执行开始时间
            "lastCompleteTime": 0, // 作业最近执行完成时间
            "nextFireTime": 1479810725000, // 作业下次开始执行时间
            "processCount": 12, // 作业执行次数
            "processErrorCount": 0 // 作业执行失败次数
        }
    }
]
```

1.5.2 状态码500，返回内容为JSON字符串，内容demo如下：

`{"message":"The namespace of parameter is required"}`

## 2 启用作业

2.1 请求地址：`/rest/v1/{namespace}/{jobName}/enable`

2.2 请求方式：`POST`

2.3 参数说明：

| 参数名 | 类型 | 是否可选 | 描述 |
|:-----:|:----:|:--------:|:----:|
| namespace | String | 必填 | 域名 |
| jobName | String | 必填 | 作业名 |

2.4 返回内容格式：application/json;charset=UTF-8

2.5 返回结果：

2.5.1 状态码200，成功。原先处于禁用状态，启用成功。

2.5.2 状态码201，成功。原先已经处于启用状态。

2.5.3 状态码403，失败。连续两次更新时间不得小于3秒。返回内容JSON字符串，内容如下：

`{"message":"The update interval time cannot less than 3 seconds"}`

2.5.4 状态码500，失败，返回内容为JSON字符串，内容demo如下：

`{"message":"The namespace of parameter is required"}`

## 3 禁用作业
3.1 请求地址：`/rest/v1/{namespace}/{jobName}/disable`

3.2 请求方式：`POST`

3.3 参数说明：

| 参数名 | 类型 | 是否可选 | 描述 |
|:-----:|:----:|:--------:|:----:|
| namespace | String | 必填 | 域名 |
| jobName | String | 必填 | 作业名|

3.4 返回内容格式：`application/json;charset=UTF-8`

3.5 返回结果：

3.5.1 状态码200，成功。原先处于启用状态，禁用成功。

3.5.2 状态码201，成功。原先已经处于禁用状态。

3.5.3 状态码403，失败。连续两次更新时间不得小于3秒。返回内容JSON字符串，内容如下：

`{"message":"The update interval time cannot less than 3 seconds"}`

3.5.4 状态码500，失败，返回内容为JSON字符串，内容demo如下：

`{"message":"The namespace of parameter is required"}`
