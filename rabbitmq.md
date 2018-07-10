# (1).安装

## 1.rabbitmq用erlang写的：

wget http://erlang.org/download/otp_src_21.0.tar.gz

./configure --prefix=/usr/local/erlang210 --with-ssl=/usr/local/openssl/

make

make install

QA：

1.提示：configure: error: No curses library functions found

缺少ncurses安装包：yum -y install ncurses-devel


#2.rabbitmq安装：

http://www.rabbitmq.com/install-rpm.html

下载对应版本的rpm，执行：
yum install rabbitmq-server-3.6.6-1.el7.noarch.rpm


