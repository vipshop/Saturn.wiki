# 1.背景
Saturn 2.1.2版本提供了高可用性的改进，增加了很多功能，同时包含了过去诸多版本的bug fixing。

## 1.1高可用改进
Saturn 2.1.2版本在高可用方面做了很大的改进。假如ZK集群crash，运维人员可以通过Saturn console界面进行切换：将crash的ZK集群所管治的所有域切换到新的ZK集群中去。切换后，executor无须重启即可自动发现新的ZK集群，并且恢复工作。

## 1.2新功能
Console
* 限制同一个域的作业数量不超过设定的最大数量。
* 增加了作业配置历史版本恢复功能。
* 将注册中心的通过数据库表进行管理。
* 将多个ZK集群的域合并到左边的导航树中。
* 限制Console只能对特定的zk集群进行Sharding管理和Dashboard的统计。

Executor
ZK client connection/session timeout可通过环境变量配置。

# 2. 适用范围
此次升级适用于所有低于2.1.2的版本。

# 3. 升级步骤
## 3.1 Console升级步骤

### 3.1.1获取并安装2.1.2的Console发布包
从https://github.com/vipshop/Saturn/releases下载最新的saturn console。

具体的安装指南请参考 [Saturn Console安装指南](https://github.com/vipshop/Saturn/wiki/saturn%E9%83%A8%E7%BD%B2%E6%96%87%E6%A1%A3%E4%B9%8Bconsole)

### 3.1.2安装mysql，并创建Saturn数据库表

安装mysql5.0及以上版本，并创建数据库，编码格式为UTF-8。

创建数据库表，表结构的定义在db/mysql/saturn_console.sql文件中。

### 3.1.3初始化Zk集群信息
根据当前的ZK集群，初始化ZK集群信息，参考以下的sql，插入ZK集群信息。有多少个ZK集群，就需要插入对应的数据。

> insert into zk_cluster_info (zk_cluster_key, alias, connect_string) values('/saturn','zk导航树','localhost:2181')

注意：以上sql中的values是样例，请根据实际数据进行更改。

### 3.1.4配置环境变量

Saturn Console2.1.2版本的环境变量变化如下：

**去除**

REG_CENTER_JSON_PATH

**增加**

VIP_SATURN_CONSOLE_CLUSTER（每台Console的集群ID，用来做限定ZK集群的Sharding服务和Dashboard计算，需要配合系统配置一起使用，参考3.1.5节）

**变化**

以下的环境变量，在2.1.2版本之前是可选的，在2.1.2版本为必须设定的

SATURN_CONSOLE_DB_URL
SATURN_CONSOLE_DB_USERNAME
SATURN_CONSOLE_DB_PASSWORD



## 3.2 Executor升级步骤

