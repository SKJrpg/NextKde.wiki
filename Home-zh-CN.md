# NextKDE Wiki

[English](Home) · **简体中文**

NextKDE（KOS Desktop Shell）是基于 Quickshell 的 KDE Plasma 6 Wayland 桌面。它在 Plasma 会话之上提供顶栏、浮动 Dock、启动器、搜索、通知、桌面文件和设置。

本 Wiki 只做导航入口；权威且随代码版本维护的文档位于仓库 [`docs/`](https://github.com/NextKde/NextKde/tree/main/docs)。若本页与仓库冲突，以仓库文档和契约为准。

## 从这里开始

| 我想要… | 阅读 |
| --- | --- |
| 安装、更新或卸载 NextKDE | [开始使用](Getting-Started-zh-CN) |
| 排查桌面、窗口或集成问题 | [故障排查](Troubleshooting-zh-CN) |
| 快速了解常见问题 | [常见问题](FAQ-zh-CN) |
| 构建、测试或参与贡献 | [开发与贡献](Development-zh-CN) |

## 权威入口

- [文档索引](https://github.com/NextKde/NextKde/blob/main/docs/README.zh-CN.md)
- [安装与日常使用](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.zh-CN.md)
- [项目架构](https://github.com/NextKde/NextKde/blob/main/docs/ProjectArchitecture.md)
- [贡献规范](https://github.com/NextKde/NextKde/blob/main/CONTRIBUTING.zh-CN.md)
- [版本发布](https://github.com/NextKde/NextKde/releases) · [问题反馈](https://github.com/NextKde/NextKde/issues)

## 一览

- **会话要求：** KDE Plasma 6 Wayland、KWin 6.6+、Quickshell 0.3.x、Qt 6.6+。
- **桌面组成：** 顶栏与系统菜单、控制中心、浮动 Dock、启动器、搜索、通知、桌面文件与外观设置。
- **配套应用：** 日历（含待办）、计算器与天气由 [NextKde/kos-apps](https://github.com/NextKde/kos-apps) 独立维护；ListenFree 位于 [NextKde/ListenFree](https://github.com/NextKde/ListenFree)。
- **维护范围：** 只维护最新正式版；`main` 为开发分支。

## 保持 Wiki 更新

所有页面的源文件都在 [`wiki/`](https://github.com/NextKde/NextKde/tree/main/wiki) 目录。请在拉取请求中修改，再用 [Wiki 同步脚本](https://github.com/NextKde/NextKde/blob/main/tools/wiki/README.md) 发布。不要直接在 GitHub Wiki 网页上编辑。
