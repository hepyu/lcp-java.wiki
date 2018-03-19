参考文章：

1.http://www.cnblogs.com/lww930/p/5715401.html

# (1).redis单节点安装&配置

## 1.setup
Download, extract and compile Redis with:

$ wget http://download.redis.io/releases/redis-3.2.6.tar.gz

$ tar xzf redis-3.2.6.tar.gz

$ cd redis-3.2.6

$ make

The binaries that are now compiled are available in the src directory. Run Redis with:

$ src/redis-server

You can interact with Redis using the built-in client:

$ src/redis-cli

redis> set foo bar

OK

redis> get foo

"bar"

## 2.redis supervisor配置：

[program:redis]

; 一个会开启多个进程的服务的例子

command=/data/apps/redis-3.2.6/src/redis-server

; 启动的进程数

numprocs=1

; 程序名，可以用变量

; 可用的变量有：group_name, host_node_name, process_num, program_name, and here (the directory of the supervisord config file).

process_name=%(program_name)s_%(process_num)02d

; 越大表示他启动的顺序越后。

priority = 999

; 是否自动随着 supervisord 启动

autostart = true

; 挂了是否自动重启

; 可用的值是：false, unexpected, or true

autorestart = true

; 程序启动后，至少保持运行状态的时间，如果少于这个值，那么认为这个程序没有启动成功

startsecs = 1

; 程序经过多少次启动失败后，才进入 FATAL 状态。

startretries = 3

user = root

redirect_stderr = true

stdout_logfile_maxbytes = 100MB

stdoiut_logfile_backups = 100

; 可以用的变量是：group_name, host_node_name, process_num, program_name, and here

stdout_logfile = /data/logs/supervisord/%(program_name)s.log

# (2).redis集群&配置

## 1.setup:

首先下载redis3.x版本，之前的不支持集群

解压安装

新建集群目录cluster

因为cluster至少要有三个节点才可运行，建六个节点，三主三从，建六个文件夹，7000-7005

将redis.conf文件复制到六个文件夹下，并修改

port 7000  //7000-7005

cluster-enabled yes   //开启集群

cluster-config-file nodes.conf  //保存节点配置，自动创建，自动更新

cluster-node-timeout 5000    //集群超时时间，节点超过这个时间没反应就断定是宕机

appendonly yes   //存储方式，aof，将写操作记录保存到日志中

启动六个节点，命令：redis-server redis.conf

查看redis情况，命令：ps -ef|grep redis

## 2.集群管理 

redis cluster的集群管理功能没有写到redis代码中，而是用redis-trib的管理脚本，redis-trib依赖ruby和rubygems以及redis的扩展，所以正式建立集群之前要把这三个装上。

yum install ruby

yum install rubygems

gem install redis

 

环境安装完，就可以继续了

./redis-trib.rb  create --replicas 1 127.0.0.1:7000 127.0.0.1:7001 127.0.0.1:7002 127.0.0.1:7003 127.0.0.1:7004 127.0.0.1:7005

注1：但是如果配置了密码，需要修改 vim /usr/lib/ruby/gems/1.8/gems/redis-3.3.0/lib/redis/client.rb,然后修改passord。

注2：这里的127.0.0.1是redis使用者访问的ip，所以这个配置只能在本机使用。别的机器想访问，需要把127.0.0.1改为此机器的局域网Ip或者域名。如果想外网访问，则需要改为外网IP。

 其中--replicas 1是指每个主节点的从节点数目是1，默认前面的是主节点，这样主节点就是7000-7002，从节点就是7003-7004。

可以查看集群状态，命令 ./redis-trib.rb check 127.0.0.1:7000  //这里可以是集群中的任意一个端口

## 3.常用命令：

### 1>.接下来就是连接集群了

./redis-cli -h localhost -c -p 7001 登录cluster集群中的7001实例。redis-cli是默认客户端工具，-c是连接集群

### 2>.检查此实例状态

./redis-trib.rb check localhost:7001   redis-trib.rb在redis安装源码路径下的src中。

### 3>.redis认证登陆

auth password

### 4>.列出当前的活跃频道 例如PUBSUB CHANNELS

pubsub channels