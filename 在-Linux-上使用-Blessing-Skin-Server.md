本文将介绍在 Linux 上有关 Blessing Skin Server 部署和维护的基本操作。

# 部署
## 1. 安装 Docker
请参考 [Docker 文档](https://docs.docker.com/install/)完成安装。

## 2. 启动容器
使用以下命令启动一个 BS 容器：
```
docker run --name bs1 -p 8080:80 -v bs-data:/var/lib/blessing-skin-server -d yushijinhun/blessing-skin-server
```
 * `--name bs1` 指将此容器命名为 `bs1`。你可以将 `bs1` 替换为其他名称。
 * `-p 8080:80` 指监听宿主机的 8080 端口。你可以将其中的 8080 替换为其他端口号，例如 `-p 80:80` 会使 BS 监听 80 端口。（[关于端口映射]）
 * `-v bs-data:/var/lib/blessing-skin-server` 指使用数据卷 `bs-data`（若不存在则会自动创建），BS 的所有数据都存储在此卷中。你可以将 `bs-data` 替换为其他名称。（[关于数据卷]）

[关于端口映射]:https://docs.docker.com/config/containers/container-networking/#published-ports
[关于数据卷]:https://docs.docker.com/storage/volumes/

## 3. 配置皮肤站
BS 在启动时会生成一个随机密码来保护配置页面，以防止未经授权的人访问。使用以下命令查看该密码：
```
docker exec bs1 setup-password get
```
然后访问 BS 首页（如果在部署在本机，则 URL 一般是 `http://localhost:8080/`），输入用户名 `admin` 和上一步中的密码，就可以进入配置页面了。


# 数据备份

# 数据恢复

# 升级
