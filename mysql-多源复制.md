注意：

多源复制必须使用5.7及以上才支持，低版本不支持。


# (2)mysql相关命令：

1.去掉slave：

stop slave for channel 'xx';

reset slave all;

show slave status\G 可以看到已经去掉所有多源。