路径结构统一规则：

/框架名/开发环境/管理对象/实际配置名即模块名--value，之所以会有模块这一分类，是考虑到某些功能的稳定性要求很高并且量大，有可能需要独立的ssdb实例。如redis:/lcp/dev/ssdb/lcp_app_init。

# (1).ssdb单节点配置：

1.路径：

/lcp/dev/ssdb/lcp_app_init，含义是lcp系统下的开发环境。lcp_app_init是存储每个客户端的信息。

2.内容：

{"ip":"123.57.204.187","port":"8888","timeout":"200","cfg":{"maxActive":"100","testWhileIdle":true}}

# (2).ssdb集群配置：

# (3).kafka单节点配置：

1.路径：

/lcp/dev/kafka/single-node-example

2.内容：



# (4).kafka集群配置：
