<p align="center">
  <img src="src-tauri/icons/icon.png" alt="Tunnel Helper 图标" width="128">
</p>

<h1 align="center">Tunnel Helper</h1>

---

<p align="center"><strong>轻松管理 SSH 隧道、密钥与连接档案</strong><br>Portable SSH tunnel and key management</p>

<p align="center">
  <a href="https://github.com/qia7767/tunnelhelper-app/releases/latest"><img src="https://img.shields.io/github/v/release/qia7767/tunnelhelper-app?label=release" alt="最新版本"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT 许可证"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux-5264a5" alt="Windows 和 Linux">
</p>

Tunnel Helper 将 SSH 隧道、密钥、连接档案和 OpenSSH 配置集中到一个可视化界面。它提供 Windows 桌面版和网页服务版，适合在个人电脑、虚拟机或无图形界面的 Linux 主机上管理连接。

<p align="center">
  <img src="fig/tunnel-control.png" alt="连接配置与隧道控制界面" width="960">
</p>

## 目录

- [下载与安装](#下载与安装)
- [使用说明](#使用说明)
- [功能介绍](#功能介绍)
- [支持的平台](#支持的平台)
- [项目背景与适用场景](#项目背景与适用场景)
- [从源码构建](#从源码构建)
- [常见问题与安全](#常见问题与安全)
- [许可证](#许可证)

## 下载与安装

前往 [Releases 下载页面](https://github.com/qia7767/tunnelhelper-app/releases/latest)，选择适合设备的便携版本：

| 版本 | 发布文件 | 启动方式 |
| --- | --- | --- |
| Windows 桌面版 | `tunnel-helper-windows-desktop-x86_64-portable.exe` | 下载后直接运行。 |
| Windows 网页版（实验版） | `tunnel-helper-windows-web-x86_64-portable.zip` | 解压后运行 `tunnel-helper-web.exe`，通过系统托盘打开网页。 |
| Linux 网页版 | `tunnel-helper-linux-x86_64-portable.tar.gz` | 解压后运行 `./tunnel-helper`，再通过浏览器访问。 |

各版本请放在独立目录。Linux 网页版默认监听 `0.0.0.0:6789`，可在服务所在机器访问 `http://127.0.0.1:6789`；其他设备需要网络和防火墙允许。**默认不启用 Token，HTTP 不加密，请不要直接暴露到公网。** Windows 网页版默认启用 Token，HTTP 同样不加密。

## 使用说明

1. 在 **密钥管理** 中查看或导入 SSH 密钥；也可以在 **密钥生成与安装** 中创建密钥并安装公钥。
2. 在 **配置管理** 中填写服务器地址、用户、端口和认证方式，保存连接档案。
3. 在 **连接配置** 中选择档案，检查 SSH 服务与本地端口，然后启动隧道。
4. 在 **Connections** 中查看或停止连接；在 **Logs** 中查看操作日志。
5. 根据需要复制生成的 OpenSSH 配置，或将其写入 `~/.ssh/config`。

网页版本在可执行文件旁的 `data/` 目录中保存配置和密钥。Windows 桌面版在程序目录中使用 `profiles.json`、`app_settings.json` 和 `ssh_keyfiles_export/`。这些文件可能包含敏感信息，迁移时请自行保护，公开分享程序时不要一并上传。

Linux 网页版支持反向隧道：目标主机主动连接可访问的中转服务器，个人电脑通过生成的 `ProxyJump` 配置访问目标主机。网页右上角的 **?** 提供正向与反向隧道的填写示例。更多说明见 [Linux 服务文档](linux-server/README.md) 和 [Windows 网页版文档](windows-web/README.md)。

## 功能介绍

- **隧道管理**：启动、停止和查看多个 SSH 隧道；Linux 网页版支持反向隧道及配置生成。
- **密钥管理**：扫描用户目录与程序目录的密钥，生成、导入、导出、删除密钥，并辅助安装公钥。
- **连接档案**：保存服务器信息，使用密钥或密码认证，在多个连接之间切换。
- **连接辅助**：检查 SSH 服务和端口，生成 OpenSSH 配置；Windows 桌面版可辅助配置防火墙。
- **便携与多语言**：支持中文和英文界面；网页版本可在无图形界面的主机运行。

<p align="center">
  <img src="fig/connections.png" alt="连接状态管理界面" width="960">
</p>

## 支持的平台

| 版本 | 平台与依赖 |
| --- | --- |
| Windows 桌面版 | Windows x86_64；使用系统 OpenSSH 客户端。 |
| Windows 网页版 | Windows x86_64；需要 `ssh.exe`、`ssh-keygen.exe` 和 PowerShell。该版本为实验版，详细限制见 [文档](windows-web/README.md)。 |
| Linux 网页版 | Linux x86_64；发布程序静态链接并内置网页，SSH 操作仍需要系统提供 `ssh`、`ssh-keygen`。 |

## 项目背景与适用场景

项目最初服务于校园网络场景：将 iOA/VPN 客户端放在 Windows 虚拟机中，由虚拟机接入校园网络，再运行 Tunnel Helper 建立 SSH 隧道。局域网中能够访问隧道监听端口的设备可以通过它连接目标服务，同时减少 VPN 客户端对主力系统的直接修改。

Tunnel Helper 是通用 SSH 隧道工具，也适用于跳板机、虚拟机和内网服务器。它不替代 VPN 或网络准入客户端，也不是多人共享的密钥托管平台。使用时请遵守所在组织和服务器的访问规则。

## 从源码构建

Windows 桌面版使用 Tauri、Rust 和 Web 前端，需要 Node.js、Rust 与 Microsoft C++ Build Tools：

```powershell
npm install
npm run dev                  # 开发模式
.\build-release.ps1          # 构建桌面便携版
```

桌面构建输出到 `dist/portable/build-latest/windows-desktop/`。Windows 网页服务可运行 `windows-web/build.ps1`，详见其[构建说明](windows-web/README.md)。

Linux x86_64 静态构建需要 Rust 的 `x86_64-unknown-linux-musl` 目标和 `musl-gcc`：

```bash
cd linux-server
sh build-portable.sh
mkdir -p portable
tar -xzf ../dist/portable/build-latest/linux-web/tunnel-helper-linux-x86_64.tar.gz -C portable
./portable/tunnel-helper
```

构建脚本和具体依赖请参考 [Linux 服务文档](linux-server/README.md)。

## 常见问题与安全

### 网页服务如何安全访问？

Linux 版默认在所有 IPv4 地址监听且关闭 Token；任何能访问端口的人都可能操作密钥与隧道。可在 `data/app_settings.json` 的 `server` 中设置 `tokenEnabled: true`，重启后生成并保存 Token；设置 `server.listen` 为 `127.0.0.1` 可限制本机访问。Token 不会加密 HTTP，请使用可信网络或加密通道。Windows 网页版默认启用 Token，配置及限制见[文档](windows-web/README.md)。

### 关闭浏览器会停止隧道吗？

网页服务运行时，关闭浏览器页面不会停止服务。可通过网页中的 **关闭服务** 或服务托盘退出，服务会停止它管理的连接。

### 哪些文件不应提交或分享？

`ssh_keyfiles_export/` 可能包含私钥；`profiles.json`、`app_settings.json` 和旧版 `server_settings.json` 可能包含服务器信息、密码或 Token。提交前请检查 `git status --short`，不要上传这些个人数据。

## 许可证

本项目采用 [MIT License](LICENSE)。
