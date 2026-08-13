# Network & Mirrors

These two steps make sure your system can **reach the internet** during and after installation — both where packages come from (mirrors) and how you connect (network).

---

## Step 15 · Mirror regions

Package **mirrors** are the servers your system downloads packages from. Choosing good mirrors near you makes installs and updates much faster.

The installer shows a searchable list of regions:

- **Select a region** — the mirror list is generated prioritizing servers in that region.
- **Leave empty** — auto-detection handles it.

You can also **add a custom mirror URL** (leave empty to skip), for example a trusted mirror you maintain. The format uses the standard Arch placeholders:

```
https://mirror.example.com/$repo/os/$arch
```

Your region and custom URL are stored (`MIRROR_REGIONS`, `CUSTOM_MIRRORS`) and passed to `archinstall`, which builds the final `/etc/pacman.d/mirrorlist`.

> [!TIP]
> Pick the region closest to you geographically for the fastest downloads.

<!-- SCREENSHOT: mirror region filter -->
<!-- SCREENSHOT: custom mirror URL input -->

---

## Step 16 · Network connectivity check

This step verifies your internet connection works, because packages, the AUR helper, and the RetroLinux repo are all downloaded during installation.

- If you are already connected, it moves straight on.
- If you are on **Wi-Fi**, the installer walks you through selecting your network and entering the password. Wrong passwords are retried (up to 5 attempts with a short pause between each).
- If you have **Ethernet**, it is detected and used automatically when present.

Your choice is stored as `NETWORK_TYPE` (`WiFi` or `Ethernet`) with the `WIFI_SSID` (and password), and reused by the chroot post-install stage to connect the freshly-installed system.

> [!NOTE]
> A working internet connection is required — without it the installer cannot download packages or set up the AUR helper.

<!-- SCREENSHOT: network connectivity check -->
<!-- SCREENSHOT: Wi-Fi network selection -->

---

## Related

- [Services](Installation-Services) — the next steps
- [Network & Wi-Fi](../cli-network) — managing connections after install
- [Arch Wiki: Mirror](https://wiki.archlinux.org/title/Mirrors), [Arch Wiki: Network configuration](https://wiki.archlinux.org/title/Network_configuration)
