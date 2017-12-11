# 1. 开发前准备 #
请先阅读[saturn架构文档](https://github.com/vipshop/Saturn/wiki/Saturn%E6%9E%B6%E6%9E%84%E6%96%87%E6%A1%A3) 了解Saturn工作原理

# 2. 添加maven依赖
添加dependency

```
<dependency>
    <groupId>com.vip.saturn</groupId>
    <artifactId>saturn-job-api</artifactId>
    <version>master-SNAPSHOT</version>
</dependency>  
```

以及plugin

```
<plugin>
  <groupId>com.vip.saturn</groupId>
  <artifactId>saturn-plugin</artifactId>
  <version>master-SNAPSHOT</version>
</plugin>
```

# 2. 开发作业实现类 #

修改现在类或者增加一个新的类，继承自AbstractSaturnJavaJob ，实现 handleJavaJob方法及getObject方法。

```java
    public class DemoJob extends AbstractSaturnJavaJob {

        	@Override
        	public SaturnJobReturn handleJavaJob(final String jobName,final  Integer shardItem,final  String shardParam,final  SaturnJobExecutionContext context) {
            		System.out.println("我会出现在运行日志里.running handleJavaJob:"+jobName+"; "+shardItem +";"+ shardParam);
            		return new SaturnJobReturn("我是分片"+shardItem+"的处理结果");
	        }

        	public static Object getObject(){
		            //TODO 这里可以做一些初始化，比如初始化spring，初始化数据库连接池等
		            return new DemoJob();
        	}
    }
```

handleJavaJob：作业调用主入口，当调度周期到达时，saturn会调用该方法。传入参数如下：jobName作业名, shardItem分片编号（从0开始），分片参数（在console配置的分片参数)，context(调用上下文)。

getObject：作业工厂方法，saturn在初始化时会调用这个方法来创建作业实现类的对象，通常用于预热。

## 2.1 作业告警 
AbstractSaturnJavaJob提供了raiseAlarm()方法，允许作业主动上报告警到Saturn。

注意，告警逻辑需要用户自行实现ReportAlarmService.raise()方法。详情查看[这里](https://github.com/vipshop/Saturn/wiki/Use-Custom-Event-Alarm)

下面是例子：

```java
        // build alarm info
        AlarmInfo.AlarmInfoBuilder alarmInfoBuilder = new AlarmInfo.AlarmInfoBuilder();
        AlarmInfo alarmInfo = alarmInfoBuilder.level("CRITICAL").name("TEST.ALARM").title("TEST.TITLE").message("this is a msg.").customField("key1", "value1").build();

        try {
            raiseAlarm(jobName, shardItem, alarmInfo);
        } catch (SaturnJobException e) {
            // handle exception here.
        }

```



# 3.在eclipse中调试作业 #

点工程右键 -> Run/Debug As -> Run Configuration 

<img src="https://raw.githubusercontent.com/vipshop/Saturn/doc/userguide/eclipse1.png" width="600">
<img src="https://raw.githubusercontent.com/vipshop/Saturn/doc/userguide/eclipse2.png" width="600">

* namespace： 命名空间(命名空间用于对作业进行分组，作业必须属于某个命名空间，同一个命名空间下的作业名不能重复）

* executorName：执行结点唯一标识（必填）

* VIP_SATURN_ZK_CONNECTION： ZK连接地址串


## 4 在console添加作业 ##

添加作业


<img src="https://raw.githubusercontent.com/vipshop/Saturn/doc/userguide/addjavajob.png" width="450">

* 作业类型： 分为Java定时作业和Shell定时作业，这里选择Java定时作业

* 作业名：作业ID标识，namespace下必须唯一

* 作业实现类：作业实现类的完整包名+类名

* cron表达式：作业定时表达式

* 作业分片总数：表示并发执行的数量，2代表该作业同时有两个进程在并发执行，每个进程都有自己专门的脚本和参数(这些进程可能同跑在不同机器上的)。

* 分片序列号/参数对照表：定义每个分片执行的完整脚本路径及参数。这是saturn最重要的参数之一。分片号从0开始，最大为分片总数-1。

* 作业描述信息：作业描述

## 5 启动作业 ##

<img src="https://raw.githubusercontent.com/vipshop/Saturn/doc/userguide/enablejavajob.png" width="600">

## 6 部署作业 ##
运行以下命令打包

    mvn saturn:zip

得到**-app.zip的一个压缩包，参照[saturn Executor部署指引](https://github.com/vipshop/Saturn/wiki/Saturn%E9%83%A8%E7%BD%B2%E6%96%87%E6%A1%A3%E4%B9%8Bexecutor) 将压缩包部署到executor。