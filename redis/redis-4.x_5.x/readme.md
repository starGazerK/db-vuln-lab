# Redis 4.x/5.x 主从复制引发的远程命令执行漏洞复现

## 1. 漏洞简介
Redis 是一款著名的开源 Key-Value 数据库，具备在沙箱中执行 Lua 脚本的能力。

在 Redis 4.x 到 5.0.5 之前的版本中，如果环境存在未授权访问漏洞，攻击者可以利用 Redis 的 `master/slave` (主从同步) 模式加载远程模块，从而通过利用恶意构建的动态链接库（`.so` 文件）在目标系统上直接执行任意操作命令。

## 2. 漏洞利用与复现
本实验依靠开源利用工具对该漏洞进行验证，无需过多手动配置。
- **漏洞 PoC 工具链接**：[https://github.com/vulhub/redis-rogue-getshell](https://github.com/vulhub/redis-rogue-getshell)

使用此 PoC 建立与目标靶机的连接后，可直接与之交互并执行服务器原生系统命令：

<p align="center">
  <img src="image.png" width="50%" alt="使用 POC 成功获取 Shell 并执行命令" />
</p>
