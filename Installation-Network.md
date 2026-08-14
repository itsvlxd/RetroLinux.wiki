# Network setup

This step (Step 24) makes sure your machine can **reach the internet** during installation, because packages, the AUR helper, and the RetroLinux repo are all downloaded while installing.

---

## Step 24 · Network setup

The installer first asks which type of connection you want to use:

- **WiFi** — the installer checks for a wireless adapter, then walks you through selecting your network and entering the password. Wrong passwords are retried (up to 5 attempts with a short pause between each).
- **Ethernet** — the installer brings the wired interface up and verifies you have connectivity.

<img src="assets/installation-select-network-type.png" width="800" alt="Network type selection" style="border-radius: 12px;">

For **WiFi**, you pick your network and enter its password:

<img src="assets/installation-select-network-wifi.png" width="800" alt="Wi-Fi network selection" style="border-radius: 12px;">
<img src="assets/installation-select-network-wifi-password.png" width="800" alt="Wi-Fi password input" style="border-radius: 12px;">

Your choice is stored as `NETWORK_TYPE` (`WiFi` or `Ethernet`) with the `WIFI_SSID` (and password), and reused by the chroot post-install stage to connect the freshly-installed system.

> [!NOTE]
> A working internet connection is required, without it the installer cannot download packages or set up the AUR helper.

---

## Related

- [Mirror regions](Installation-Mirrors) — where packages come from
- [Network & Wi-Fi](../cli-network) — managing connections after install
- [Arch Wiki: Network configuration](https://wiki.archlinux.org/title/Network_configuration)

---

## Continue the walkthrough

**← Previous:** [Software Choices](Installation-Software) · **Next →** [Config & After](Installation-Config)

[⬆ Back to the Installation overview](Installation)
