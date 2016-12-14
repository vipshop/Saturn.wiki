Run quickstart/quickstart.bat if using Windows, quickstart/quickstart.sh for Linux/Unix/MacOS.  

This script will do the following things：

* start an embedded ZooKeeper at port 2182.
* start the Saturn Console where you can see the jobs and executors.
* start one Saturn Executor which will run the jobs in it.
* create a java job and start it by java code. (And the normal way is add job from console).
* visit [http://localhost:9088](http://localhost:9088) and enjoy it.

PreRequirments:

1. Java 7.0+
1. Maven 3.0.4 +