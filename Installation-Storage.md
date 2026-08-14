# Storage & Encryption

These two steps decide **where** RetroLinux goes (which disk) and **how** it protects your data (LUKS encryption).

---

## Step 11 · Disk selection

This is the most important step. You pick **which disk to install RetroLinux onto**.

- The installer lists all available disks with their size.
- Select one; if the disk already has partitions, you get a clear warning: **all data on this disk will be ERASED** to set up BTRFS. You must confirm "I understand, continue".

> [!WARNING]
> **This step erases everything on the selected disk.** Double-check the disk name and size before confirming. There is no undo.

If you decline the wipe confirmation, the installer goes back so you can pick a different disk.

The disk name is stored as `DISK_SELECTED` (for example `/dev/sda`) and used by the configuration step to build the partition layout.

<img src="assets/installation-select-install-disk.png" width="800" alt="Disk selection" style="border-radius: 12px;">
<img src="assets/installation-select-install-disk-wipe-confirm.png" width="800" alt="Disk wipe confirmation" style="border-radius: 12px;">

---

## Step 12 · Disk encryption (LUKS)

You can enable **LUKS encryption** to protect your data at rest, if your laptop is stolen, the drive contents stay unreadable without the password.

### Enable or skip

- **Enable** — you will be asked for a password and an iteration time (below).
- **Disable** — no disk encryption; the installer proceeds without it.

> [!TIP]
> Encryption is strongly recommended, especially on laptops. If you encrypt, you must enter this password at every boot before the system starts.

<img src="assets/installation-setup-luks.png" width="800" alt="LUKS encryption confirmation" style="border-radius: 12px;">

### Password

If you already created a user password, the installer offers to **reuse the same password** for LUKS, or you can set a **separate LUKS password**. A separate one is more secure (your encryption key is not tied to your login), but you then have two passwords to remember.

<img src="assets/installation-setup-luks-password.png" width="800" alt="LUKS password input" style="border-radius: 12px;">

### Iteration time

This is how long the key derivation takes on boot:

| Value | Trade-off |
|-------|-----------|
| `1000 ms` | Fastest boot, least secure |
| `5000 ms` | Balanced (default) |
| `60000 ms` | Most secure, slowest boot |

Higher values make brute-forcing the password harder, at the cost of a slower boot. The stored value is used as `iter_time` for `archinstall` and shown in the final summary.

<img src="assets/installation-setup-luks-key-iteration-time.png" width="800" alt="LUKS iteration time selection" style="border-radius: 12px;">

---

## Related

- [Kernel & Bootloader](Installation-Kernel-Boot) — the next steps
- [Disk & Storage](../cli-disk) — disks, SMART, mounting after install
- [Arch Wiki: Data-at-rest encryption](https://wiki.archlinux.org/title/Data-at-rest_encryption)
