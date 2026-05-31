## vulfocus部署

#### 1、拉取vulfocue镜像
`docker pull vulfocus/vulfocus:latest`

#### 2、开启靶场

首先使用`ifconfig`查看一下虚拟机的IP，发现为x.x.x.x

然后使用物理机去ping一下这个IP地址看看是否能ping通

若能ping通则继续下面的操作

**生成一个docker容器**

`docker create -p 1222:80 -v /var/run/docker.sock:/var/run/docker.sock -e VUL_IP=x.x.x.x vulfocus/vulfocus`

此处的`x.x.x.x`为上面提到的能ping通的哪个IP地址

- p后面的端口为docker端口，前面的端口为物理机的端口
- `e VUL_IP=x.x.x.x`：这个参数设置了一个环境变量 `VUL_IP`，其值为 `x.x.x.x`。
- `v /var/run/docker.sock:/var/run/docker.sock`：这是一个卷挂载参数，它将宿主机的 `/var/run/docker.sock` 文件挂载到容器的 `/var/run/docker.sock`。

容器生成成功，得到容器id，后续通过启动此id对应的docker即可进入靶场

<p align="center">
  <img src="image1.png" width="70%"/>
</p>

**访问vulfocus** IP地址：`x.x.x.x:80`

`docker ps -a`  查看已部署的docker实例（列出对应的表格，并非启动命令）

`docker start + docker实例的CONTAINER ID`，例如`23ee1929f5a5`即对应vulfocus

如果返回了相应docker实例的CONTAINER ID，则说明此实例启动成功

通过`docker ps -a` 可以查看docker运行的端口

`docker stop + CONTAINER ID` 停止docker实例（正常退出），kill是杀死此进程

#### 3、漏洞复现

浏览器访问vulfocus后，可以用默认的账号密码admin登录进去，然后在镜像管理→镜像管理中点击右上角的“一键同步”选项，即可将本地镜像与官网镜像同步

<p align="center">
  <img src="image2.png" width="70%"/>
</p>

对于想要尝试的镜像文件，可以选择下载，等待一段时间后即可在“首页”上看到待启动的靶机环境，点击启动，便可以看到靶机对应的ip和端口号，之后便可以使用kali靶机尝试进行攻击了