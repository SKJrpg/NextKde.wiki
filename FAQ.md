# FAQ

**English** · [简体中文](FAQ-zh-CN)

### What is NextKDE?

NextKDE is a Quickshell-based desktop shell for KDE Plasma 6 Wayland. Its KOS Desktop Shell provides the top bar, dock, launcher, search, notifications, desktop files, and settings. It is not a Linux distribution and does not replace Plasma itself.

### Which session is supported?

The supported target is a KDE Plasma 6 Wayland session with KWin 6.6+, Quickshell 0.3.x, and Qt 6.6+. See [Getting Started](Getting-Started) and the [installation guide](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.md).

### Do I have to build it from source?

`./tools/kosctl install` builds the platform service, Settings, KWin effects, and decoration from the selected source. NixOS uses the declarative flake instead. Optional applications default to Flatpak bundles from GitHub Releases; source builds are explicit.

### Does it replace my Plasma panels?

Core installation selects the KOS desktop and saves Plasma's previous ShellPackage before taking over the desktop; DeskCenter owns desktop files, and Plasma no longer duplicates panels or the folder view. Changes apply at the next login, and uninstall restores the previous shell. See [Desktop takeover](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.md#desktop-takeover-and-optional-lockscreen).

### Where are Calendar, Calculator, and Weather?

They are independent applications owned by [NextKde/kos-apps](https://github.com/NextKde/kos-apps). Install them with `./tools/kosctl install apps`; ListenFree requires explicit selection. See [apps/README.md](https://github.com/NextKde/NextKde/blob/main/apps/README.md).

### Why did glass or rounded corners stop after a KWin update?

The native plugins are built for a specific KWin ABI. Rebuild them with `./tools/kosctl kwin-rebuild` after the matching KWin development packages are installed, then log out and back in. See [Troubleshooting](Troubleshooting).

### How do I update or uninstall?

Update with `./tools/kosctl update`, `install`, and `start`. Uninstall with `./tools/kosctl uninstall`; personal state is retained, and you must log out and back in to restore the Plasma session. Back up personal data first; deployment is not atomic. See [Daily use](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.md#daily-use).

### Why does the wiki not contain the full documentation?

The wiki is a navigation portal. Canonical guides live in [`docs/`](https://github.com/NextKde/NextKde/tree/main/docs), are versioned with the code, and carry the maintained translations. When they disagree, the repository wins.

### How can I contribute?

Read [Development](Development), [PROJECT_CONTEXT.md](https://github.com/NextKde/NextKde/blob/main/PROJECT_CONTEXT.md), and [CONTRIBUTING.md](https://github.com/NextKde/NextKde/blob/main/CONTRIBUTING.md). Builds and tests run in a dedicated VM or hosted CI, not on the maintainer workstation.
