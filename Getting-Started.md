# Getting Started

**English** · [简体中文](Getting-Started-zh-CN)

This page summarizes the supported setup and the install flow. The [installation guide](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.md) owns the exact commands, per-distribution packages, recovery steps, and tested-environment caveats.

## Requirements

- **Session:** KDE Plasma 6 **Wayland**.
- **Compositor:** KWin 6.6+; native plugins must match the running KWin ABI.
- **Runtime:** Quickshell 0.3.x and Qt 6.6+.
- **Build inputs:** matching KF6/KWin development packages, plus CMake, Ninja, C++20, and Go for source builds.
- **User:** run `./tools/kosctl` as the logged-in desktop user, not with `sudo`.

`./tools/kosctl doctor` reports missing prerequisites. Package recipes are community references, not proof of end-to-end acceptance; see the [release notes](https://github.com/NextKde/NextKde/blob/main/docs/releases/v0.1.1.md) for the environments that were actually tested.

## Install flow

From a checkout of the repository, the install is four steps:

1. **Select source** — `update` picks the latest official GitHub Release by default; use `main` only for development.
2. **Check dependencies** — `doctor` reports missing prerequisites.
3. **Deploy** — `install` builds and deploys the checkout, selects the KOS desktop, and enables services.
4. **Start** — `start` starts or restarts the installed services.

The canonical command sequence and its failure behavior are in [Select and install](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.md#2-select-and-install). Run `./tools/kosctl --help` for supported subcommands and `./tools/kosctl version` to compare installed files with the selected source.

Log out and back in (or reboot) after installation so KWin loads the new effects and decoration. Do not hot-replace KWin plugins in a running compositor.

## Distribution guidance

Per-distribution packages and manual setup are maintained in [Install requirements](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.md#1-install-requirements): Arch Linux, Debian 13 (trixie), Ubuntu 26.04 (resolute), Fedora 44, Fedora 45, and openSUSE Tumbleweed. NixOS uses the [declarative flake](https://github.com/NextKde/NextKde/blob/main/docs/nixos-quickstart.md) instead.

## Optional applications and services

`./tools/kosctl install apps` defaults to user-level Flatpak bundles for Calendar (including tasks), Calculator, and Weather from GitHub Releases. ListenFree requires explicit selection. Source builds require `--backend=source`. Application ownership and lifecycle are documented in [apps/README.md](https://github.com/NextKde/NextKde/blob/main/apps/README.md).

## Everyday use

- [Updating, logs, backups, and uninstall](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.md#daily-use)
- [Rebuilding KWin plugins after a system KWin upgrade](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.md#rebuilding-kwin-plugins-after-a-system-kwin-upgrade)
- [Desktop takeover and the optional lock screen](https://github.com/NextKde/NextKde/blob/main/docs/GettingStarted.md#desktop-takeover-and-optional-lockscreen)
- [NixOS declarative installation](https://github.com/NextKde/NextKde/blob/main/docs/nixos-quickstart.md)
