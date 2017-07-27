# hbase使用：

需要配置zk：

fileservice.hbase.zookeeper.quorum = ip1,ip2,ip3

fileservice.hbase.zookeeper.property.clientPort = 2181

fileservice.hbase.zookeeper.znode.parent = /hbase-unsecure

# hbase在zk上的节点：

[meta-region-server, backup-masters, region-in-transition, draining, table, table-lock, running, balancer, master, namespace, hbaseid, online-snapshot, replication, recovering-regions, splitWAL, rs, flush-table-proc]