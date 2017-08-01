# (1).ambari安装

参考官方：https://cwiki.apache.org/confluence/display/AMBARI/Installation+Guide+for+Ambari+2.5.1

## Step 1: Download and build Ambari 2.5.1 source

Go to http://www.apache.org/dyn/closer.cgi/ambari/ambari-2.5.1  and find the suggested mirror for download. The process to verify the download is described is at http://www.apache.org/dyn/closer.cgi#verify

wget http://www.apache.org/dist/ambari/ambari-2.5.1/apache-ambari-2.5.1-src.tar.gz (use the suggested mirror from above)

tar xfvz apache-ambari-2.5.1-src.tar.gz

cd apache-ambari-2.5.1-src

mvn versions:set -DnewVersion=2.5.1.0.0
 
pushd ambari-metrics

mvn versions:set -DnewVersion=2.5.1.0.0

popd

RHEL (CentOS 5 or 6) & SUSE (SLES 11):

mvn -B clean install package rpm:rpm -DnewVersion=2.5.1.0.0 -DskipTests -Dpython.ver="python >= 2.6"

mvn -B clean install package rpm:rpm -DnewVersion=2.5.1.0.0 -DskipTests -Dpython.ver="python >= 2.6" -X -Drat.skip=true -U
 
Ubuntu/Debian:

mvn -B clean install package jdeb:jdeb -DnewVersion=2.5.1.0.0 -DskipTests -Dpython.ver="python >= 2.6"

## 遇到问题：

问题1、Too many files with unapproved license

[ERROR] Failed to execute goal org.apache.rat:apache-rat-plugin:0.11:check (default) on project ambari: Too many files with unapproved license: 780 See RAT report in: /home/kylin/apache-ambari-2.4.2-src/target/rat.txt -> [Help 1]

解决办法：加上-Drat.skip=true