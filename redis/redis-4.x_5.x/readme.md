### **Redis 4.x/5.x 主从复制导致的命令执行**

Redis是著名的开源Key-Value数据库，其具备在沙箱中执行Lua脚本的能力。

Redis未授权访问在4.x/5.0.5以前版本下，我们可以使用master/slave模式加载远程模块，通过动态链接库的方式执行任意命令。

漏洞POC链接：``https://github.com/vulhub/redis-rogue-getshell``

使用此POC可以直接执行命令


<p align="center">
  <img src="image.png" width="70%"/>
</p>
