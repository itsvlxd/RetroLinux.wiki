<div align="center">

<p align="center" style="vertical-align: middle">
  <img src="https://raw.githubusercontent.com/itsvlxd/RetroLinux/develop/assets/logo-palm-transparent-bg.png" alt="Logo" width="120" style="margin-right: 2px; vertical-align: middle">
  <img src="https://raw.githubusercontent.com/itsvlxd/RetroLinux/develop/assets/logo-main-transparent-bg.png" alt="Logo" width="500" style="margin-right: 2px; vertical-align: middle">
  <img src="https://raw.githubusercontent.com/itsvlxd/RetroLinux/develop/assets/logo-palm-transparent-bg.png" alt="Logo" width="120" style="vertical-align: middle">
</p> 

**Arch. Retro. Neon.** A complete Arch-based distribution that turns your desktop into a retro-future masterpiece.

<p align="center">
  <img alt="Guided Installer" src="https://img.shields.io/badge/Guided%20Installer-F93BF3?style=for-the-badge">
  <img alt="Full Ricing CLI" src="https://img.shields.io/badge/Full%20Ricing%20CLI-FA8AF4?style=for-the-badge">
  <img alt="Desktop GUI" src="https://img.shields.io/badge/Desktop%20GUI-F93BF3?style=for-the-badge">
  <img alt="QML Shell" src="https://img.shields.io/badge/QML%20Shell-FA8AF4?style=for-the-badge">
  <img alt="Live Event Daemon" src="https://img.shields.io/badge/Live%20Event%20Daemon-F93BF3?style=for-the-badge">
</p>

</div>

<p align="center">
  <a href="https://github.com/itsvlxd/RetroLinux/releases"><img alt="Releases" src="https://img.shields.io/github/v/release/itsvlxd/RetroLinux?style=for-the-badge&labelColor=0a0a0a&color=F93BF3"></a>
  <a href="https://github.com/itsvlxd/RetroLinux/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/itsvlxd/RetroLinux?style=for-the-badge&labelColor=0a0a0a&color=FA8AF4"></a>
  <a href="https://github.com/itsvlxd/RetroLinux/blob/develop/LICENSE"><img alt="License" src="https://img.shields.io/badge/License-GPL--3.0-0a0a0a?style=for-the-badge&labelColor=0a0a0a&color=F93BF3"></a>
  <a href="https://github.com/itsvlxd/RetroLinux/pulls"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-0a0a0a?style=for-the-badge&labelColor=0a0a0a&color=FA8AF4"></a>
</p>

<p align="center">
  <img alt="Hyprland" src="https://img.shields.io/badge/Hyprland-0a0a0a?style=flat&logo=hyprland&logoColor=FA8AF4&color=1a0d24">
  <img alt="Wayland" src="https://img.shields.io/badge/Wayland-0a0a0a?style=flat&logo=wayland&logoColor=FA8AF4&color=1a0d24">
  <img alt="GTK4" src="https://img.shields.io/badge/GTK4-0a0a0a?style=flat&logo=gtk&logoColor=FA8AF4&color=1a0d24">
  <img alt="Lua" src="https://img.shields.io/badge/Lua-0a0a0a?style=flat&logo=lua&logoColor=FA8AF4&color=1a0d24">
  <img alt="Python" src="https://img.shields.io/badge/Python-0a0a0a?style=flat&logo=python&logoColor=F93BF3&color=1a0d24">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-0a0a0a?style=flat&logo=javascript&logoColor=F93BF3&color=1a0d24">
  <img alt="Shell" src="https://img.shields.io/badge/Shell-0a0a0a?style=flat&logo=shell&logoColor=FA8AF4&color=1a0d24">
</p>

---

This wiki is written in the same spirit as the [Arch Wiki](https://wiki.archlinux.org/): plain language, deep explanations, and step-by-step guidance for everyone from complete beginners to advanced users. If you are new to Linux or Arch, do not worry — every page explains *what* a thing is, *why* it works the way it does, and *how* to use it, before showing you commands.

---

## 📖 Getting Started

New to RetroLinux? Start here.

| Page | What it covers |
|------|----------------|
| [Installation](Installation) | The full guided install from the live ISO — index of all steps |
| [Installation Basics](Installation-Basics) | Install type, release branch, and ricing mode |
| [User Accounts](Installation-Accounts) | User account, root password, and hostname |
| [Localization](Installation-Localization) | Keyboard layout, system language, and timezone |
| [Display](Installation-Display) | Aspect ratio and resolution |
| [Storage & Encryption](Installation-Storage) | Disk selection and LUKS encryption |
| [Kernel & Bootloader](Installation-Kernel-Boot) | Kernel and GRUB theme, resolution, OS prober, snapshots, timeout |
| [Mirror Regions](Installation-Mirrors) | Mirror regions and custom mirror |
| [Services](Installation-Services) | Bluetooth, fingerprint, printing, and SSH |
| [Software Choices](Installation-Software) | AUR helper, editor, file manager, and browser |
| [Network Setup](Installation-Network) | Network type, WiFi, and Ethernet |
| [Config & After](Installation-Config) | Writing the config, review, archinstall, chroot, first boot |
| [First Boot](First-Boot) | What happens the first time you log in: `retro --load`, `retro --setup`, modules, drivers, keyring |
| [Updates & Rollbacks](Updates-and-Rollbacks) | Keeping the system up to date with `retro --update`, and rolling back with Timeshift snapshots from GRUB |
| [FAQ](FAQ) | Frequently asked questions from the community |

## 🧰 The `retro` Command

Everything in RetroLinux lives behind one command. Learn the basics first, then dive into the tool you need.

- [CLI Overview](CLI-Overview) — how `retro <tool> [sub-command]` works, flags, and `retro help`

### System tools
- [`retro settings`](Settings-Overview) — the GTK4 desktop GUI
- [`retro --update`](Updates-and-Rollbacks) — sync the repo and update everything
- [`retro --setup`](First-Boot) — run (or re-run) post-install setup
- [`retro --load`](First-Boot) — execute the system startup sequence
- [`retro --tests`](Contributing) — run the test suite
- [`retro --version`](CLI-Overview) — show version and system info

### Hardware & drivers
- [Hardware & Drivers](Hardware-Support) — `retro driver`
- [Display & Monitors](cli-display) — `retro display`
- [Battery](cli-battery) — `retro battery`
- [Power Management](cli-power) — `retro power`
- [Fans & Cooling](cli-fans) — `retro fans`
- [Fingerprint](cli-fingerprint) — `retro fingerprint`
- [System (ZRAM, swap, hibernation)](cli-system) — `retro system`

### Audio, network & peripherals
- [Audio (PipeWire)](cli-audio) — `retro audio`
- [Network & Wi-Fi](cli-network) — `retro network`
- [Bluetooth](cli-bluetooth) — `retro bluetooth`
- [Input devices & keybinds](cli-input) — `retro input`

### Storage, backups & boot
- [Disk & Storage](cli-disk) — `retro disk`
- [Timeshift Backups](cli-timeshift) — `retro timeshift`
- [GRUB Bootloader](Bootloader-GRUB) — `retro grub`

### Security
- [Firewall](cli-firewall) — `retro firewall`
- [SSH](cli-ssh) — `retro ssh`
- [Users](cli-users) — `retro users`
- [Keyring](cli-keyring) — `retro keyring`
- [PolicyKit](cli-polkit) — `retro polkit`
- [Bitwarden](cli-bitwarden) — `retro bitwarden`

### Look & feel
- [Theming](Theming) — `retro theme`
- [Fonts](cli-font) — `retro font`
- [Wallpapers](Wallpapers) — `retro wallpaper`
- [RetroShell](RetroShell) — `retro shell`

### System upkeep
- [Cleanup](cli-cleanup) — `retro cleanup`
- [Logs](cli-log) — `retro log`
- [Services](cli-service) — `retro service`
- [Daemon & Watchers](Daemon-&-Watchers) — `retro daemon`
- [App Manager](cli-app) — `retro app`
- [XDG & Defaults](cli-xdg) — `retro xdg`
- [Window Rules](cli-window) — `retro window`
- [Variables](cli-variable) — `retro variable`

## 🖥️ The Retro Settings GUI

A GTK4 + libadwaita app with a page for every tool — point-and-click configuration with live apply, search, and undo.

- [Settings Overview](Settings-Overview) — launching, searching, saving, undo
- [Settings Pages](Settings-Pages) — every page explained, by category

## 🎨 Look & Feel

- [Theming](Theming) — palettes, custom JSON themes, and the look of your whole desktop
- [Wallpapers](Wallpapers) — the collection system and the `retrowallpapers` repo
- [RetroShell](RetroShell) — the QML desktop: bar, dock, launcher, notifications, lockscreen

## 🤝 Contributing & Development

- [Contributing](Contributing) — how to report bugs, request features, and contribute to RetroLinux

> The full developer documentation lives in the repository itself: see [`CODING_GUIDELINES.md`](https://github.com/itsvlxd/RetroLinux/blob/develop/CODING_GUIDELINES.md) and [`CONTRIBUTING.md`](https://github.com/itsvlxd/RetroLinux/blob/develop/CONTRIBUTING.md).
