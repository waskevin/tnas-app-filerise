# FileRise for TerraMaster TOS


## 应用信息

- 上游项目：https://github.com/error311/FileRise
- Docker 镜像：`error311/filerise-docker:v3.47.0`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker run -d --name filerise --restart unless-stopped -e TZ=Asia/Shanghai error311/filerise-docker:v3.47.0
```

请按上游文档配置持久化目录和端口；仓库不包含密码、令牌或私钥。

## 状态

- x86_64 运行预检：已通过（Web 页面可访问）。

