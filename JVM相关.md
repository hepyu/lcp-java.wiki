
(1).启动命令行

java -Dspring.profiles.active=tw06 -Dlcp.adfacade.s_ab=detailDownload_000 -Djava.awt.headless=true -Djava.net.preferIPv4Stack=true -Dlogging.level.com.xunlei.xlmc=INFO -Dlogging.level.com.bchbc.dbs.cache=INFO -Dexpression.workerId=3 -server -Xmx40g -Xms40g -XX:MaxGCPauseMillis=300 -XX:PermSize=128m -XX:MaxPermSize=256m -Xss256k -XX:+DisableExplicitGC -XX:+UseG1GC -XX:LargePageSizeInBytes=128m -verbose:gc -Xloggc:/data/logs/gc_lcp.log -XX:+PrintGCDetails -XX:+PrintGCDateStamps -jar /data/apps/lcp/lib/xunlei-lcp-1.0.0.jar

spring.profiles.active=tw06：指定properties使用的版本。一般不同环境其值不同。

lcp.adfacade.s_ab=detailDownload_000：

java.awt.headless=true：Headless模式虽然不是我们愿意见到的，但事实上我们却常常需要在该模式下工作，尤其是服务器端程序开发者。因为服务器（如提供Web服务的主机）往往可能缺少前述设备，但又需要使用他们提供的功能，生成相应的数据，以提供给客户端（如浏览器所在的配有相关的显示设备、键盘和鼠标的主机）。

java.net.preferIPv4Stack=true：用于限制优先使用IP4地址。







