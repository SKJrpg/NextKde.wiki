# 开始使用

[English](Getting-Started) · **简体中文**

本页概述支持的运行环境和安装流程。精确命令、各发行版依赖、恢复步骤与实测范围以[安装指南](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.zh-CN.md)为准。

## 环境要求

- **会话：** KDE Plasma 6 **Wayland**。
- **合成器：** KWin 6.6+；原生插件必须匹配当前运行的 KWin ABI。
- **运行时：** Quickshell 0.3.x、Qt 6.6+。
- **构建输入：** 匹配的 KF6/KWin 开发包，以及源码构建所需的 CMake、Ninja、C++20 和 Go。
- **用户：** 以登录桌面用户身份运行 `./tools/kosctl`，不要使用 `sudo`。

`./tools/kosctl doctor` 会报告缺失依赖。各发行版的软件包清单是社区参考，不代表端到端验收；实际测试环境以[发布说明](https://github.com/NextKde/NextKde/blob/main/docs/releases/v0.1.1.zh-CN.md)为准。

## 安装流程

在仓库检出目录中，安装分为四步：

1. **选择源码** — `update` 默认选择最新 GitHub 正式 Release；仅开发时使用 `main`。
2. **检查依赖** — `doctor` 报告缺失的前置条件。
3. **部署** — `install` 构建并部署当前检出，选择 KOS 桌面并启用服务。
4. **启动** — `start` 启动或重启已安装服务。

完整命令序列和失败行为见[选择版本并安装](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.zh-CN.md)。使用 `./tools/kosctl --help` 查看子命令，使用 `./tools/kosctl version` 对比已安装文件与所选源码。

安装后请注销并重新登录（或重启），让 KWin 加载新的特效和装饰。不要在运行中的合成器里热替换 KWin 插件。

## 发行版指南

各发行版的依赖与手工安装命令统一维护在[安装依赖](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.zh-CN.md)一节，覆盖 Arch Linux、Debian 13（trixie）、Ubuntu 26.04（resolute）、Fedora 44、Fedora 45 和 openSUSE Tumbleweed。NixOS 使用[声明式 flake 安装](https://github.com/NextKde/NextKde/blob/main/docs/nixos-quickstart.zh-CN.md)。

## 可选应用与服务

`./tools/kosctl install apps` 默认安装用户级 Flatpak：日历（含待办）、计算器和天气，包来自 GitHub Releases。ListenFree 需显式选择；源码构建需 `--backend=source`。应用归属与生命周期见 [apps/README.zh-CN.md](https://github.com/NextKde/NextKde/blob/main/apps/README.zh-CN.md)。

## 日常使用

- [更新、日志、备份与卸载](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.zh-CN.md)
- [系统升级 KWin 后重建插件](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.zh-CN.md)
- [桌面接管与可选锁屏](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.zh-CN.md)
- [NixOS 声明式安装](https://github.com/NextKde/NextKde/blob/main/docs/nixos-quickstart.zh-CN.md)
