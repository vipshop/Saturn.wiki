The project _saturn-integrate_ define the event interface in `ReportAlarmService`. You can dependency _saturn-integrate_, and implements `ReportAlarmService` with your report event alarm framework. The detail interfaces, please see it's javadoc. Haha...

Now, The project _saturn-console_ has use it, The implements class is <code>ReportAlarmServiceImpl</code>, please do coding to it.

The interfaces:

* `allShardingError(String namespace, String hostValue) ` 
  > The NamespaceShardingService execute allSharding error
* `dashboardContainerInstancesMismatch(String namespace, String taskId, int configInstances, int runningInstances)`  
  > Dashboard refresh data, find the container instances is mismatch
* `dashboardAbnormalJob(String namespace, String jobName, String shouldFiredTime) ` 
  > Dashboard refresh data, find the abnormal job
* `dashboardTimeout4AlarmJob(String namespace, String jobName, List<Integer> timeoutItems, int timeout4AlarmSeconds)`  
  > Dashboard refresh data, find that the job is timeout