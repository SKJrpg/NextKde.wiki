# 开发与贡献

[English](Development) · **简体中文**

修改代码前请先读[项目上下文](https://github.com/NextKde/NextKde/blob/main/PROJECT_CONTEXT.zh-CN.md)、[贡献规范](https://github.com/NextKde/NextKde/blob/main/CONTRIBUTING.zh-CN.md)和[开发指南](https://github.com/NextKde/NextKde/blob/main/docs/Development.zh-CN.md)。[架构图](https://github.com/NextKde/NextKde/blob/main/docs/ProjectArchitecture.md)帮助定位所属进程和模块。

## 在虚拟机或 CI 中构建与验证

不要在维护者工作站上运行项目构建、测试、诊断或图形检查。请使用仓库代理文档指定的专用虚拟机或托管 CI。

在验证环境中从匹配的检出目录运行：

| 目标 | 命令 |
| --- | --- |
| 部署当前检出 | `./tools/kosctl install` |
| 重启已安装服务 | `./tools/kosctl start` |
| 用已安装服务运行源码 Shell QML | `./tools/kosctl dev` |
| 预览源码 Shell | `./tools/kosctl run` |
| 开发设置 | `./tools/kosctl dev settings` |
| 运行全部测试层 | `./tools/run-tests.sh --all` |

KWin 二进制需要注销登录或重启才能生效；不要在运行中的合成器里热替换。运行入口选择与验证门槛以[开发指南](https://github.com/NextKde/NextKde/blob/main/docs/Development.zh-CN.md)为准。

## 所有权边界

- `shell/` 负责呈现。桌面控制经 `PlatformClient.qml` 与 `kos-platform`；遥测、历史、桌面快照和 Shell 天气经 `DataClient.qml` 与 `services/data-service/`。
- `platform/` 负责 C++/Qt 桌面接入；新操作应加入版本化的[平台契约](https://github.com/NextKde/NextKde/blob/main/shared/contracts/platform.v1.md)。
- 设置是独立进程，通过 `IpcHandler` 端点访问 Shell。不要让设置导入 Shell 桌面模块。
- 日历、计算器、天气和 ListenFree 在各自仓库开发，不在本仓库。

## 测试与文档

```sh
python3 platform/tests/test_contract.py
python3 tools/ci/check-docs.py
./tools/run-tests.sh
```

按改动选择 `--layer platform`、`--layer logic` 或 `--layer headless`；UI 改动还需 `--all` 和真实 Plasma Wayland 会话。QML 改动需运行 `node tools/ci/qmllint-changed.mjs` 和 `node tools/ci/qml-duplicate-handlers.mjs`。

文档默认英文。维护中的双语指南应在同一改动中同步中文对照；用链接指向权威页面，避免复制细节；不要把计划或未实测结果写成已实现。

## 提交改动

- 每个任务一个分支和一个拉取请求；检查 `git status --porcelain`，显式暂存路径。
- 保持人类贡献者为作者和提交者。不要添加 AI 归属尾注；CI 会拒绝。
- 创建或更新 PR 时保持 **Allow edits by maintainers** 开启。
- 仅在最新提交的全部必需检查通过后 squash 合并。

## 编辑本 Wiki

Wiki 源文件位于 [`wiki/`](https://github.com/NextKde/NextKde/tree/main/wiki)，发布的 GitHub Wiki 由它生成。请在拉取请求中修改源文件，运行 `python3 tools/wiki/sync-wiki.py --check`，再用 `python3 tools/wiki/sync-wiki.py` 发布。不要直接编辑 GitHub Wiki 网页；下次同步会覆盖这些改动。
