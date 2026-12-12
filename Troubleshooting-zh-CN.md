# 故障排查

[English](Troubleshooting) · **简体中文**

先查看服务状态和本次启动的日志：

```sh
systemctl --user status kos-platform.service kos-data.service kos-shell.service
journalctl --user -u kos-platform.service -u kos-data.service -u kos-shell.service -b
```

Shell 日志出现 `Configuration Loaded` 且进程持续存活，才说明配置已加载。停止或重启服务会影响正在运行的桌面；测试时只停止自己启动的实例。

## 常见症状

### 登录后只剩壁纸

Shell 未加载，常见原因是解压、同步或复制源码后共享 QML 模块缺失。请用完整、更新后的源码重新安装；仅更新仓库不会修复已有安装。详见[安装后只剩壁纸：共享 QML 模块缺失](https://github.com/NextKde/NextKde/blob/main/docs/TroubleshootingWallpaperOnly.zh-CN.md)。

### 系统升级 KWin 后液态玻璃或圆角消失

KWin 特效插件绑定精确的 KWin ABI。系统升级更换 KWin 后，旧插件会被拒绝加载。`kosctl doctor`、`kosctl start` 和**设置 → 集成状态**会报告不匹配。安装匹配的 KWin 开发包后，只重建特效：

```sh
./tools/kosctl kwin-rebuild
```

随后注销并重新登录。详见[系统升级 KWin 后重建插件](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.zh-CN.md)。

### GTK 或 Firefox 窗口按钮缺失、重复

原生三色按钮及其浮层回退取决于工具包、主题和应用。见 [GTK 窗口按钮](https://github.com/NextKde/NextKde/blob/main/docs/GtkWindowButtons.zh-CN.md) 和 [Firefox 窗口按钮](https://github.com/NextKde/NextKde/blob/main/docs/FirefoxWindowButtons.zh-CN.md)。

### 输入法候选窗或文本输入异常

见[输入法集成](https://github.com/NextKde/NextKde/blob/main/docs/InputMethodIntegration.zh-CN.md)。设置中的集成状态也会报告缺失组件。

### GPU 周期性冲高、桌面闪烁或空转重绘

见 [GPU 占用与桌面重绘排查手册](https://github.com/NextKde/NextKde/blob/main/docs/PerformanceTroubleshooting.zh-CN.md)。其中包含 KWin 绘制高亮、临时卸载特效和定位持续提交帧的客户端。

### 通知为空

可能由另一个通知守护进程占用 D-Bus 名称。检查报告的属主，并参阅[桌面接管与可选锁屏](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.zh-CN.md)。

### 设置没有反映源码改动

`./tools/kosctl dev settings` 会启动开发版设置并打印使用的可执行文件和 QML 路径。普通桌面菜单启动通常使用已安装版本。见[开发与贡献](Development-zh-CN)。

## 提交问题前

请附上 NextKDE 版本（`./tools/kosctl version`）、发行版与 Plasma/KWin/Qt/Quickshell 版本、复现步骤、是否出现 `Configuration Loaded`，以及相关服务日志。可复现缺陷请提交到 [NextKde/NextKde issues](https://github.com/NextKde/NextKde/issues)。
