我使用的安装方式(mysql8)：https://github.com/hepyu/tech-docs/blob/master/mysql/mysql8%E5%AE%89%E8%A3%85%E6%89%8B%E5%86%8C.docx

吐槽一下，mysql的sql规范真特么多变。

centos6的mysql5.7.rpm
wget dev.mysql.com/get/mysql-community-release-el6-5.noarch.rpm

手动安装指定版本参照：
https://www.cnblogs.com/jimboi/p/6405560.html（靠谱）

https://dev.mysql.com/doc/mysql-yum-repo-quick-guide/en/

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

Disabling symbolic-links is recommended to prevent assorted security risks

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

##1.mysqld_multi方式：

[mysqld_multi]

mysqld=/usr/local/mysql/bin/mysqld_safe

mysqladmin = /usr/local/mysql/bin/mysqladmin

[mysqld3306]

port            = 3306

socket          = /tmp/mysql-3306.sock

basedir=/usr/local/mysql

datadir = /usr/local/mysql/var

skip-external-locking

max_connections = 1000

key_buffer_size = 16M

max_allowed_packet = 1M

table_open_cache = 64

sort_buffer_size = 512K

net_buffer_length = 8K

read_buffer_size = 256K

read_rnd_buffer_size = 512K

myisam_sort_buffer_size = 8M

log-bin=mysql-bin

binlog_format=mixed

server-id       = 3306

innodb_data_home_dir = /usr/local/mysql/var

innodb_data_file_path = ibdata1:10M:autoextend

innodb_log_group_home_dir = /usr/local/mysql/var

innodb_buffer_pool_size = 16M

innodb_additional_mem_pool_size = 2M

innodb_log_file_size = 5M

innodb_log_buffer_size = 8M

innodb_flush_log_at_trx_commit = 1

innodb_lock_wait_timeout = 50


[mysqld3307]

port            = 3307

socket          = /tmp/mysql-3307.sock

basedir=/usr/local/mysql

datadir = /data/apps/mysql3307/data

skip-external-locking

max_connections = 1000

key_buffer_size = 16M

max_allowed_packet = 1M

table_open_cache = 64

sort_buffer_size = 512K

net_buffer_length = 8K

read_buffer_size = 256K

read_rnd_buffer_size = 512K

myisam_sort_buffer_size = 8M

log-bin=mysql-bin

binlog_format=mixed

server-id       = 3307

innodb_data_home_dir = /data/apps/mysql3307/data

innodb_data_file_path = ibdata1:10M:autoextend

innodb_log_group_home_dir = /data/apps/mysql3307/data

innodb_buffer_pool_size = 16M

innodb_additional_mem_pool_size = 2M

innodb_log_file_size = 5M

innodb_log_buffer_size = 8M

innodb_flush_log_at_trx_commit = 1

innodb_lock_wait_timeout = 50

[mysqldump]

quick

max_allowed_packet = 16M

[mysql]

no-auto-rehash

[myisamchk]

key_buffer_size = 20M

sort_buffer_size = 20M

read_buffer = 2M

write_buffer = 2M

[mysqlhotcopy]

interactive-timeout

expire_logs_days = 10


##2.常见错误：

###2.1.1.FATAL ERROR: Tried to use mysqladmin in group [mysqld1],
but no mysqladmin binary was found.Please add "mysqladmin=..."
in group [mysqld_multi], or in group [mysqld1].

解决办法：

echo 'export PATH=$PATH:/usr/local/mysql/bin' >>  /etc/profile 

source /etc/profile

#(3).master-slave配置：

##1.配置master

接下来对master进行配置，包括打开二进制日志，指定唯一的servr ID。例如，在配置文件加入如下值：

server-id=3306

log-bin=mysql-bin

server-id：3306   为主服务器A的ID值

log-bin：二进制变更日值

重启master，运行SHOW MASTER STATUS，输出如下：

mysql> show master status;

+------------------+----------+--------------+------------------+

| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB |

+------------------+----------+--------------+------------------+

| mysql-bin.000008 |      192 |              |                  |

+------------------+----------+--------------+------------------+

1 row in set (0.00 sec)

##2.配置slave：

###2.1.Slave的配置与master类似，你同样需要重启slave的MySQL。如下：

log_bin           = mysql-bin

server_id         = 2

relay_log         = mysql-relay-bin

log_slave_updates = 1

read_only         = 1

server_id是必须的，而且唯一。slave没有必要开启二进制日志，但是在一些情况下，必须设置，例如，如果slave为其它slave的master，必须设置bin_log。在这里，我们开启了二进制日志，而且显示的命名(默认名称为hostname，但是，如果hostname改变则会出现问题)。

relay_log配置中继日志，log_slave_updates表示slave将复制事件写进自己的二进制日志(后面会看到它的用处)。

有些人开启了slave的二进制日志，却没有设置log_slave_updates，然后查看slave的数据是否改变，这是一种错误的配置。所以，尽量使用read_only，它防止改变数据(除了特殊的线程)。但是，read_only并是很实用，特别是那些需要在slave上创建表的应用。

###2.启动slave：

接下来就是让slave连接master，并开始重做master二进制日志中的事件。你不应该用配置文件进行该操作，而应该使用CHANGE MASTER TO语句，该语句可以完全取代对配置文件的修改，而且它可以为slave指定不同的master，而不需要停止服务器。如下：

mysql> CHANGE MASTER TO MASTER_HOST='10.51.60.209',
    -> MASTER_USER='root',
    -> MASTER_PASSWORD='111111',
    -> MASTER_LOG_FILE='mysql-bin.000001',
    -> MASTER_LOG_POS=0;

为了开始复制，你可以运行：

mysql> START SLAVE;

运行SHOW SLAVE STATUS查看输出结果。

#(other).other:

##1.mysql登录方式：

mysql -uuser -hhost -Pport  -ppassword

mysql --socket=/tmp/mysql-3307.sock -p

##2.使用mysqld_multi start  启动了多个mysql实例，但是mysqld_multi stop 却不能停止，为啥呢？因为你还没有授权呢。

/usr/local/mysql/bin/mysqld_multi stop  

但是默认是停不掉的，需要我们做一个授权

grant shutdown on *.* to 'username'@'localhost' identified by 'password'

另外还需要在my.cnf配置文件中加上：

[mysqld_multi]

mysqld = /usr/local/mysql/bin/mysqld_safe

mysqladmin = /usr/local/mysql/bin/mysqladmin

user = username

password = password

#3.如果slave还在处理同步Log,此时用mysqld_mutli stop是杀不了slave的，必须等处理完后才能stop成功。

# (2).mysql相关命令：

## 导出数据：

SELECT * FROM T INTO OUTFILE  '/data/mysqldb/mysql1/data.txt';

## 创建用户并赋权:

CREATE USER bigdata@127.0.0.1 IDENTIFIED BY 'TpXjZYPV';

GRANT SELECT ON mcp.location_coordinate TO 'bigdata'@'127.0.0.1';

flush privileges;

# mysql启动操作

systemctl restart|start|stop mysqld

# (3).在Linux中有时安装MySQL会出现没有root用户的状况，或者说root账户被从mysql.user表中误删除，这样就导致很多权限无法控制。解决办法是重新创建root用户，并授予所有权限，具体方法如下：

1. 修改/etc/my.conf文件，添加skip-grant-tables

[mysqld]

datadir=/var/lib/mysql

socket=/var/lib/mysql/mysql.sock

user=mysql

  Disabling symbolic-links is recommended to prevent assorted security risks

symbolic-links=0

skip-grant-tables

[mysqld_safe]

log-error=/var/log/mysqld.log

pid-file=/var/run/mysqld/mysqld.pid

2. 重启mysql服务

/etc/init.d/mysqld restart

3. 使用下列命令登陆mysql，无需密码

mysql

4. 登陆后，重新添加root用户

use mysql;

insert into user set user='root',ssl_cipher='',x509_issuer='',x509_subject='';
update user set Host='localhost',select_priv='y', insert_priv='y',update_priv='y', Alter_priv='y',delete_priv='y',create_priv='y',drop_priv='y',reload_priv='y',shutdown_priv='y',Process_priv='y',file_priv='y',grant_priv='y',References_priv='y',index_priv='y',create_user_priv='y',show_db_priv='y',super_priv='y',create_tmp_table_priv='y',Lock_tables_priv='y',execute_priv='y',repl_slave_priv='y',repl_client_priv='y',create_view_priv='y',show_view_priv='y',create_routine_priv='y',alter_routine_priv='y',create_user_priv='y' where user='root';

先退出：quit;

5. 使用下列命令重新登陆， 设置root的密码

mysql -u root

update mysql.user set password=password('yourrootpasswd') where user='root';

update user set host = '%' where user = 'root'; #设置远程机器可访问mysql，如果不需要可不是设置

flush privileges;

quit;

6. 修改/etc/my.conf文件，将skip-grant-tables去掉，然后重启mysql

/etc/init.d/mysqld restart

7. 正常则一切OK

# (4).常用sql语句

4.1.查询某个数据库的table数量.

SELECT count(TABLE_NAME) FROM information_schema.TABLES WHERE TABLE_SCHEMA='databaseName';

4.2.查看binlog位置：

show variables like 'log_%';

4.3.查看mysql的默认启动配置文件：

mysqld --verbose --help |grep -A 1 'Default options'

Default options are read from the following files in the given order:

/etc/my.cnf /etc/mysql/my.cnf /usr/local/mysql/etc/my.cnf ~/.my.cnf 

4.4.查看mysql的server_id：

show variables like 'server_id'; 

# (5).yum安装最新mysql方式:

1、配置YUM源

在MySQL官网中下载YUM源rpm安装包：http://dev.mysql.com/downloads/repo/yum/ 


下载mysql源安装包

shell> wget http://dev.mysql.com/get/mysql57-community-release-el7-8.noarch.rpm

安装mysql源

shell> yum localinstall mysql57-community-release-el7-8.noarch.rpm

检查mysql源是否安装成功

shell> yum repolist enabled | grep "mysql.*-community.*"

2、安装MySQL

shell> yum install mysql-community-server

3、启动MySQL服务

shell> systemctl start mysqld

查看MySQL的启动状态

shell> systemctl status mysqld

● mysqld.service - MySQL Server

   Loaded: loaded (/usr/lib/systemd/system/mysqld.service; disabled; vendor preset: disabled)

   Active: active (running) since 五 2016-06-24 04:37:37 CST; 35min ago

 Main PID: 2888 (mysqld)

   CGroup: /system.slice/mysqld.service

           └─2888 /usr/sbin/mysqld --daemonize --pid-file=/var/run/mysqld/mysqld.pid

6月 24 04:37:36 localhost.localdomain systemd[1]: Starting MySQL Server...

6月 24 04:37:37 localhost.localdomain systemd[1]: Started MySQL Server.

4、开机启动

shell> systemctl enable mysqld

shell> systemctl daemon-reload

5、修改root默认密码

mysql安装完成之后，在/var/log/mysqld.log文件中给root生成了一个默认密码。通过下面的方式找到root默认密码，然后登录mysql进行修改：

shell> grep 'temporary password' /var/log/mysqld.log


shell> mysql -uroot -p

mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY 'MyNewPass4!'; 

或者

mysql> set password for 'root'@'localhost'=password('MyNewPass4!'); 

注意：mysql5.7默认安装了密码安全检查插件（validate_password），默认密码检查策略要求密码必须包含：大小写字母、数字和特殊符号，并且长度不能少于8位。否则会提示ERROR 1819 (HY000): Your password does not satisfy the current policy requirements错误，如下图所示： 


通过msyql环境变量可以查看密码策略的相关信息：

mysql> show variables like '%password%';


validate_password_policy：密码策略，默认为MEDIUM策略  validate_password_dictionary_file：密码策略文件，策略为STRONG才需要  

validate_password_length：密码最少长度  validate_password_mixed_case_count：大小写字符长度，至少1个  

validate_password_number_count ：数字至少1个  validate_password_special_char_count：特殊字符至少1个  上述参数是默认策略MEDIUM的密码检查规则。

共有以下几种密码策略：

策略	检查规则

0 or LOW	Length

1 or MEDIUM	Length; numeric, lowercase/uppercase, and special characters

2 or STRONG	Length; numeric, lowercase/uppercase, and special characters; dictionary file

MySQL官网密码策略详细说明：http://dev.mysql.com/doc/refman/5.7/en/validate-password-options-variables.html#sysvar_validate_password_policy

修改密码策略

在/etc/my.cnf文件添加validate_password_policy配置，指定密码策略

选择0（LOW），1（MEDIUM），2（STRONG）其中一种，选择2需要提供密码字典文件

validate_password_policy=0

如果不需要密码策略，添加my.cnf文件中添加如下配置禁用即可：

validate_password = off

重新启动mysql服务使配置生效：

systemctl restart mysqld

6、添加远程登录用户

默认只允许root帐户在本地登录，如果要在其它机器上连接mysql，必须修改root允许远程连接，或者添加一个允许远程连接的帐户，为了安全起见，我添加一个新的帐户：

mysql> GRANT ALL PRIVILEGES ON *.* TO 'yangxin'@'%' IDENTIFIED BY 'Yangxin0917!' WITH GRANT OPTION;

7、配置默认编码为utf8

修改/etc/my.cnf配置文件，在[mysqld]下添加编码配置，如下所示：

[mysqld]

character_set_server=utf8

init_connect='SET NAMES utf8'

重新启动mysql服务，查看数据库默认编码如下所示：

如果出现如下类似问题：到http://rpm.pbone.net/index.php3去找对应文件下载安装

Error: Package: 2:postfix-2.6.6-8.el6.x86_64 (@base)
           Requires: libmysqlclient.so.16(libmysqlclient_16)(64bit)