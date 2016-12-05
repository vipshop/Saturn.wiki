The docker demo only for Linux/Unix/MacOS.

### How to run the demo
```
$git clone https://github.com/vipshop/Saturn
$git checkout develop
$cd Saturn/saturn-docker/
$chmod +x quickstart-docker.sh
$ ./quickstart-docker.sh
```

### Description
This script will do the following things：
- Build the demo initialization image based on the office OpenJDK7 image
- Build the Saturn Console image based on the office OpenJDK7 image
- Build the Saturn Executor image based on the office OpenJDK7 image
- Start a demo cluster with one zookeeper container, one demo container, one console container and two executor containers.
- Initial a java job and a shell job, and then start them.

Visit http://localhost:9088 and enjoy it.