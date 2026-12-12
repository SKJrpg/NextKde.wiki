# Troubleshooting

**English** · [简体中文](Troubleshooting-zh-CN)

Start with the service state and the current boot's logs:

```sh
systemctl --user status kos-platform.service kos-data.service kos-shell.service
journalctl --user -u kos-platform.service -u kos-data.service -u kos-shell.service -b
```

The Shell is healthy when its log shows `Configuration Loaded` and the process stays alive. Stopping or restarting a service affects the running desktop; when testing, stop only an instance you started.

## Common symptoms

### Only the wallpaper appears after login

The Shell did not load, often because shared QML modules are missing after an unpacked, synced, or copied source tree. Reinstall from a complete, updated source checkout; updating the repository alone does not repair an existing installation. The detailed diagnosis is currently maintained in Chinese: [安装后只剩壁纸：共享 QML 模块缺失](https://github.com/NextKde/NextKde/blob/main/docs/TroubleshootingWallpaperOnly.zh-CN.md).

### Liquid glass or rounded corners disappeared after a KWin upgrade

KWin effect plugins embed the exact KWin ABI. After a distribution upgrade changes KWin, previously built plugins are rejected. `kosctl doctor`, `kosctl start`, and **Settings → Integration Status** report the mismatch. With matching KWin development packages installed, rebuild only the effects:

```sh
./tools/kosctl kwin-rebuild
```

Then log out and back in. See [Rebuilding KWin plugins](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.md#rebuilding-kwin-plugins-after-a-system-kwin-upgrade).

### GTK or Firefox window buttons are missing or duplicated

Native traffic lights and their overlay fallback depend on toolkit, theme, and application. See [GTK window buttons](https://github.com/NextKde/NextKde/blob/main/docs/GtkWindowButtons.md) and [Firefox window buttons](https://github.com/NextKde/NextKde/blob/main/docs/FirefoxWindowButtons.md).

### Input method candidates or text input misbehave

See [Input method integration](https://github.com/NextKde/NextKde/blob/main/docs/InputMethodIntegration.md). The Settings integration status also reports missing components.

### High GPU use, periodic screen flashing, or idle redraw

The GPU and redraw checklist is currently maintained in Chinese: [GPU 占用与桌面重绘排查手册](https://github.com/NextKde/NextKde/blob/main/docs/PerformanceTroubleshooting.zh-CN.md). It covers KWin paint highlighting, temporarily unloading effects, and identifying a client that keeps committing frames.

### Notifications are empty

Another notification daemon may own the D-Bus name. Check the reported owner and the desktop-takeover notes in [Installation and everyday use](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.md#desktop-takeover-and-optional-lockscreen).

### Settings does not reflect the source tree

`./tools/kosctl dev settings` launches a development Settings instance and prints the executable and QML paths it uses. A normal desktop-menu launch usually serves the installed session. See [Development](Development).

## Before opening an issue

Include the NextKDE version (`./tools/kosctl version`), distribution and Plasma/KWin/Qt/Quickshell versions, the exact steps, whether `Configuration Loaded` appeared, and the relevant service logs. Report reproducible defects at [NextKde/NextKde issues](https://github.com/NextKde/NextKde/issues).
