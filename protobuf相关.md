# (1).安装:

protobuf相关版本下载:https://github.com/google/protobuf/releases

tar -zxvf protobuf-3.1.0.tar.gz -C /usr/local/

cd protobuf-3.1.0/

如果使用的不是源码，而是release版本 (已经包含gmock和configure脚本)，可以略过这一步

./autogen.sh

指定安装路径

./configure --prefix=/usr/local/protobuf

编译

make

测试，这一步很耗时间

make check

make install

refresh shared library cache.

ldconfig

# (2).protobuf命令行

查看版本:protoc --version,显示:libprotoc 3.0.0

protoc -I=proto的输入目录 --java_out=java类输出目录 proto的输入目录包括包括proto文件