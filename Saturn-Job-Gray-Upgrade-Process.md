### Saturn作业灰度过程说明





### Process

![process](https://github.com/vipshop/Saturn/blob/doc/upgrade/gray-upgrade.png)

##### Plantuml Code

```
@startuml
title "Job Gray Upgrade"
actor User
participant SaturnConsole as UI
participant ShardingService as sd
participant Zookeeper as zk
participant Executor1 as e1
participant Executor2 as e2
User -> e1: Offline executor
e1 -> e1: Shutdown jobs gracefully
sd -> zk: Detect executor offline
sd -> zk: Re-sharding service
sd -> e2: move all jobs in Executor1
e2 -> e2: Schedule jobs from Executor1
User -> e1: Upgrade executor with new business code
User -> e1: Online executor
sd -> zk: Detect the executor online
sd -> zk: Re-sharding service
sd -> e1: rebalance jobs, some old jobs will move to Executor1
e1 -> e1: Schedule jobs from Executor2
User -> UI: Verify old jobs in new executor
User -> e1: Verify old jobs in new executor
User -> UI: Create a new job which the needs new business code and startup it
sd -> zk: Detect the new job started
sd -> e1: Only sharding the new job in this executor which cotains new business code
e1 -> e1: Schedule the new job
User -> UI: Verify the new job in the new executor
User -> e1: Verify the new job in the new executor
@enduml
```