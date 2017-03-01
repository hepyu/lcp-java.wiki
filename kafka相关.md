# (1).kafka安装

## 1.安装JAVA JDK

自带位置：/usr/jdk64

设置JAVA的环境变量

/etc/profile 

·在profile文件末尾加入： 

export JAVA_HOME=/usr/share/jdk1.6.0_14 

export PATH=$JAVA_HOME/bin:$PATH 

export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar 

## 2.安装scala

我下载的是官方：scala-2.11.8.tgz版本。

下载解压后配置环境变量

export SCALA_HOME=/data/apps/scala-2.11.8

export PATH=$SCALA_HOME/bin:$PATH

source /etc/profile立刻生效

scala -version

## 3.下载gradle（类似maven的构建工具）

https://services.gradle.org/distributions/gradle-2.13-all.zip

配置环境变量。配置GRADLE_HOME到你的gradle根目录当中，然后把%GRADLE_HOME%/bin（linux或mac的是$GRADLE_HOME/bin）加到PATH的环境变量。

export GRADLE_HOME=/data/apps/gradle-2.13

export PATH=$GRADLE_HOME/bin:$PATH

source /etc/profile立刻生效

gradle -version

## 4.到kafka目录下执行gradle jar进行源码编译

先执行1->3

download source code：我下载的是官方源码：kafka-0.10.0.0-src.tgz版本。

官方doc参考：http://kafka.apache.org/documentation.html#quickstart 

## 5.启动zookeeper:

bin/zookeeper-server-start.sh config/zookeeper.properties

## 6.启动kafka:

bin/kafka-server-start.sh config/server.properties