**该页面正在更新中，用户请忽略**

说明：RequestParam参数, 加粗的是必填, 否则是可选
## HomeController
RootPath: `/console/home`

| Uri         | Method | RequestParam    |
| ----------- | ------ | --------------- |
| /namespaces | GET    |                 |
| /namespace  | GET    | **`namespace`** |

## JobOverviewController
RootPath: `/console/job-overview`

| Uri                         | Method | RequestParam                             | Description                         |
| --------------------------- | ------ | ---------------------------------------- | ----------------------------------- |
| /jobs                       | GET    | **`namespace`**                          |                                     |
| /groups                     | GET    | **`namespace`**                          |                                     |
| /depending-jobs             | GET    | **`namespace`** <br> **`jobName`**       | 获取该作业依赖的作业                          |
| /depending-jobs-batch       | GET    | **`namespace`** <br> **`jobNames`**      |                                     |
| /depended-jobs              | GET    | **`namespace`** <br> **`jobName`**       | 获取依赖该作业的作业                          |
| /depended-jobs-batch        | GET    | **`namespace`** <br> **`jobNames`**      |                                     |
| /enable-job                 | POST   | **`namespace`** <br> **`jobName`**       |                                     |
| /enable-job-batch           | POST   | **`namespace`** <br> **`jobNames`**      |                                     |
| /disable-job                | POST   | **`namespace`** <br> **`jobName`**       |                                     |
| /disable-job-batch          | POST   | **`namespace`** <br> **`jobNames`**      |                                     |
| /remove-job                 | POST   | **`namespace`** <br> **`jobName`**       |                                     |
| /remove-job-batch           | POST   | **`namespace`** <br> **`jobNames`**      |                                     |
| /online-executors           | GET    | **`namespace`**                          | 获取该域下所有在线的Executor，用于批量选择优先Executor |
| /set-prefer-executors-batch | POST   | **`namespace`** <br> **`jobNames`** <br> **`preferList`** | 批量设置作业的优先Executor                   |
| /add-job | POST | **`namespace`** <br> **`JobConfig`**(jobType, jobName, jobClass, cron, shardingTotalCount, shardingItemParameters, description) |
| /import-jobs | POST | **`namespace`** <br> **`file`** | 导入作业 |
| /export-jobs | GET | **`namespace`** | 导出作业 |
| /export-jobs-template | GET |  | 下载导入作业模版 |

## JobConfigController
RootPath: `/console/job-detail/config`

| Uri     | Method | RequestParam    | Description |
| ------- | ------ | --------------- | ----------- |
| /get-config | GET | **`namespace`** <br> **`jobName`** | 获取作业配置 |
| /update-config | POST | **`namespace`** <br> **`JobConfig`** | 更新作业配置 |

## ExecutorOverviewController

RootPath: `/console/executor-overview`


| Uri     | Method | RequestParam    | Description |
| ------- | ------ | --------------- | ----------- |
| /executors   | GET    | **`namespace`** |      获取所有executors       |
| /executor-allocation | GET    | **`namespace`** <br> **`executorName`**  |      获取作业分片分配       |
| /traffic        |    POST    |   **`namespace`** <br> **`executorName`** <br> **`operation`**              |   摘取流量(operation=extract)及流量恢复(operation=recover)          |
| /shard-all   | POST    | **`namespace`** |      一键重排       |
| /remove-executor  | POST    |  **`namespace`** <br> **`executorName`**  |      移除离线的executor       |
| /remove-executor-batch  | POST    |  **`namespace`** <br> **`executorNames`**  |      批量移除离线的executor| 
| /dump  | POST    |  **`namespace`** <br> **`executorName`**  |一键dump，包括threaddump和gc.log      |       

## JobExecutionController

RootPath: `/console/job/execution`


| Uri     | Method | RequestParam    | Description |
| ------- | ------ | --------------- | ----------- |
| /status   | GET    | **`namespace`** <br> **`jobName`**  |      获取作业运行状态       |
| /log   | GET    | **`namespace`** <br> **`jobName`** <br> **`jobItem`**  |      获取作业日志信息       |
   