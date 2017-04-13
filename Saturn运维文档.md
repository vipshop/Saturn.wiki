# 1. executor运维

## 1.1 启动
    ./staturn-executor.sh start -n {namespace} -e {executorName} -env {dev|product} jvmargs

-n: namespace，必填。executor必须属于某个namespace，namespace需在console的域配置json文件中定义（具体参见[Saturn部署文档之console](https://github.com/vipshop/Saturn/wiki/saturn%E9%83%A8%E7%BD%B2%E6%96%87%E6%A1%A3%E4%B9%8Bconsole) )

-e: executorName, 必填。executor的唯一标识

-env:可选。用于定义HEAP大小，可选值为dev及product,默认为product； 当选择dev模式时，启动参数增加-Xmx512m； 当选择product模式时，启动参数增加-Xmx2048m; 

jvmargs: 可选。其它JVM启动参数

## 1.2 停止

    ./staturn-executor.sh stop

## 1.3 监控
executor启动时会开启jmx，IP为网卡第一个非本地IP，端口为24501，可以通过jmx监控工具进行监控。

## 1.4 日志
exeucutor启动之后，日志默认保存在/apps/logs/saturn/{namespace}/{executorname}-{ip}/目录下。







