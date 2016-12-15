Run quickstart/quickstart.bat if using Windows, quickstart/quickstart.sh for Linux/Unix/MacOS.  

This script will do the following things：

* start the Saturn Console where you can see the jobs and executors.
* start an embedded ZooKeeper in Saturn Console at port 2182.
* start one Saturn Executor which will run the jobs in it.
* create a java job and start it by java code. (the normal way is add job from console).
* visit [http://localhost:9088](http://localhost:9088) and enjoy it.

PreRequirments:

1. Java 7.0+
1. Maven 3.0.4 +

***

进一步阅读：

* [Saturn架构文档](https://github.com/vipshop/Saturn/wiki/Saturn%E6%9E%B6%E6%9E%84%E6%96%87%E6%A1%A3), 了解Saturn架构。
* [Saturn Console部署](https://github.com/vipshop/Saturn/wiki/saturn部署文档之console), 部署真正的Saturn Console。
* [Java Job开发指南](https://github.com/vipshop/Saturn/wiki/saturn%E5%BC%80%E5%8F%91%E6%8C%87%E5%BC%95%E4%B9%8Bjava),开发并在Console中添加一个真正的Java Job。
* [Saturn Executor部署](https://github.com/vipshop/Saturn/wiki/Saturn部署文档之executor),部署真正的Saturn Executor。