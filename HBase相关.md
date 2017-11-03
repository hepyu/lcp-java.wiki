# (1).hbase结构：

## 其中HMaster节点用于：

管理HRegionServer，实现其负载均衡。

管理和分配HRegion，比如在HRegion split时分配新的HRegion；在HRegionServer退出时迁移其内的HRegion到其他HRegionServer上。

实现DDL操作（Data Definition Language，namespace和table的增删改，column familiy的增删改等）。

管理namespace和table的元数据（实际存储在HDFS上）。

权限控制（ACL）。

## HRegionServer节点用于：

存放和管理本地HRegion。

读写HDFS，管理Table中的数据。

Client直接通过HRegionServer读写数据（从HMaster中获取元数据，找到RowKey所在的HRegion/HRegionServer后）。

## ZooKeeper集群是协调系统，用于：

存放整个 HBase集群的元数据以及集群的状态信息。

实现HMaster主从节点的failover。

## hbase client:

HBase Client通过RPC方式和HMaster、HRegionServer通信；一个HRegionServer可以存放1000个HRegion；底层Table数据存储于HDFS中，而HRegion所处理的数据尽量和数据所在的DataNode在一起，实现数据的本地化；数据本地化并不是总能实现，比如在HRegion移动(如因Split)时，需要等下一次Compact才能继续回到本地化。

# hbase使用：

## 需要配置zk：

fileservice.hbase.zookeeper.quorum = ip1,ip2,ip3

fileservice.hbase.zookeeper.property.clientPort = 2181

fileservice.hbase.zookeeper.znode.parent = /hbase-unsecure

# hbase在zk上的节点：

[meta-region-server, backup-masters, region-in-transition, draining, table, table-lock, running, balancer, master, namespace, hbaseid, online-snapshot, replication, recovering-regions, splitWAL, rs, flush-table-proc]

# (2).hbase安装

参照：https://github.com/hepyu/lcp-java/wiki/ambari%E7%9B%B8%E5%85%B3

要启动的服务:zookeeper, HDFS:namenode,snamenode,datanode, hbase:master,region servers

# (3).hbase命令

## 进入hbase命令行：

hbase shell

## hbase导入导出数据库表：

## whoami:

查看当前用户

## 删除整行

语法：deleteall <table>, <rowkey>,  <family:column> , <timestamp>，可以不指定列名，删除整行数据

例如：删除表t1，rowk001的数据

hbase(main)> deleteall 't1','rowkey001'

deleteall 'file','05307a230e604d900a336458ddf12e2df9f1678a'

## 列出所有表

list

## 扫描表

语法：scan <table>, {COLUMNS => [ <family:column>,.... ], LIMIT => num}

另外，还可以添加STARTROW、TIMERANGE和FITLER等高级功能

例如：扫描表t1的前5条数据

scan 'shortvideo',{LIMIT=>1}

## 创建表

语法：create <table>, {NAME => <family>, VERSIONS => <VERSIONS>}

例如：创建表t1，有两个family name：f1，f2，且版本数均为2

hbase(main)> create 't1',{NAME => 'f1', VERSIONS => 2},{NAME => 'f2', VERSIONS => 2}

create 'friend',{NAME => 'bs', VERSIONS => 1}

create 'usermessage10x',{NAME => 'bs', VERSIONS => 1}

## 删除表

分两步：首先disable，然后drop

例如：删除表t1

hbase(main)> disable 't1'

hbase(main)> drop 't1'

## 查看表的结构

语法：describe <table>

例如：查看表t1的结构

hbase(main)> describe 't1'

## 查询表t1，rowke002中的f1下的所有列值

get 'userinfo','rowkey001'

## clear table:

truncate  't1'

## 获取表描述

describe 'comment'