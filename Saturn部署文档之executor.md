#1 部署前准备#
硬件准备

1台linux服务器

软件准备

jdk >= 1.7

#2 开始部署#

##2.1 安装jdk##
从http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html 下载最新版的jdk，并安装。

##2.2 获取executor##
从https://oss.sonatype.org/content/repositories/snapshots/com/vip/saturn/saturn-executor/ 下载最新的saturn-executor，
得到saturn-executor-{version}-zip.zip，将之放到合适的目录，比如saturn-executor-{version}-zip.zip。
将之解压，得到saturn-executor-{version}，目录结构如下：

    saturn
        -bin
        -lib
        -saturn-executor.jar
        -demo_script

bin： 存放executor的启动脚本

lib:  存放executor的依赖及第三方jar包

saturn-executor.jar: executor启动的主jar

demo_script: 一些演示用的脚本

##2.3 配置zk连接地址##
executor启动时会从环境变量VIP_SATURN_ZK_CONNECTION读取ZK连接字符串，因此需要配置此环境变量。

    export VIP_SATURN_ZK_CONNECTION=zkip:2181

！注意：这里的zkip请替换为正确的zookeeper的监听端ip，2181请替换为正确的zookeeper的监听端口

##启动executor##

    chmod a+x bin/saturn-executor.sh
    bin/saturn-executor.sh start -n saturn-it.vip.com -e executor_001 -env dev

-n：本executor所属的域名，即namespace

-e: 本executor的唯一ID

-env: 运行模式，可取值为dev/product， dev模式下-Xmx为512m，product模式下-Xmx为2G

##2.4 部署shell作业##
把开发好的shell脚本放在某一个目录，比如/apps/saturn/shell目录，然后通过 console 添加作业即可。

##2.5 部署java作业##
saturn executor启动时会扫描 saturn目录的同级目录下的apps目录并加载这个目录下（含子目录)所有的jar包定义的类(关于这个原理，请参考[Saturn架构文档](https://github.com/vipshop/Saturn/wiki/Saturn%E6%9E%B6%E6%9E%84%E6%96%87%E6%A1%A3) )，因此可以把开发好的jar包及其依赖包一起放在 apps目录，目录结构如下：

    saturn
        -bin
        -lib
        -saturn-executor.jar
        -demo_script
    app
        -lib/xxxxx.jar
        -lib/xxxxx.jar

可以通过 -d 参数来重新定义executor寻找作业实现类的路径，比如

    bin/saturn-executor.sh start -n saturn-it.vip.com -e executor_001 -d /apps/jobs

以上面的命令启动后，exeucutor会从/apps/jobs中寻找作业实现类。

##2.6 executor日志##
exeucutor启动之后，日志默认保存在/apps/logs/saturn/{namespace}/{executorname}-{ip}/目录下；
可以通过启动参数修改日志保存路径，具体参数为：

    bin/saturn-executor.sh start -n saturn-it.vip.com -e executor_001 -Dsaturn.log.dir=/apps/logs/otherdir

