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