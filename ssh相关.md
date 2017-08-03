# (1).安装

#rpm -qa |grep ssh 检查是否装了SSH包

没有的话yum install openssh-server

#chkconfig --list sshd 检查SSHD是否在本运行级别下设置为开机启动

#chkconfig --level 2345 sshd on  如果没设置启动就设置下.

#service sshd restart  重新启动

#netstat -antp |grep sshd  看是否启动了22端口.确认下.

#iptables -nL  看看是否放行了22口.

#setup---->防火墙设置   如果没放行就设置放行.

# (2).配置SSH免密码登录

1.2、配置SSH免密码登录,以ambari安装hbase集群为例：

在三个节点（此次为49、50、51）的ambari-server节点配置SSH免密码登录，可以不需要互通，但ambari-server节点（此次为49节点）必须能免密码登录其他节点主机。

.配置ssh无密码访问

1.master运行

  ssh-keygen -t rsa，一路回车，这里会生成秘钥对

  cat ~/.ssh/id_rsa.pub>>~/.ssh/authorized_keys

2.slave运行（两个子节点）

  chmod 700 –R ~/.ssh

3.master上运行

  scp ~/.ssh/authorized_keys  root@172.19.189.50:~/.ssh/authorized_keys

  scp ~/.ssh/authorized_keys  root@172.19.189.51:~/.ssh/authorized_keys

4.测试：ssh 172.19.189.50 不用输入密码则成功

PS：很多人按照教程照做会失败，总结一下主要以下两个原因：

1) 缺少了第2步，导致master没有权限写slave的.ssh目录

2) 集群中所有机器必须使用相同的用户名（此处为root），而且要注意目录一定要相同，比如都是/home/root/.ssh，或者/root/.ssh，否则不行。坑。

# (3).ssh相关说明：

1.目录: ~/.ssh/

     一般存储  known_hosts, authorized_keys, id_rsa

     -- authorized_keys

        用来存储 client(peer) 的 的public key

     -- id_rsa

        应用 ssh-keygen -t rsa/dsa 生成的 自己的 private key

        id_rsa.pub 是 公有key.

2.目录: /etc/ssh

     ssh_config, 作为客户端使用 配置文件

     sshd_config 座位 server 使用.
 
3.debug

   sshd -d -p 118 (另外的任意port)

4.Best practice

  /etc/ssh 下面的所有文件属性, 要注意, 参考 正常的 属性. 