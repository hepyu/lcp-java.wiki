(1).vi /etc/profile

MAVEN_HOME=/usr/local/apache-maven-3.5.0

export MAVEN_HOME

export PATH=${PATH}:${MAVEN_HOME}/bin

(2).

soruce /etc/profile

mvn -v 验证

(3).常用命令

mvn clean package -PprofileId