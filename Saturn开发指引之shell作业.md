# 1. 开发前准备 #
请先阅读[saturn架构文档](https://github.com/vipshop/Saturn/wiki/Saturn%E6%9E%B6%E6%9E%84%E6%96%87%E6%A1%A3) 了解saturn工作原理。
我们以一个最简单场景为例来介绍如何开发shell作业，场景如下：
一个脚本，它的作用是接受两个参数，把两个参数拼接起来并且输出

# 2. 开发shell脚本

    #/bin/sh

    echo "$1 $2"

将上述内容保存在executor所在机器的某个路径，比如/root/demojob.sh，并且设置+x权限;

!注意：这里的脚本可以是任何可以在shell直接运行的脚本或者命令.


# 3. 在console添加作业

<img src="https://raw.githubusercontent.com/vipshop/Saturn/doc/devguide/addShellJob.png" height="400">

参数解释如下：

作业类型： 分为Java定时作业和Shell定时作业，这里选择Shell定时作业

作业名称：作业ID标识，namespace下必须唯一

cron表达式：脚本执行的周期定义

作业分片总数：脚本并行执行的实例数，可能被安排到不同物理机器上并行执行。

分片参数对照表：定义每个分片执行的完整脚本路径及参数。这是saturn最重要的参数之一。分片号从0开始，最大为分片总数-1。

自定义参数：可作为alias（别名）用于分片参数对照表，实际执行过程中会被正确的值替换。比如上例中的{script} a b真正执行的过程中会被替换为/root/demojob.sh a b

作业描述信息：作业描述

# 4 启动作业
<img src="https://raw.githubusercontent.com/vipshop/Saturn/doc/userguide/enablejavajob.png" width="600">