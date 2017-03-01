参考文章：

1.http://www.cnblogs.com/haoxinyue/p/5723986.html


# (1).kafka单节点安装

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

# (2).基本概念

Kafka是一个开源的，分布式的，高吞吐量的消息系统。随着Kafka的版本迭代，日趋成熟。大家对它的使用也逐步从日志系统衍生到其他关键业务领域。特别是其超高吞吐量的特性，在互联网领域，使用越来越广泛，生态系统也越来的完善。同时，其设计思路也是其他消息中间件重要的设计参考。

Kafka原先的开发初衷是构建一个处理海量日志的框架，基于高吞吐量为第一原则，所以它对消息的可靠性以及消息的持久化机制考虑的并不是特别的完善。0.8版本后，陆续加入了一些复制、应答和故障转移等相关机制以后，才可以让我们在其他关键性业务中使用。

Kafka的运行架构如下图，各组件之间通过TCP协议通信：

![](http://kafka.apache.org/images/producer_consumer.png?_=5723986)

## Topic：

主题，或者说是一类消息。类似于RabbitMQ中的queue。可以理解为一个队列。

## Broker：

一个Kafka服务称之为Broker。Kafka可以集群部署，每一个Kafka部署就是一个Broker。

## Producer & Consumer：

生产者和消费者。一般消息系统都有生产者和消费者的概念。生产者产生消息，即把消息放入Topic中，而消费者则从Topic中获取消息处理。一个生产者可以向多个Topic发送消息，一个消费者也可以同时从几个Topic接收消息。同样的，一个Topic也可以被多个消费者来接收消息。

## Partition：

分区，或者说分组。分组是Kafka提升吞吐量的一个关键设计。这样可以让消费者多线程并行接收消息。创建Topic时可指定Parition数量。一个Topic可以分为多个Partition，也可以只有一个Partition。每一个Partition是一个有序的，不可变的消息序列。每一个消息在各自的Partition中有唯一的ID。这些ID是有序的。称之为offset，offset在不同的Partition中是可以重复的，但是在一个Partition中是不可能重复的。越大的offset的消息是最新的。Kafka只保证在每个Partition中的消息是有序的，就会带来一个问题，即如果一个Consumer在不同的Partition中获取消息，那么消息的顺序也许是和Producer发送到Kafka中的消息的顺序是不一致的。

![](http://kafka.apache.org/images/log_anatomy.png?_=5723986)

如果是多Partition，生产者在把消息放到Topic中时，可以决定放到哪一个Patition。这个可以使用简单的轮训方法，也可以使用一些Hash算法。

一个Topic的多个Partition可以分布式部署在不同的Server上，一个Kafka集群。配置项为：num.partitions，默认是1。每一个Partition也可以在Broker上复制多分，用来做容错。