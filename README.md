# GarageHQ for TerraMaster TOS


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

## 应用简介

本文档说明本应用在 TerraMaster TOS 上的部署与使用方式；具体功能以应用本身及上游项目文档为准。

## 双架构支持

应用元数据与安装材料按 linux/amd64 和 linux/arm64（aarch64）双架构维护；部署时请使用与设备架构匹配的包。

## 配置与数据

请先查看 `docker-compose.yml` 中的环境变量、端口和卷挂载。将持久化目录放在 NAS 数据卷中，并为必填密钥设置强随机值。

## 合规与维护

镜像版本按固定标签维护；许可证、上游来源和第三方声明见 `NOTICE.md`、`LICENSE`（如有）及相关链接。问题反馈请使用 GitHub Issues。

## 相关链接

上游项目、许可证和维护入口以 `app-metadata.json`、`NOTICE.md` 及仓库中的链接为准。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
