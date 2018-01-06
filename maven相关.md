(1).vi /etc/profile

MAVEN_HOME=/usr/local/apache-maven-3.5.0

export MAVEN_HOME

export PATH=${PATH}:${MAVEN_HOME}/bin

(2).

soruce /etc/profile

mvn -v 验证

(3).常用命令

mvn clean package -PprofileId

mvn -Dmaven.test.skip=true package source:jar javadoc:jar deploy -DaltDeploymentRepository=nexus-deploy::default::http://nexus.xx.xx:8081/nexus/content/repositories/snapshots

mvn -Dmaven.test.skip=true package source:jar deploy -DaltDeploymentRepository=nexus-deploy::default::http://nexus.xx.xx:8081/nexus/content/repositories/snapshots