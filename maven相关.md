# (1).vi /etc/profile

MAVEN_HOME=/usr/local/apache-maven-3.5.0

export MAVEN_HOME

export PATH=${PATH}:${MAVEN_HOME}/bin

# (2).

soruce /etc/profile

mvn -v 验证

# (3).常用命令

## 1.指定打包

mvn clean package -PprofileId

## 2.打包并推送到maven仓库

mvn -Dmaven.test.skip=true package source:jar javadoc:jar deploy -DaltDeploymentRepository=nexus-deploy::default::http://nexus.xx.xx:8081/nexus/content/repositories/snapshots

mvn -Dmaven.test.skip=true package source:jar deploy -DaltDeploymentRepository=nexus-deploy::default::http://nexus.xx.xx:8081/nexus/content/repositories/snapshots

## 3.eclipse初始化

mvn eclipse:eclipse -Pgudong-all -U

## 4.maven统一升级工程版本号

maven工程版本号更新：

升级maven工程及子模块的版本号

解决办法：先把parent project更新到指定version，然后再更新子模块，让其与父模块的版本号保持一致：

mvn versions:set -DnewVersion=1.0.1-SNAPSHOT

mvn -N versions:update-child-modules

执行后maven会将pom.xml保留一个备份：pom.xm.versionsBackup

确认升级版本无问题后，执行mvn versions:commit 确认升级，去掉备份的pom.xml.versionsBackup

# (4).Alternatively, if you host your own repository you can deploy the file there:
    
mvn deploy:deploy-file -DgroupId=com.mysql -DartifactId=mysql-connector-java -Dversion=5.1.15 -Dpackaging=jar -Dfile=/path/to/file -Durl=[url] -DrepositoryId=[id]

# (5).QA

## 1.pom.xml的version不要用变量，用常量，否则mvn install, package可能会有问题。maven的插件兼容性有问题，会有提示或error.