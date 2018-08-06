# (1).系统命令

## 1.查看操作系统版本

lsb_release -a

redhat基础上的具体版本，如centos等。

## 2.nc

dist: nc -l 30976 > xxx

source: nc host 30976 < xxx

## 3.安装locate包

yum -y install mlocate

updatedb

locate filename

## 4.上传：
rz -be   防止文件过大上不去

## 5.查询本机外网地址

curl ifconfig.me

## 6.按照行数查询日志

sed -n '588367,588400p' xx.log

## 7.find

find . -type f ! -name '.*'| xargs grep "xxx"

## 8.查看端口是否通

ssh -v -p3306 10.102.0.27

## 9.vi后字符串替换

:s/str1/str2/ 替换当前行第一个str1为str2

:s/str1/str2/g 替换当前行所有str1为str2

:n,$s/str1/str2/ 替换第 n 行开始到最后一行中每一行的第一个str1为str2

:n,$s/str1/str2/g 替换第 n 行开始到最后一行中每一行所有str1为str2

（n 为数字，若 n 为 .，表示从当前行开始到最后一行）

:%s/str1/str2/（等同于 :g/str1/s//str2/） 替换每一行的第一个str1为str2

:%s/str1/str2/g（等同于 :g/str1/s//str2/g） 替换每一行中所有str1为str2

2. 可以使用 # 作为分隔符，此时中间出现的 / 不会作为分隔符

:s#str1/#str2/# 替换当前行第一个str1/ 为str2/

:%s+/str11/str12/+/str21/str22+ （使用+ 来 替换 / ）： /str11/str12/替换成/str21/str22/

## 10.mkdir

一次建立多个文件夹：mkdir {binlog,data,redolog,relaylog,tmp,undolog}

## 11.修改文件归属用户组和用户

chown -R groupname.username dir

## 12.按照内存占用进行进程排序

ps auxw --sort=rss

## 13.开放端口

iptables -A INPUT -ptcp --dport 25672 -j ACCEPT

## 14.递归当前目录搜索指定字符串并且替换

grep -Ilr 3306 ./ | xargs -n1 -- sed -i 's/root:password/real_user:real_password/g'

特殊字符需要\转义

grep -Ilr 3306 ./ | xargs -n1 -- sed -i 's/\?/\?allowNativePasswords=true\&/g'