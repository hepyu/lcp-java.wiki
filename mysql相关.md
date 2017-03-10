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

采用独立配置文件方式。

假设该服务器上有一原有mysql实例，其basedir为/usr/local/mysql, 其数据目录为/usr/local/mysql/data,配置文件为/etc/my.cnf

mkdir /opt/mysql3308

cp –rfp /usr/local/mysql/data/* /opt/mysql3308/data

假设这个新建的实例其数据目录放在/opt/mysql3308/data

因测试原因，将原有mysql一实例的mysql数据库拷贝到/opt/mysql3308下，这样此新增实例就不需要运行mysql_install_db这一步了。

chown –R mysql:mysql /opt/mysql3308/data

或者：

usr/local/mysql/scripts/mysql_install_db--user=mysql --basedir=/usr/local/mysql --datadir=/opt/mysql3308/data

启动命令：

**/bin/sh /usr/local/mysql/bin/mysqld_safe --datadir=/data/apps/mysql3307/data --pid-file=/data/apps/mysql3307/mysql3307.pid --defaults-file=/data/apps/mysql3307/my-3307.cnf --port=3308 &**