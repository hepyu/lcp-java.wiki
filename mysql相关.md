# (1).mysql安装：

采用yum install简单安装方式。

##1.安装：

yum install mysql

yum install mysql-server

yum install mysql-devel

##2.修改/etc/my.conf为如下文件内容：

my.cnf

[mysqld]

datadir=/data1/mysql/data

socket=/data1/mysql/mysql.sock

user=root  （我使用的是root）

 # Disabling symbolic-links is recommended to prevent assorted security risks

symbolic-links=0

default-character-set = utf8

[mysqld_safe]

log-error=/data1/mysql/log/mysqld.log

pid-file=/data1/mysql/mysqld.pid

[mysql]

default-character-set = utf8

##3.建立用户和组：

groupadd mysql

useradd  -g  mysql  mysql

useradd: cannot open /etc/passwd  解决方式：chattr -i /etc/passwd

##4.chkconfig配置：

chkconfig mysqld on　← 设置MySQL服务随系统启动自启动

chkconfig --list mysqld　← 确认MySQL自启动

/etc/rc.d/init.d/mysqld start　 ← 启动MySQL服务

##5.service mysqld status确认是否启动。

#(2).部署多个Mysql实例：

1.mysqld_multi方式：

[client]  

port=3306  

socket=/tmp/mysql.sock  

 

[mysqld_multi]  

mysqld = /usr/local/mysql/bin/mysqld_safe  

mysqladmin = /usr/local/mysql/bin/mysqladmin  

log = /data/mysql/mysqld_multi.log  

 

[mysqld]  

user=mysql  

basedir = /usr/local/mysql  

sql_mode=NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES  

 

[mysqld3306]  

mysqld=mysqld  

mysqladmin=mysqladmin  

datadir=/data/mysql/mysql_3306/data  

port=3306  

server_id=3306  

socket=/tmp/mysql_3306.sock  

log-output=file  

slow_query_log = 1  

long_query_time = 1  

slow_query_log_file = /data/mysql/mysql_3306/log/slow.log  

log-error = /data/mysql/mysql_3306/log/error.log  

binlog_format = mixed  

log-bin = /data/mysql/mysql_3306/log/mysql3306_bin  

   

[mysqld3307]  

mysqld=mysqld  

mysqladmin=mysqladmin  

datadir=/data/mysql/mysql_3307/data  

port=3307  

server_id=3307  

socket=/tmp/mysql_3307.sock  

log-output=file  

slow_query_log = 1  

long_query_time = 1  

slow_query_log_file = /data/mysql/mysql_3307/log/slow.log  

log-error = /data/mysql/mysql_3307/log/error.log  

binlog_format = mixed  

log-bin = /data/mysql/mysql_3307/log/mysql3307_bin

2.常见错误：

2.1.1.FATAL ERROR: Tried to use mysqladmin in group [mysqld1],
but no mysqladmin binary was found.Please add "mysqladmin=..."
in group [mysqld_multi], or in group [mysqld1].

解决办法：

echo 'export PATH=$PATH:/usr/local/mysql/bin' >>  /etc/profile 

source /etc/profile