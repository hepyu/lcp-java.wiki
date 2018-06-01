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

vim /etc/vsftpd/vsftpd.conf

加入配置项：

# 禁止匿名登录

anonymous_enable=NO

anon_upload_enable=YES

anon_other_write_enable=YES

# # 启用本地用户

local_enable=YES

# # 虚拟用户使用本地用户权限

virtual_use_local_privs=YES

# # 可写

write_enable=YES

# # PAM配置

pam_service_name=vsftpd

# # 启用虚拟用户

guest_enable=YES

# # 用户后缀: 配合下面local_root使用，将会用登录的用户名替换掉$USER

#user_sub_token=$USER

# # 根目录

local_root=/data/aa/bb  #程序里的访问ftp的根

# # 启用chroot，登录后会被定位到指定根目录

chroot_local_user=YES

# # 将所有的用户和组显示为ftp

hide_ids=YES

ftpd_banner=Welcome NO27 FTP service

xferlog_enable=YES

xferlog_std_format=YES

xferlog_file=/var/log/xfer.log

dual_log_enable=YES

vsftpd_log_file=/var/log/vsftpd.log   #dual_log_enable和vsftpd_log_file开启vsftpd.log

local_umask=022    #开启文件权限，先不要开

6.建立虚拟用户文件

#mkdir /etc/vsftpd/vconf/

#touch /etc/vsftpd/vconf/vir_user

7.建立虚拟用户

#vim /etc/vsftpd/vconf/vir_user

virtualuser           //用户名

12345678           //密码

8.生成数据库：

#db_load -T -t hash -f /etc/vsftpd/vconf/vir_user /etc/vsftpd/vconf/vir_user.db

9.设置数据库文件的访问权限

#chmod 600 /etc/vsftpd/vconf/vir_user.db

#chmod 600 /etc/vsftpd/vconf/vir_user

10.修改/etc/pam.d/vsftpd内容

echo "auth required pam_userdb.so db=/etc/vsftpd/vconf/vir_user" &gt; /etc/pam.d/vsftpd

echo "account required pam_userdb.so db=/etc/vsftpd/vconf/vir_user" &gt;&gt; /etc/pam.d/vsftpd

11.创建用户的配置文件



参考：
https://www.cnblogs.com/mikeguan/p/7118229.html