# Installation

RetroLinux installs from the **live ISO**. Boot it, and the installer runs automatically — no manual partition tables, no hand-edited configs, no `archinstall` knowledge required. You answer a series of guided questions, review your choices, and the installer builds the whole system for you.

This guide walks through **every step of the installer**, what each question actually means, and what happens after it finishes. It is written for complete beginners — if you have never installed Arch Linux (or any Linux) before, you are in the right place.

---

## 📷 Screenshot

<!-- SCREENSHOT: the live ISO boot screen with the retroinstall welcome banner -->
<img src="https://raw.githubusercontent.com/itsvlxd/RetroLinux/develop/assets/screenshots/retro-installer-iso.png" width="900" alt="RetroLinux installer">

---

## The three stages

Installing RetroLinux is split into three stages. Understanding this up front makes everything below easier to follow.

| Stage | When it runs | What it does |
|-------|--------------|--------------|
| **1 · Live ISO setup** | While booted into the USB | `retroinstall` asks ~25 questions, then runs `archinstall` to build the base system |
| **2 · Chroot post-install** | Right after `archinstall` finishes | Runs inside the freshly-installed system: repo deploy, packages, network, AUR helper |
| **3 · First boot** | Your very first login | Applies modules, drivers, wallpaper, theme, GRUB, Timeshift and reboots |

---

## Requirements

Before you start, make sure you have:

- The **RetroLinux ISO** (download from the [Releases page](https://github.com/itsvlxd/RetroLinux/releases))
- A **USB drive** (4 GB or larger) to flash it to
- A computer with a **64-bit x86_64** CPU and an NVIDIA, AMD, or Intel GPU
- **Internet access** (Ethernet recommended, Wi-Fi is supported)
- A backup of anything important on the target disk — **the installer erases it**

> [!WARNING]
> The installer **wipes the disk you select** and sets up BTRFS with encryption. There is no undo. Back everything up before you begin.

---

## Stage 1: The installer (`retroinstall`)

When you boot the ISO, `retroinstall` starts automatically. If you ever exit it (for example with `Ctrl+C`), just run `retroinstall` again — your answers so far are saved, and it resumes exactly where you left off.

You can also run it in **debug mode**, which pauses after every step and shows you what is happening behind the scenes:

```bash
retroinstall --debug
```

Or preview the generated install configs without installing anything:

```bash
retroinstall dry
```

State is saved to `/tmp/retroinstall_state` after every step, so the installer is resilient to interruptions.

---

## Step 1 · Installation type

The first question asks whether you want a **Complete** or **Minimal** install.

- **Complete install** — installs all available modules: desktop tools, utilities, themes, wallpapers, and full system integration. Best for new setups where you want everything ready to go.
- **Minimal install** — installs only the core system: essential services, package management, and basic desktop functionality. A lightweight starting point if you prefer to add things yourself later.

> Both install the exact same base system. The only difference is which optional modules get included on top.

<!-- SCREENSHOT: installation type selection screen -->

---

## Step 2 · Release branch

Next, pick which branch of RetroLinux you want to run:

- **Stable (`main`)** — tested, stable releases only. Best for everyday use.
- **Rolling (`develop`)** — the latest development changes, updated continuously. Best for testing and for following along while RetroLinux is in active development.

> [!NOTE]
> While RetroLinux is still in early development, `develop` is the recommended choice. Once stable releases ship, `main` becomes the everyday option.

<!-- SCREENSHOT: release branch selection screen -->

---

## Step 3 · Ricing mode

This controls how your desktop configuration is managed after install:

- **Managed mode (recommended)** — your config files are **symlinks** to the RetroLinux repository. You customize via `retro` CLI variables and the Settings app, and updates flow straight into your configs.
- **Manual mode** — config files are **copied** to your system. You edit them freely, and updates will never overwrite your changes. You manage your own customizations.

> The mental model: *Managed* = the repo owns your config; *Manual* = you own it.

<!-- SCREENSHOT: ricing mode selection screen -->

---

## Step 4 · User account

Now the installer creates your daily-driver user:

1. **Username** — lowercase letters, numbers, underscores. Your login name.
2. **Password** — create one and confirm it. It must not be empty and the two entries must match.
3. **Sudo access** — whether your user gets `sudo` (admin) rights. Enable it unless you know why you wouldn't.

<!-- SCREENSHOT: username input screen -->
<!-- SCREENSHOT: password input screen -->
<!-- SCREENSHOT: sudo access confirmation screen -->

---

## Step 5 · Root password

The **root** account is the system administrator account. You have two choices:

- **Use the same password as your user** — convenient, but less secure.
- **Enter a different root password** — recommended. Keep this one safe; you need it for emergency recovery.

<!-- SCREENSHOT: root password screen -->

---

## Step 6 · Hostname

The **hostname** is your computer's name on the network — what it is called by other machines and shown in your terminal prompt. The default is `retrolinux`. You can pick anything, but stick to letters, numbers, dashes, and underscores.

<!-- SCREENSHOT: hostname input screen -->

---

## Step 7 · Display settings

The installer asks about your monitor so it can set sensible defaults for both GRUB and the desktop:

1. **Aspect ratio** — widescreen (16:9), productivity (16:10), ultrawide (21:9), legacy (4:3), or custom. This narrows down the resolution list.
2. **Resolution** — pick from detected options for that ratio, or choose **Auto (Detect from system)** to let the installer figure it out. A custom entry is also available.

> [!TIP]
> If you are unsure, choose your monitor's native resolution or **Auto**. You can always change it later with `retro display` or in Settings.

<!-- SCREENSHOT: aspect ratio selection screen -->
<!-- SCREENSHOT: resolution selection screen -->

---

## Step 8 · Keyboard layout

Pick your keyboard layout — 48 options including English (US/UK), Dvorak, French, German, Spanish, Russian, Japanese, and more. This controls how your keys map during and after installation.

<!-- SCREENSHOT: keyboard layout selection screen -->

---

## Step 9 · System language (locale)

Choose the system language. This sets your locale, so system messages, formatting, and applications use your preferred language. The list includes English, French, German, Chinese, and many more.

<!-- SCREENSHOT: language selection screen -->

---

## Step 10 · Mirrors

Package **mirrors** are the servers your system downloads packages from. You can:

- **Select one or more regions** to prioritize (e.g. France, Germany, Japan) for faster downloads.
- **Add a custom mirror URL** if you have a specific server you trust.

If you skip this, mirrors are detected automatically.

<!-- SCREENSHOT: mirror region selection screen -->

---

## Step 11 · Timezone

Select your **timezone** from the full list (e.g. `Europe/Paris`, `America/New_York`). This sets your clock, and RetroLinux uses it for logs, schedules, and the Timeshift backup schedule.

<!-- SCREENSHOT: timezone selection screen -->

---

## Step 12 · Disk selection

This is the most important step. You pick **which disk to install RetroLinux onto**.

- The installer lists all available disks with their size.
- If the disk already has partitions, you get a clear warning: **all data will be erased** to set up BTRFS with encryption. Confirm only if you are sure.

> [!WARNING]
> **This step erases everything on the selected disk.** Double-check the disk name and size before confirming. There is no undo.

<!-- SCREENSHOT: disk selection screen -->
<!-- SCREENSHOT: disk wipe confirmation warning -->

---

## Step 13 · Disk encryption (LUKS)

You can enable **LUKS encryption** to protect your data at rest — if your laptop is stolen, the drive contents stay unreadable without the password.

- **Enable** — choose whether to reuse your user password or set a separate LUKS password, then pick the **iteration time** (how long key derivation takes). Higher values = more secure but slower boot. `5000 ms` is the balanced default.
- **Disable** — no disk encryption. The installer proceeds without it.

> [!TIP]
> Encryption is strongly recommended, especially on laptops. If you encrypt, you must enter this password at every boot before the system starts.

<!-- SCREENSHOT: LUKS encryption confirmation -->
<!-- SCREENSHOT: LUKS iteration time selection -->

---

## Step 14 · Kernel

Pick the **Linux kernel**:

- **`linux`** — the standard, well-tested kernel. Good default.
- **`linux-lts`** — the long-term-support kernel. Maximum stability, older features. Good for servers or if you value uptime over new hardware support.
- **`linux-zen`** — a performance-tuned kernel. Great for gaming and desktop responsiveness.
- **`linux-hardened`** — a security-hardened kernel. Slower but more defensive.

> [!NOTE]
> You are not stuck with this choice — you can change the default boot kernel later with `retro grub` or in Settings.

<!-- SCREENSHOT: kernel selection screen -->

---

## Step 15 · Bootloader (GRUB)

The installer configures **GRUB** as your bootloader, with several choices:

1. **GRUB theme** — `retropunk` or `retrolinux`. This is the look of your boot menu.
2. **Boot resolution** — the resolution GRUB shows at boot, pre-filled from your display choice.
3. **OS Prober** — whether to detect *other* operating systems on your machine and add them to the boot menu (useful for dual-booting).
4. **Snapshots** — RetroLinux wires Timeshift snapshots into GRUB, so you can boot into a snapshot directly from the boot menu. Keep this enabled.
5. **Timeout** — how long GRUB waits before booting the default entry.

<!-- SCREENSHOT: GRUB theme selection -->
<!-- SCREENSHOT: boot resolution selection -->
<!-- SCREENSHOT: GRUB OS prober / snapshots / timeout screen -->

---

## Step 16 · Bluetooth

Choose whether to enable the **Bluetooth service**. Enable it if you use Bluetooth headphones, keyboards, or other devices. You can always toggle it later with `retro bluetooth` or in Settings.

<!-- SCREENSHOT: bluetooth confirmation screen -->

---

## Step 17 · Fingerprint

Optionally enable **fingerprint authentication** for login and sudo. This requires a fingerprint reader. Enable it only if your hardware supports it.

<!-- SCREENSHOT: fingerprint confirmation screen -->

---

## Step 18 · Printing (CUPS)

Choose whether to enable the **CUPS printing service** for connecting printers. If you do not own a printer, you can safely skip this and enable it later with `retro service`.

<!-- SCREENSHOT: printing service confirmation screen -->

---

## Step 19 · SSH

**SSH** lets you log into and manage this machine remotely. The installer asks several questions:

- **Enable SSH?** — if no, this step ends.
- **Port** — the port the SSH server listens on (default `22`).
- **Password login** — allow logging in with passwords.
- **Public key login** — allow logging in with SSH keys (more secure, recommended).
- **Root login** — whether the root account can log in over SSH (recommended: no).

> [!TIP]
> If you enable SSH, prefer **key-based** login and keep **root login disabled**. See the [SSH](cli-ssh) page for details.

<!-- SCREENSHOT: SSH enable confirmation -->
<!-- SCREENSHOT: SSH port input -->
<!-- SCREENSHOT: SSH authentication options -->

---

## Step 20 · AUR helper

The **AUR** (Arch User Repository) is where community packages live. The installer picks your AUR helper:

- **`yay`** — the most popular helper.
- **`paru`** — a Rust-based alternative.

Both work the same way day-to-day; this is a preference. Your `retro` commands use it for package operations.

<!-- SCREENSHOT: AUR helper selection screen -->

---

## Step 21 · Default text editor

Pick the editor used by default across the system (for `EDITOR`, git commits, cron, etc.):

- `nvim` (Neovim) — modern, feature-rich, recommended.
- `vim` — the classic.
- `vi` — the bare minimum.
- `nano` — the simplest, easiest for beginners.

<!-- SCREENSHOT: editor selection screen -->

---

## Step 22 · Default file manager

Choose the file manager used when you open folders:

- `nemo` — feature-rich, user-friendly (default).
- `thunar` — fast and lightweight.
- `nautilus` — GNOME's file manager.
- `yazi` — a blazing-fast terminal file manager.

<!-- SCREENSHOT: file manager selection screen -->

---

## Step 23 · Browser

Pick which browser to install:

- **Firefox** — the default, privacy-respecting choice.
- **Zen** — a modern, customizable Firefox-based browser.
- **Chromium** — the open-source base of Chrome.
- **None** — skip installing a browser.

<!-- SCREENSHOT: browser selection screen -->

---

## Step 24 · Network

The installer checks your internet connection:

- If you are already connected, it moves on.
- If you are on **Wi-Fi**, it walks you through selecting your network and entering the password (with retries on wrong passwords).
- **Ethernet** is used automatically when present.

> [!NOTE]
> A working internet connection is required — packages, the AUR helper, and the RetroLinux repo are all downloaded during installation.

<!-- SCREENSHOT: network connectivity check -->
<!-- SCREENSHOT: Wi-Fi network selection -->

---

## Step 25 · Configuration summary

The installer shows a **summary table** of everything you chose — install type, branch, user, passwords (masked as dots), hostname, display, keyboard, language, mirrors, timezone, disk, encryption, kernel, bootloader, Bluetooth, printing, SSH, AUR helper, editor, file manager, browser, and network.

Review it carefully. You can either:

- **Install now** — proceed to the real installation.
- **Go back** — return to the installer to change anything.

<!-- SCREENSHOT: the full summary table -->

---

## What happens next: `archinstall`

Once you confirm, the installer runs `archinstall` silently in the background with the configuration it generated for you. This is where the actual system is built:

- **BTRFS** filesystem with zstd compression
- Subvolumes: `@`, `@home`, `@log`, `@pkg`
- **GRUB** bootloader with your chosen theme, resolution, and options
- **Hyprland** desktop + **SDDM** greeter
- **PipeWire** audio
- **nftables** firewall
- **Timeshift** snapshots configured

This stage takes a while (package downloads dominate). If anything fails, the installer shows an error with a **QR code** you can scan to report the issue, plus the last lines of the log.

<!-- SCREENSHOT: archinstall progress -->

---

## Stage 2: Chroot post-install

Immediately after `archinstall` completes, RetroLinux runs a **post-install pass inside the freshly-installed system** (from the live environment, chrooted in). It configures, in order:

1. **Packages** — essential tools (git, jq, gum, neovim, `networkmanager`, `fprintd`, fonts, and your chosen kernel's headers, and more).
2. **Network** — enables `NetworkManager` and connects your Ethernet or Wi-Fi inside the new system.
3. **AUR helper** — installs your chosen `yay` or `paru` and prepares AUR access.
4. **RetroLinux repo** — deploys the framework to `/opt/retrolinux` (copied from the ISO if present, otherwise cloned from GitHub).
5. **State** — saves all your installer choices to `~/.retro_install` so the first-boot stage knows how to configure things.

<!-- SCREENSHOT: post-install configuration progress -->

---

## Stage 3: First boot

The installer reboots and tells you to remove the USB drive. On your **first login**, `retro --setup` runs automatically and applies everything your choices selected:

- **Network** — finishes connecting
- **Modules** — installs the RetroLinux modules (Hyprland, Kitty, themes, and more)
- **Ricing mode** — applies the symlinked or copied configs you chose
- **Drivers** — installs the matching GPU/firmware drivers for your hardware
- **Wallpaper & theme** — sets the default wallpaper and dark theme
- **Keyring** — sets up the login keyring
- **Apps** — installs your chosen editor, browser, and file manager
- **XDG** — sets your default applications
- **GRUB** — writes your chosen theme, resolution, timeout, and snapshots
- **Power, fonts, input, audio, polkit, firewall, fans** — sensible defaults
- **Timeshift** — snapshots configured from your disk
- **RetroShell** — the desktop shell starts

The process is **resilient**: if it is interrupted or the system loses power, the next boot rolls back and restarts the post-install cleanly — no data loss or corruption.

<!-- SCREENSHOT: first boot setup progress -->

---

## After installation

You now have a fully installed RetroLinux. From here, good next steps:

- [First Boot](First-Boot) — what to do right after login
- [Updates & Rollbacks](Updates-and-Rollbacks) — keeping it current and safe
- [Theming](Theming) — making it yours
- [Wallpapers](Wallpapers) — the collection system

---

## Troubleshooting

- **The installer stopped with an error** — a QR code appears for reporting; the last log lines are shown. You can retry from the error screen.
- **You interrupted the installer** — just run `retroinstall` again; your answers are saved in `/tmp/retroinstall_state`.
- **First boot looks stuck** — the post-install can take a few minutes; the log is written to `/var/log/retrolinux-setup.log` (or `~/.retrolinux-setup.log`).
- **You want to start the install from scratch** — remove the saved state: `rm /tmp/retroinstall_state`.

For more background on the underlying technology, the [Arch Wiki installation guide](https://wiki.archlinux.org/title/Installation_guide), [BTRFS](https://wiki.archlinux.org/title/Btrfs), and [GRUB](https://wiki.archlinux.org/title/GRUB) pages are excellent references.
