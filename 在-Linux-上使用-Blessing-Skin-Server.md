本文将介绍在 Linux 上有关 Blessing Skin Server 部署和维护的基本操作。

# 部署
## 1. 安装 Docker
请参考 [Docker 文档](https://docs.docker.com/install/)完成安装。

## 2. 启动容器

### a. 只使用 HTTP
```
docker run -d \
	--name bs1 \
	-v bs-data:/var/lib/blessing-skin-server \
	-p 8080:80 \
	yushijinhun/blessing-skin-server
```
 * `--name bs1` 指将此容器命名为 `bs1`。你可以将 `bs1` 替换为其他名称。
 * `-v bs-data:/var/lib/blessing-skin-server` 指使用[数据卷](https://docs.docker.com/storage/volumes/) `bs-data`（若不存在则会自动创建），BS 的所有数据都存储在此卷中。你可以将 `bs-data` 替换为其他名称。
 * `-p 8080:80` 指将容器的 80 端口映射到宿主机的 8080 端口上，并监听 HTTP 流量。你可以将其中的 8080 替换为其他端口号，例如 `-p 80:80` 会使 BS 监听宿主机的 80 端口。（[关于端口映射](https://docs.docker.com/config/containers/container-networking/#published-ports)）

### b. 启用 HTTPS
启用 HTTPS 需添加额外参数：
```
docker run -d \
	--name bs1 \
	-v bs-data:/var/lib/blessing-skin-server \
	-p 8080:80 \
	-p 8443:443 \
	-v <pk.key>:/etc/ssl/private/bs.key:ro \
	-v <cert.pem>:/etc/ssl/certs/bs.pem:ro \
	yushijinhun/blessing-skin-server
```
 * `-p 8443:443` 指将容器的 443 端口映射到宿主机的 8443 端口上，并监听 HTTPS 流量。若要在宿主机的 443 端口上监听 HTTPS 流量，则可将其替换为 `-p 443:443`。
 * `-v <pk.key>:/etc/ssl/private/bs.key:ro` 指使用 `<pk.key>` 作为 HTTPS 私钥。请将 `<pk.key>` 替换为宿主机上私钥的路径。
 * `-v <cert.pem>:/etc/ssl/certs/bs.pem:ro` 指使用 `<cert.pem>` 作为 HTTPS 证书。请将 `<cert.pem>` 替换为宿主机上证书文件的路径。请确保 `<cert.pem>` 包含完整的证书链，否则证书将不受信任（[为什么？](https://angeltime.cc/archives/643.html)）。

BS 默认会开启 HTTP 到 HTTPS 的跳转。如果你想关闭，可以在命令末尾添加参数 `--disable-force-https`。

> BS 不支持 TLS v1.2 以下的协议。

> 你可以使用 [Qualys SSL Labs 的测试](https://www.ssllabs.com/ssltest/)来检查服务器的 HTTPS 配置。

## 3. 配置皮肤站
访问 BS 首页，就可以看到配置页面了。按照向导填写信息即可完成配置。

# 容器的启动与关闭
```
docker start bs1   # 启动
docker stop bs1    # 关闭
docker restart bs1 # 重启
```

# 容器的删除
```
docker stop bs1 # 首先要停止容器
docker rm bs1   # 删除容器
```
注意，删除容器不会删除数据卷。若要删除数据卷，请使用 `docker volume rm bs1`。

# 查看日志
```
docker logs bs1
```

# 重新加载 HTTPS 证书
当 HTTPS 证书文件的内容发生变化时（这通常发生在证书续期后），你需要执行以下命令，使 BS 重新加载 HTTPS 证书：
```
docker exec bs1 nginx -s reload
```
重启容器也可以达到相同效果，但使用上述命令不会造成服务中断。

# 访问数据卷内文件
执行以下命令，查看数据卷在宿主机上的路径：
```
docker inspect --format '{{ .Mountpoint }}' bs-data
```
进行文件操作时，请注意文件的所有者和权限。

## 数据卷内文件结构
```
├── data
│   ├── database.db      # SQLite 数据库
│   ├── sessions         # Session 数据
│   │   └── ...
│   └── textures         # 材质
│       └── ...
├── nginx
|       └── server.conf  # nginx 的额外配置
├── plugins              # 插件
|       └── ...
└── .env                 # .env 配置文件
```

# 自定义 nginx 配置
编辑[数据卷中](#访问数据卷内文件) `nginx/server.conf` 文件，在其中加入配置即可。然后执行 `docker exec bs1 nginx -s reload` 重新加载 nginx 配置。

例如，启用 HSTS：
```
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
```

# 数据的备份与恢复

# 升级
