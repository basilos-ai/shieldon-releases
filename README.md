# Shieldon Releases

Shieldon 官方公开下载仓库，提供桌面客户端、服务器部署包、CLI 安装包和校验文件，无需 GitHub 账号即可下载。

## 桌面客户端下载

**Shieldon Desktop 0.2.15 · 预发布版**

请先将服务器升级到 v0.8.31，再安装 0.2.15 客户端和浏览器插件。尚未升级服务器时，请继续使用[上一正式版 0.2.14](https://github.com/basilos-ai/shieldon-releases/releases/tag/desktop-v0.2.14)。

| 系统 | 安装包 |
| --- | --- |
| Windows x64 | [下载 Windows 安装器（EXE）](https://github.com/basilos-ai/shieldon-releases/releases/download/desktop-v0.2.15/shieldon-desktop-0.2.15-win32-x64-setup.exe) |
| macOS Apple Silicon（M 系列芯片） | [下载 Mac 安装器（DMG）](https://github.com/basilos-ai/shieldon-releases/releases/download/desktop-v0.2.15/shieldon-desktop-0.2.15-darwin-arm64.dmg) |
| macOS Intel | [下载 Mac 安装器（DMG）](https://github.com/basilos-ai/shieldon-releases/releases/download/desktop-v0.2.15/shieldon-desktop-0.2.15-darwin-x64.dmg) |

[版本说明与 ZIP 下载](https://github.com/basilos-ai/shieldon-releases/releases/tag/desktop-v0.2.15) · [构建清单](https://github.com/basilos-ai/shieldon-releases/releases/download/desktop-v0.2.15/desktop-manifest.json) · [SHA-256 校验文件](https://github.com/basilos-ai/shieldon-releases/releases/download/desktop-v0.2.15/desktop-SHA256SUMS)

macOS：打开 DMG，将 Shieldon Desktop 拖入 Applications 后启动。当前安装包未配置开发者签名和 Apple 公证，首次打开可能需要系统确认。连接前请将服务器升级到 Web/backend v0.8.31（支持客户端 0.1.3–0.2.15）；已有客户端可使用 Switch Endpoint 切换到新的服务器。Windows 0.1.2 及以上可通过应用内更新升级；0.1.0/0.1.1 用户需手动安装一次新版，之后可在 Settings → Software update 检查兼容更新。默认英语，支持日语和简体中文。未签名或 ad-hoc 签名的 macOS 客户端会提供“下载并手动安装”入口：下载对应芯片的 DMG，从托盘退出后替换 Applications 中的应用，保留用户数据。Windows 安装包未签名；macOS 未配置开发者签名或公证。

## 浏览器插件下载

[下载 ShieldON 0.2.15（ZIP）](https://github.com/basilos-ai/shieldon-releases/releases/download/desktop-v0.2.15/shieldon-browser-0.2.15.zip)

浏览器防护支持 AI 判断模型和 Webhook 检查，已配置的服务可能收到待检查文本。请先升级到服务器 v0.8.31 和桌面客户端 0.2.15。

- **托管更新**。在已安装的桌面客户端开启托管更新，首次在 Chrome 或 Edge 扩展管理页打开开发者模式，选择“加载已解压的扩展程序”，选取客户端显示的托管目录并完成配对。以后启动客户端时会检查并同步随附的新版扩展。
- **手动更新**。将 ZIP 解压到固定目录，首次按上述方式加载并配对。升级时替换该目录中的文件并重新加载扩展。

更新后刷新已打开的网页，在客户端确认扩展的实际运行版本。

插件名称为 **ShieldON**，描述为 **ShieldON Browser Plugin**。开发版插件名为 **ShieldON Dev**，与开发版客户端独立配对，扩展 ID、Native Messaging host 和桥接数据均与安装版隔离。开发版从源码构建，不使用上面的安装版 ZIP；同一网页只启用一个渠道，或使用独立浏览器配置文件。

**[下载最新 Web / 服务器版本](https://github.com/basilos-ai/shieldon-releases/releases/latest)** · [查看所有版本](https://github.com/basilos-ai/shieldon-releases/releases)

## 服务器部署

最低配置：**4 核 CPU、8 GB 内存、100 GB 存储**，安装 Docker Engine 和 Docker Compose v2（Linux x86_64 / ARM64）。

从同一个版本下载 `shieldon.tar.gz` 和 `shieldon.tar.gz.sha256`，自行选择服务器上的安装位置，新建目录并放入这两个文件，然后在该目录执行：

```sh
set -eu
sha256sum -c shieldon.tar.gz.sha256
test ! -e compose.yaml
test ! -e .env
test ! -e runtime
tar -xzf shieldon.tar.gz --strip-components=1
sha256sum -c SHA256SUMS
chmod 600 .env
```

编辑 `.env` 中的 `SHIELDON_PUBLIC_URL` 和端口，HTTPS 场景设置 `SHIELDON_COOKIE_SECURE=true`，然后启动：

```sh
sh deploy.sh --with-middleware
```

PostgreSQL、Redis、SeaweedFS 是可选安装组件；可以单独部署或连接已有服务。已有 PostgreSQL 和 Redis 时，在 `.env` 填写连接信息后执行 `sh deploy.sh`。应用镜像公开，无需仓库登录。详细配置、升级与备份步骤见包内 `README.md`；部署后文档位于 `/docs/`。

已有安装请使用包内 `update.sh`，不要直接解压覆盖配置和数据。

## Skill

[下载 Shieldon Skill ZIP](https://github.com/basilos-ai/shieldon-releases/releases/latest/download/shieldon-skill.zip) · [SHA-256 校验](https://github.com/basilos-ai/shieldon-releases/releases/latest/download/shieldon-skill.zip.sha256)

## CLI

选择对应系统和架构的 `shieldon_<版本>_<系统>_<架构>.zip`：macOS (`darwin`)、Linux、Windows；`amd64` 或 `arm64`。`SHA256SUMS` 和 `manifest.json` 用于校验 CLI 安装包。

---

Public downloads for Shieldon: desktop apps, deployment bundles, CLI installers and checksums.
Use the desktop download links above for Windows and macOS, or the [latest Web / server release](https://github.com/basilos-ai/shieldon-releases/releases/latest) for server and CLI installation files. This repository contains distribution information and release assets; application source code is maintained separately.
