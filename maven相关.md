# (1).vi /etc/profile

MAVEN_HOME=/usr/local/apache-maven-3.5.0

export MAVEN_HOME

export PATH=${PATH}:${MAVEN_HOME}/bin

# (2).

soruce /etc/profile

mvn -v 验证

# (3).常用命令

mvn clean package -PprofileId

mvn -Dmaven.test.skip=true package source:jar javadoc:jar deploy -DaltDeploymentRepository=nexus-deploy::default::http://nexus.xx.xx:8081/nexus/content/repositories/snapshots

mvn -Dmaven.test.skip=true package source:jar deploy -DaltDeploymentRepository=nexus-deploy::default::http://nexus.xx.xx:8081/nexus/content/repositories/snapshots

mvn eclipse:eclipse -Pgudong-all -U

mvn versions:set -DnewVersion=xxx

# (4).Alternatively, if you host your own repository you can deploy the file there:
    
mvn deploy:deploy-file -DgroupId=com.mysql -DartifactId=mysql-connector-java -Dversion=5.1.15 -Dpackaging=jar -Dfile=/path/to/file -Durl=[url] -DrepositoryId=[id]