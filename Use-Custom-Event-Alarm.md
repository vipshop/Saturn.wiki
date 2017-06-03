The project _saturn-integrate_ define the event interface in `ReportAlarmService`. Your project can depend on _saturn-integrate_, and implements `ReportAlarmService` with your report event alarm framework. The detail interfaces, please see it's javadoc. Haha...

Now, The project _saturn-console_ has use it, The implements class is <code>ReportAlarmServiceImpl</code>, please do coding to it.

The interfaces:

* `allShardingError` 
  > The NamespaceShardingService execute allSharding error
* `dashboardContainerInstancesMismatch`  
  > Dashboard refresh data, find the container instances is mismatch
* `dashboardAbnormalJob` 
  > Dashboard refresh data, find the abnormal job
* `dashboardTimeout4AlarmJob`  
  > Dashboard refresh data, find that the job is timeout
* `raise`
  > Raise customized alarm by job.