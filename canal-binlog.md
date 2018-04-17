
().canal-server配置：

canal-server要和mysql实例在同一台机器。

1.

2.binlog过滤内容相关的配置：

canal.instance.filter.druid.ddl = true    //true:过滤ddl,ddl不要自动搞。

canal.instance.filter.query.dcl = false   //false:事务相关操作不能过滤，要捕获   涉及到事务的还需要再仔细看下。

canal.instance.filter.query.dml = false   //false:dml(insert,update,delete,select)操作不能过滤，要捕获，最关建的sql。

canal.instance.filter.query.ddl = true    //true：过滤ddl语句中的query部分，不需要，用false关闭。

canal.instance.filter.table.error = true    //是否忽略表解析异常  true为忽略。

canal.instance.filter.rows = false      //新增rows过滤，用于仅订阅除rows以外的数据   要使用默认制(false)，使用mysql-binlog的row方式。

2.canal