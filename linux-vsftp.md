# (1).安装

1.yum install vsftpd pam* db4*－y

使用命令将vsftp配置为系统服务

chkconfig --level 35 vsftpd on

2.配置vsftpd服务的宿主

#useradd vsftpdadmin -s /sbin/nologin

这个vsftpdadmin只是用来替换root的，并不需要登录。PS:一般系统自带一个ftp用户。

3.建立ftp虚拟宿主帐户

#useradd ftpuser -s /sbin/nologin

4.配置vsftpd.conf












参考：
https://www.cnblogs.com/mikeguan/p/7118229.html