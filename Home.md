Welcome to the lcp wiki!

当前master的roadmap:lcp-core,lcp-framework，passport改造：lcp-core <- lcp-framework <- lcp-user-rpc(http,dubbo) <- lcp-passport。

roadmap-point:

1.userId生成机制:算法(mysql-table-pk-autoinc)->无规则不重复正整数.

2.分库分表:jade->mybatis，以及增加@Trans，路由。同时考虑tddl。

3.增加dubboRPC，httpRPC(thrift暂缓)。

4.user异步优化：newUser异步化可选择; user-fields的更新的redis延迟异步更新。

# (1).tag-v0.1-test:

主要完成类似spring的module式分离，依然保留zk存config，和只有http的通信方式。