# 1. 部署前准备 #

硬件准备：

一台linux服务器

软件准备:

zookeeper >= 3.4.6

jdk >= 1.7

# 2. 开始部署 #
## 2.1 安装jdk ##
从http://www.oracle.com/technetwork/java/javase/downloads/index.html 下载最新版的jdk，并安装。

## 2.2 安装zookeeper
从http://zookeeper.apache.org/releases.html#download 下载3.4.6版本的zookeeper并安装。

**注意：**
1. Zookeeper的启动脚本默认不包含任何JVM参数，在生产环境中部署时需添加必要的内存与GC参数。
1. 在开发测试环境只需启动一台ZK, 而在生产环境需要启动至少3台的ZK集群。

## 2.3 下载console ##
从https://github.com/vipshop/Saturn/releases
下载最新的saturn console，
解压得到saturn-console-{version}-exec.jar，将之放到合适的目录，比如/apps/saturn-console/saturn-console-{version}-exec.jar

## 2.3 准备域配置json文件 ##
域配置json文件用于定义saturn系统中的组织名，namespace，以及ZK的连接串，格式如下：


    [
        {
            "nameAndNamespace":"/name/namespace",
            "zkAddressList":"ip:port,ip:port,..."
        }
    ]

nameAndNamespace：namespace以及其所属组织名的定义，上例中的name是组织名。关于namespace和组织名的解释，参见 [Saturn架构文档的术语定义](https://github.com/vipshop/Saturn/wiki/Saturn%E6%9E%B6%E6%9E%84%E6%96%87%E6%A1%A3)。

zkAddressList: zk连接字符串, 以逗号分隔，指向ZK集群中所有服务器。

我们在此先准备一个域名称为 saturn-it.vip.com，它所属的组织名为 测试组， 这个测试域只使用1台ZK，ip地址为192.168.0.1，端口为2181(请替换为实际的地址和端口)，那么我们的json文件内容如下：


    [
        {
            "nameAndNamespace":"/测试组/saturn-it.vip.com",
            "zkAddressList":"192.168.0.1:2181"
        }
    ]

我们把它保存在某个路径，比如/apps/saturn/config/regcenter.json

## 2.4 配置环境变量，指向刚刚创建的json文件 ##

    export REG_CENTER_JSON_PATH=/apps/saturn/config/regcenter.json

## 2.5 启动saturn console ##
    可通过参数SATURN_CONSOLE_LOG指定日志路径
    cd /apps/saturn-console
    
    java -DSATURN_CONSOLE_LOG=/apps/saturn-console -jar saturn-console-{version}-exec.jar > ./saturn-console-opensource-start.log 2>&1 &
 
访问http://{ip}:9088 即可看到saturn控制台。其中ip指的是console安装的机器的IP。

注意，如果是在生产环境启动console，建议增加一些JVM启动参数：

for jdk1.7:

    -Xmx2G -Xms2G -XX:PermSize=256m -XX:MaxPermSize=512m -XX:+UseConcMarkSweepGC -XX:+UseCMSInitiatingOccupancyOnly -XX:CMSInitiatingOccupancyFraction=75 -XX:+ExplicitGCInvokesConcurrent -Xloggc:${HOME}/gc_zk.log -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:ErrorFile=${HOME}/hs_err_%p.log -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=${HOME}

for jdk1.8:
    
    -Xmx2G -Xms2G -MetaspaceSize=256m -MaxMetaspaceSize=512m -XX:+UseConcMarkSweepGC -XX:+UseCMSInitiatingOccupancyOnly -XX:CMSInitiatingOccupancyFraction=75 -XX:+ExplicitGCInvokesConcurrent -Xloggc:${HOME}/gc_zk.log -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:ErrorFile=${HOME}/hs_err_%p.log -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=${HOME}



至此,saturn console部署完成!