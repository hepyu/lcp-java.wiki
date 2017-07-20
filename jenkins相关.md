(1).安装

 官网下载包：https://jenkins.io/download/

 rpm -ivh jenkins.rpm

 自动安装完成之后： 

 /usr/lib/jenkins/jenkins.war    WAR包 

 /etc/sysconfig/jenkins       配置文件

 /var/lib/jenkins/        默认的JENKINS_HOME目录

 /var/log/jenkins/jenkins.log    Jenkins日志文件
 
 安装完成之后启动jenkins

 启动命令：

 sudo service jenkins start

 在jenkins配置文件中配置java路径，最新jenkins需要jdk8。

 需要“vi /etc/init.d/jenkins”，把java路径加上，如下：

 复制代码

 # Search usable Java. We do this because various reports indicated

 # that /usr/bin/java may not always point to Java >= 1.6

 # see http://www.nabble.com/guinea-pigs-wanted-----Hudson-RPM-for-RedHat-Linux-td25673707.html

 candidates="

 /data/apps/jdk1.8.0_121/bin/java

 /etc/alternatives/java

 ...
 "