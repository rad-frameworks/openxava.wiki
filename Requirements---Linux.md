Thanks to the linux, shell and docker, you don't need to dirty your operative system with a lot of tools. Follow these steps to have all the requirements, just copy and pasting to your shell. After the close of shell tab, your o.s will be pristine as always.

# Java tools

If you already have java, maven and ant in your o.s, skip this doc. To validate, execute these commands on your shell and check the results:

```
java -version
openjdk version "1.8.0_262"
OpenJDK Runtime Environment (build 1.8.0_262-b10)
OpenJDK 64-Bit Server VM (build 25.262-b10, mixed mode)

mvn -version
Apache Maven 3.8.1 (05c21c65bdfed0f71a2f2ada8b84da59348c4c5d)
Maven home: /home/jrichardsz/Apps/apache-maven-3.8.1
Java version: 1.8.0_262, vendor: Oracle Corporation, runtime: /home/jrichardsz/Apps/openjdk-8u262-b10/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "5.13.0-30-generic", arch: "amd64", family: "unix"

ant -version
Apache Ant(TM) version 1.9.15 compiled on May 10 2020
```

Download the following files on any part of your disk

- **OpenJDK8U-jdk-jfr_x64_linux_8u262b10.tar.gz** from https://github.com/AdoptOpenJDK/openjdk8-upstream-binaries/releases/tag/jdk8u262-b10
- **apache-maven-3.8.1-bin.tar.gz** from https://archive.apache.org/dist/maven/maven-3/3.8.1/binaries/
- **apache-ant-1.9.15-bin.tar.gz** from https://archive.apache.org/dist/ant/binaries/

Unzip them, and export the values customizing the locations. In this example, I unzipped them in this folder `/home/foo` 

```
export JAVA_HOME=/home/foo/openjdk-8u262-b10
export PATH=$PATH:$JAVA_HOME/bin
export MAVEN_HOME=/home/foo/apache-maven-3.8.1
export PATH=$PATH:$MAVEN_HOME/bin
export ANT_HOME=/home/foo/apache-ant-1.9.15
export PATH=$PATH:$ANT_HOME/bin
```

After this, check the version again and validate the command success

# Docker

Depending of your distro, you could use the official installation steps:

https://docs.docker.com/engine/install/ubuntu/

Or use my script: https://gist.github.com/jrichardsz/cf8fcec5f652a0cca432120c15d8595f#file-docker_docker_compose_oneclick_install-v1-sh which is a kind of one-click script. I tested it on: ubuntu desktop, ubuntu server, aws ec2 ubuntu, alibaba vps and https://datacrunch.io/

Download it and execute. 
