# (1).安装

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

 candidates="

 /data/apps/jdk1.8.0_121/bin/java

 /etc/alternatives/java

 ...
 "

 访问地址：

 http://localhost:8080/

 admin用户初始密码位置：

 cat /var/lib/jenkins/secrets/initialAdminPassword 

#  (2).其他设置：
  
 在系统管理的“Global Tool Configuration”中设置maven和jdk。


# (3).jenkins plugin

 Folders Plugin 

 OWASP Markup Formatter Plugin 

 build timeout plugin 

 Credentials Binding Plugin 

 Timestamper Workspace Cleanup Plugin 

 Ant Plugin 

 Gradle Plugin 

 Pipeline GitHub 

 Branch Source Plugin 

 Pipeline: GitHub Groovy Libraries 

 Pipeline: Stage View Plugin 

 Git plugin 

 Subversion Plug-in 

 SSH Slaves plugin 

 Matrix Authorization Strategy Plugin 

 PAM Authentication plugin 

 LDAP Plugin 

 Email Extension Plugin 

 Mailer Plugin