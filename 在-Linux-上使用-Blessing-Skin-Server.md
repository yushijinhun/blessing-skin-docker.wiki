本文将以简介明了的方式，介绍在 Linux 上部署和维护 Blessing Skin Server 的常规操作。

# 部署
## 1. 安装 Docker
请参考 [Docker 的文档](https://docs.docker.com/install/)完成安装。下面列出一些常用 Linux 发行版的安装指南：
 * [Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
 * [Debian](https://docs.docker.com/install/linux/docker-ce/debian/)
 * [CentOS](https://docs.docker.com/install/linux/docker-ce/centos/)
 * [Fedora](https://docs.docker.com/install/linux/docker-ce/fedora/)

## 2. 创建数据卷
数据卷是 Docker 中存储数据的地方，你可以通过以下命令创建一个数据卷：
```
sudo docker volume create bs-data
```
`bs-data` 是数据卷的名称，你也可以使用其他名称。BS 会把皮肤、插件、数据库等存储在数据卷中。查看 [Docker 文档中对于数据卷的介绍](https://docs.docker.com/storage/volumes/)以了解详情。

## 3. 启动容器
使用以下命令启动一个 BS 容器：
```
sudo docker run -p 8080:80 -v bs-data:/var/lib/blessing-skin-server --name bs1 -d yushijinhun/blessing-skin-server
```
 * `-p 8080:80` 指监听宿主机的 8080 端口。你可以将 8080 替换为其他端口号，例如 `-p 80:80` 会使 BS 监听 80 端口。（[关于端口映射](https://docs.docker.com/config/containers/container-networking/#published-ports)）
 * `-v bs-data:/var/lib/blessing-skin-server` 指使用上一步中创建的 `bs-data` 数据卷。如果你使用其他数据卷，请将其中的 `bs-data` 替换为其名称。
 * `--name bs1` 指将此容器命名为 `bs1`。你可以将 `bs1` 替换为其他名称。

## 4. 配置皮肤站
BS 在启动时会生成一个随机密码来保护配置页面，以防止未经授权的人访问。使用以下命令查看该密码：
```
sudo docker exec bs1 setup-password get
```
然后访问 BS 首页（如果在部署在本机，则可能是 `http://localhost:8080/`），输入用户名 `admin` 和上一步中的密码，就可以进入配置页面了。


# 数据备份

# 数据恢复

# 升级
