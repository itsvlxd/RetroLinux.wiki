# Mirror regions

This step (Step 15) decides which servers your system downloads packages from. Choosing good mirrors near you makes installs and updates much faster.

---

## Step 15 · Mirror regions

Package **mirrors** are the servers your system downloads packages from. Choosing good mirrors near you makes installs and updates much faster.

The installer shows a searchable list of regions:

- **Select a region** — the mirror list is generated prioritizing servers in that region.
- **Leave empty** — auto-detection handles it.

<img src="assets/installation-select-mirror-region.png" width="800" alt="Mirror region filter" style="border-radius: 12px;">

You can also **add a custom mirror URL** (leave empty to skip), for example a trusted mirror you maintain. The format uses the standard Arch placeholders:

```
https://mirror.example.com/$repo/os/$arch
```

<img src="assets/installation-select-mirror-custom-region.png" width="800" alt="Custom mirror URL input" style="border-radius: 12px;">

Your region and custom URL are stored (`MIRROR_REGIONS`, `CUSTOM_MIRRORS`) and passed to `archinstall`, which builds the final `/etc/pacman.d/mirrorlist`.

> [!TIP]
> Pick the region closest to you geographically for the fastest downloads.

---

## Related

- [Arch Wiki: Mirrors](https://wiki.archlinux.org/title/Mirrors)

---

## Continue the walkthrough

**← Previous:** [Kernel & Bootloader](Installation-Kernel-Boot) · **Next →** [Services](Installation-Services)

[⬆ Back to the Installation overview](Installation)
