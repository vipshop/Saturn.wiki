Run Saturn-docker/quickstart-docker.sh in Linux/Unix/MacOS.

This script will do the following things：
- Build the demo initialization image based on the office OpenJDK7 image
- Build the Saturn Console image based on the office OpenJDK7 image
- Build the Saturn Executor image based on the office OpenJDK7 image
- Start a demo cluster with one zookeeper container, one demo container, one console container and two executor containers.
- Initial a java job and a shell job, and then start them.

Visit http://localhost:9088 and enjoy it.