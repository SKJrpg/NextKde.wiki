# 常见问题

[English](FAQ) · **简体中文**

### NextKDE 是什么？

NextKDE 是面向 KDE Plasma 6 Wayland 的 Quickshell 桌面外壳。KOS Desktop Shell 提供顶栏、Dock、启动器、搜索、通知、桌面文件与设置。它不是 Linux 发行版，也不替代 Plasma 本身。

### 支持哪种会话？

目标环境是 KDE Plasma 6 Wayland、KWin 6.6+、Quickshell 0.3.x、Qt 6.6+。见[开始使用](Getting-Started-zh-CN)和[安装指南](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.zh-CN.md)。

### 必须从源码构建吗？

`./tools/kosctl install` 会从所选源码构建平台服务、设置、KWin 特效和窗口装饰。NixOS 使用声明式 flake。可选应用默认使用 GitHub Releases 的 Flatpak 包；源码构建需显式选择。

### 会替换我的 Plasma 面板吗？

核心安装会选择 KOS 桌面，并在接管前保存 Plasma 原有的 ShellPackage；DeskCenter 负责桌面文件，Plasma 不再重复显示面板和文件夹视图。更改在下次登录生效，卸载会恢复之前的 shell。见[桌面接管与可选锁屏](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.zh-CN.md)。

### 日历、计算器和天气在哪里？

它们是由 [NextKde/kos-apps](https://github.com/NextKde/kos-apps) 独立维护的应用。使用 `./tools/kosctl install apps` 安装；ListenFree 需显式选择。见 [apps/README.zh-CN.md](https://github.com/NextKde/NextKde/blob/main/apps/README.zh-CN.md)。

### 为什么 KWin 更新后液态玻璃或圆角消失了？

原生插件针对特定 KWin ABI 构建。安装匹配的 KWin 开发包后，运行 `./tools/kosctl kwin-rebuild`，再注销并重新登录。见[故障排查](Troubleshooting-zh-CN)。

### 如何更新或卸载？

更新使用 `./tools/kosctl update`、`install`、`start`；卸载使用 `./tools/kosctl uninstall`。个人状态会保留，需注销并重新登录以恢复 Plasma 会话。升级前请备份个人数据，部署不是原子操作。见[安装指南](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.zh-CN.md)。

### 为什么 Wiki 没有完整文档？

Wiki 只是导航门户。权威指南位于 [`docs/`](https://github.com/NextKde/NextKde/tree/main/docs)，随代码版本维护，并包含维护中的译文。若两者冲突，以仓库为准。

### 如何参与贡献？

请阅读[开发与贡献](Development-zh-CN)、[项目上下文](https://github.com/NextKde/NextKde/blob/main/PROJECT_CONTEXT.zh-CN.md)和[贡献规范](https://github.com/NextKde/NextKde/blob/main/CONTRIBUTING.zh-CN.md)。构建与测试只在专用虚拟机或托管 CI 中运行，不在维护者工作站执行。
