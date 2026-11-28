# GarageHQ for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。

## 应用信息

- 上游项目：https://garagehq.deuxfleurs.fr/
- Docker 镜像：`dastro/garagehq-staging@sha256:5bbdf9d5`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker run -d --name garagehq --restart unless-stopped -e TZ=Asia/Shanghai dastro/garagehq-staging@sha256:5bbdf9d5
```

GarageHQ 需要挂载 `garage.toml` 配置文件，并持久化 `/var/lib/garage/data` 与 `/var/lib/garage/meta`；S3 API 使用容器 3900，管理 API 使用 3903。配置中的 RPC secret 仅作安装时示例，部署前必须替换。仓库不包含用户密码或访问令牌。

## 状态

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
