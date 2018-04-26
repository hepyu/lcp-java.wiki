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