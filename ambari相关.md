# (1).ambari安装

参考官方：

https://cwiki.apache.org/confluence/display/AMBARI/Installation+Guide+for+Ambari+2.5.1

https://docs.hortonworks.com/HDPDocuments/Ambari-2.5.1.0/bk_ambari-installation/content/ambari_repositories.html

## Step 1: Download and build Ambari 2.5.1 source

Go to http://www.apache.org/dyn/closer.cgi/ambari/ambari-2.5.1  and find the suggested mirror for download. The process to verify the download is described is at http://www.apache.org/dyn/closer.cgi#verify

wget http://www.apache.org/dist/ambari/ambari-2.5.1/apache-ambari-2.5.1-src.tar.gz (use the suggested mirror from above)

tar xfvz apache-ambari-2.5.1-src.tar.gz

cd apache-ambari-2.5.1-src

mvn versions:set -DnewVersion=2.5.1.0.0
 
pushd ambari-metrics

mvn versions:set -DnewVersion=2.5.1.0.0

popd

RHEL (CentOS 5 or 6) & SUSE (SLES 11):我们最新用的是centos7系统（测试环境），但是官方未提供CentOS7的安装命令，依然使用下边这个命令，应该没问题，因为我们观察一下不同套件，只是包的形式不同（rpm,jdeb），而且centos5,centos6的命令一样，并且是mvn加载包，可以很大程度上说明没有问题。

mvn -B clean install package rpm:rpm -DnewVersion=2.5.1.0.0 -DskipTests -Dpython.ver="python >= 2.6"

mvn -B clean install package rpm:rpm -DnewVersion=2.5.1.0.0 -DskipTests -Dpython.ver="python >= 2.6" -X -Drat.skip=true -U
 
Ubuntu/Debian:

mvn -B clean install package jdeb:jdeb -DnewVersion=2.5.1.0.0 -DskipTests -Dpython.ver="python >= 2.6"

## Step 2: Install Ambari Server\

Install the rpm package from ambari-server/target/rpm/ambari-server/RPMS/noarch/

[For CentOS 5 or 6]

yum install ambari-server*.rpm    #This should also pull in postgres packages as well.

或者 yum install ambari-server*

[For SLES 11]

zypper install ambari-server*.rpm    #This should also pull in postgres packages as well.

[For Ubuntu/Debian]

apt-get install ambari-server*.deb   #This should also pull in postgres packages as well.

## Step 3: Setup and Start Ambari Server

Run the setup command to configure your Ambari Server, Database, JDK, LDAP, and other options:

ambari-server setup

需要指定数据库，我选的是mysql。默认postgresql有些问题。

Follow the on-screen instructions to proceed.Once set up is done, start Ambari Server:

ambari-server start

http://127.0.0.1:8080可以访问web页面进行后续安装。默认用户名密码是:admin,admin

## Step 4: Install and Start Ambari Agent on All Hosts

Note: This step needs to be run on all hosts that will be managed by Ambari.

Copy the rpm package from ambari-agent/target/rpm/ambari-agent/RPMS/x86_64/ and run:

[For CentOS 5 or 6]

yum install ambari-agent*.rpm

[For SLES 11]

zypper install ambari-agent*.rpm

[Ubuntu/Debian]

apt-get install ambari-agent*.rpm

Edit /etc/ambari-agent/ambari.ini

...

[server]

hostname=localhost
 
...

Make sure hostname under the [server] section points to the actual Ambari Server host, rather than "localhost".
ambari-agent start

## Step 5: Deploy Cluster using Ambari Web UI

Open up a web browser and go to http://<ambari-server-host>:8080.

Log in with username admin and password admin and follow on-screen instructions. Secure your environment by ensuring your administrator details are changed from the default values as soon as possible.

Under Install Options page, enter the hosts to add to the cluster.  Do not supply any SSH key, and check "Perform manual registration on hosts and do not use SSH" and hit "Next".

http://58.61.39.143/#/installer/step1

# Step 6. 使用ambari安装集群

## Get started: name cluster name

## Select Version: default option

## Install Options: 

### Target Hosts:example

t03128s7.com

t03104s8.com

t0321s9.com

需要配置FQDN(全程域名):
FQDN配置参见：https://github.com/hepyu/lcp-java/wiki/%E5%9F%9F%E5%90%8D%E7%9B%B8%E5%85%B3

## Confirm Hosts:

每个节点的ntpd时钟同步服务必须启动：service ntpd status;  service ntpd start;

### ssh private key: 参考：https://github.com/hepyu/lcp-java/wiki/ssh%E7%9B%B8%E5%85%B3

各节点上不要有zookeeper进程，ambari会装。

The following umasks should be changed Umask：不同节点的umask值不一样（umask:文件默认权限），应该都设置为022.修改方式：修改/etc/profile中的umask值为022，然后source /etc/profile生效。

## Choose services:

选择要按照的大数据：zk, hbase, hdfs，mapreduce等。

## Assign masters:

指定master节点。

## Assign Slaves and Clients

指定slaves节点和client接入节点。

## 遇到问题：

### 问题1、Too many files with unapproved license

[ERROR] Failed to execute goal org.apache.rat:apache-rat-plugin:0.11:check (default) on project ambari: Too many files with unapproved license: 780 See RAT report in: /home/kylin/apache-ambari-2.4.2-src/target/rat.txt -> [Help 1]

解决办法：加上-Drat.skip=true

### 问题2.yum install ambari-server* 没有资源

For Redhat/CentOS/Oracle:

  cd /etc/yum.repos.d/

  wget <ambari-repo-url>

For SUSE:

  cd /etc/zypp/repos.d

  wget <ambari-repo-url>

For Ubuntu/Debian:

  cd /etc/apt/sources.list.d

  wget <ambari-repo-url>

(Redhat / CentOS / Oracle) 6

http://public-repo-1.hortonworks.com/ambari/centos6/2.x/updates/2.1.2/ambari.repo

(Redhat / CentOS / oracle) 7

http://public-repo-1.hortonworks.com/ambari/centos7/2.x/updates/2.1.2/ambari.repo

http://public-repo-1.hortonworks.com/ambari/centos7/2.x/updates/2.5.1.0/ambari.repo

SUSE 11

http://public-repo-1.hortonworks.com/ambari/suse11/2.x/updates/2.1.2/ambari.repo

Ubuntu 12	http://public-repo-1.hortonworks.com/ambari/ubuntu12/2.x/updates/2.1.2/ambari.list 

Ubuntu 14	http://public-repo-1.hortonworks.com/ambari/ubuntu14/2.x/updates/2.1.2/ambari.list

Debian 7	http://public-repo-1.hortonworks.com/ambari/debian7/2.x/updates/2.1.2/ambari.list

### 问题3：Before starting Ambari Server, you must copy the MySQL JDBC driver JAR file to /usr/share/java and set property "server.jdbc.driver.path=[path/to/custom_jdbc_driver]" in ambari.properties.

/etc/ambari-server/conf/ambari.properties文件中增加此配置。

我用的是mysql数据库，所以需要按照提示去做。

Before starting Ambari Server, you must run the following DDL against the database to create the schema: /var/lib/ambari-server/resources/Ambari-DDL-MySQL-CREATE.sql

### 问题4：Unable to run the custom hook script ['/usr/bin/python', '/var/lib/ambari-agent/cache/stacks/HDP/2.0.6/hooks/before-ANY/scripts/hook.py', 'ANY', '/var/lib/ambari-agent/data/command-300.json', '/var/lib/ambari-agent/cache/stacks/HDP/2.0.6/hooks/before-ANY', '/var/lib/ambari-agent/data/structured-out-300.json', 'INFO', '/var/lib/ambari-agent/tmp', 'PROTOCOL_TLSv1', '']

到对应机器上挨个执行python脚本，看缺什么，缺什么装什么。

打开日志会看到前边有一行：can't open /etc/passwd。解决。

### 问题5：MySQLNonTransientConnectionException: No operations allowed after connection closed.

Mysql的数据库连接默认等待时限（wait_timeout）是8个小时，在该时限内如果没有使用该Connection（超过了这个时限），Connection就会被关闭。虽然该Connection已经被关闭，但Connection不为空。第一次调用时没有问题的，如果长时间没有使用该Connection，Connection会被Mysql关闭（但不为null）。此时调用该Connection时就会抛出异常com.mysql.jdbc.exceptions.MySQLNonTransientConnectionException: No operations allowed after connection closed.Connection was implicitly closed by the driver.

如果一个程序中使用一个共同的static的Connection时，这种问题就很容易出现。

查看Mysql的默认wait_timeout值（以下是我的Mysql中的配置）

show variables like '%timeout%';

+----------------------------+-------+

| Variable_name              | Value |

+----------------------------+-------+

| connect_timeout            | 10    |

| delayed_insert_timeout     | 300   |

| innodb_lock_wait_timeout   | 50    |

| innodb_rollback_on_timeout | OFF   |

| interactive_timeout        | 6000  |

| net_read_timeout           | 30    |

| net_write_timeout          | 60    |

| slave_net_timeout          | 3600  |

| table_lock_wait_timeout    | 50    |

| wait_timeout               | 6000  |

+----------------------------+-------+

wait_timeout的值是6000秒。

解决方法：

1.修改Mysql的配置文件，添加一个属性，一旦Connection被自动关闭，便进行自动重连

2.在程序中进行判断，如hemowolf的方式。

3.使用更高级的数据库连接的jar，老的都会有这种问题。

4.不直接使用jdbc，改用Spring中的jdbcTemplate。

### 问题6：Properties file doesn't contain namenode.sink.timeline.collector.hosts

这个问题真特么坑，在ambari的web界面启动namenode，会发现有可能卡到这里，但是去网上查这个问题查不到，应该到启动operations里去看具体的启动日志：

Retrying after 10 seconds. Reason: Execution of '/usr/hdp/current/hadoop-hdfs-namenode/bin/hdfs dfsadmin -fs hdfs://t03104s8.com:8020 -safemode get | grep 'Safe mode is OFF'' returned 1. 

应该是safe mode 是off才行，on的话无法继续。

具体解决：参考http://blog.163.com/cho_ku2000/blog/static/913118220136402757175/

搭了一个hadoop集群环境，近期总是出现读写文件错误的情况，查看name node的日志显示 （Safe mode is ON）

Safe mode is ON. The ratio of reported blocks 0.2000 has not reached the threshold 0.9990. Safe mode will be turned off automatically.

再往上翻

org.apache.hadoop.hdfs.server.namenode.SafeModeException: Cannot delete /home/hadoop/tmp/mapred/system. Name node is in safe mode.

google 解决方案有三种

1）执行命令：bin/hadoop dfsadmin -safemode leave

dfsadmin -safemode value 参数value的说明如下：

enter - 进入安全模式

leave - 强制NameNode离开安全模式

get -  返回安全模式是否开启的信息

wait - 等待安全模式结束。

2）重新格式化文件系统 =。=

3）bin/hadoop fsck /

注意使用hdfs用户，或者具有超级管理员的用户，否则操作会被拒绝。

### 问题7：ERROR: org.apache.hadoop.hbase.PleaseHoldException: Master is initializing

各节点的时钟不一致：在各节点依次执行：ntpd -u t03104s8.com

### 问题8： Can't get master address from ZooKeeper; znode data == null

hadoop namenode -format

格式化namenode然后重启hbase。