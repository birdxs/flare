# birdxs/flare

[soulteary/flare](https://github.com/soulteary/flare)（轻量个人导航页）的个人 fork 构建镜像。与上游代码行为一致，唯一区别是提供 **两种站点图标（浏览器书签/标签页 favicon）** 的镜像标签，按喜好选择即可。

背景：上游 0.6.x 的页面图标在构建时会被染成随主题色的单色剪影，浏览器书签里呈现为低对比度的黑白图形；本仓库修复了该行为，保留官方橙色松鼠的原始配色，同时找回 0.5.2 时代的红色小火苗，两种图标以标签区分。

## 镜像标签说明

| 图标 | 预览 | 版本标签 | 默认标签 |
|---|---|---|---|
| 🔥 火苗（0.5.2 经典款） | <img src="https://raw.githubusercontent.com/birdxs/flare/main/docker/fork/hub/flame-256.png" width="56" alt="flame icon" /> | `flare:flame-0.6.15` | `flare:flame-latest` |
| 🐿️ 橙色松鼠（0.6.x 官方配色） | <img src="https://raw.githubusercontent.com/birdxs/flare/main/docker/fork/hub/squirrel-256.png" width="56" alt="squirrel icon" /> | `flare:squirrel-0.6.15` | `flare:squirrel-latest` |

默认标签 `flare:0.6.15` 与 `flare:latest` 始终指向 **火苗** 镜像。

GHCR 与 Docker Hub 使用完全相同的仓库名和标签规则，任选其一拉取：

```bash
docker pull docker.io/birdxs/flare:flame-latest     # 或 ghcr.io/birdxs/flare:flame-latest
docker pull docker.io/birdxs/flare:squirrel-latest  # 或 ghcr.io/birdxs/flare:squirrel-latest
```

## 快速上手

```bash
docker run -d --name flare -p 5005:5005 \
  -v "$PWD/app:/app" \
  birdxs/flare:flame-latest
```

访问 `http://<主机>:5005` 即可使用；数据保存在挂载的 `./app` 目录（`config.yml`、`bookmarks.yml`、`apps.yml` 等），无需数据库。更多配置见上游文档（[README](https://github.com/soulteary/flare/blob/main/README.md)）。

## 架构与构建

- 多架构：`linux/amd64`、`linux/arm64`、`linux/arm/v7`
- 版本号跟随上游发布，从 git tag 检出（如 `0.6.15`），并注入 `flare --version`
- 由 GitHub Actions 从 fork 源码构建，同一镜像在两个注册表 digest 一致

## 来源与许可

上游项目：[soulteary/flare](https://github.com/soulteary/flare)，许可 AGPL-3.0。本镜像仅为个人部署用途的重新构建与图标修复。
