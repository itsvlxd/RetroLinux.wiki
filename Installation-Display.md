# Display

This step (Step 10) asks about your monitor so the installer can pick sensible defaults for both the boot screen and the desktop. There are two parts: the **aspect ratio** and the **resolution**.

---

## Step 10 · Display settings

### 1. Aspect ratio

Pick the shape of your monitor:

- **16:9 (Widescreen)** — the most common, covers almost all TVs and modern monitors.
- **16:10 (Productivity)** — common on laptops and some business monitors; a bit taller.
- **21:9 (Ultrawide)** — ultrawide monitors, good for gaming and multitasking.
- **4:3 (Legacy)** — older square-ish monitors.
- **Custom (Enter manually)** — type any ratio you like (for example `32:9` for a super-ultrawide).

This narrows down the resolution list to only options that fit your screen.

<img src="assets/installation-config-monitor-ratio.png" width="800" alt="Aspect ratio selection" style="border-radius: 12px;">

### 2. Resolution

Based on your aspect ratio, the installer shows a list of matching resolutions, plus **Auto (Detect from system)**. If the installer detected actual modes from your hardware, those appear at the top as "Detected: …".

- Choose your monitor's **native resolution** for the sharpest image (the label shows the common name, e.g. *Full HD*, *QHD*, *4K UHD*).
- Choose **Auto (Detect from system)** to let the installer figure it out.
- Choose **Custom** to type a resolution manually (for example `1920x1080`).

Whatever you pick is stored as `BOOT_VIDEO_GRUB` and reused later in the **GRUB** step, so your boot menu and desktop share the same resolution.

> [!TIP]
> If you are unsure, pick your monitor's native resolution or **Auto**. You can always change it later with `retro display` or in Settings.

<img src="assets/installation-config-monitor-res.png" width="800" alt="Resolution selection" style="border-radius: 12px;">

---

## Related

- [Kernel & Bootloader](Installation-Kernel-Boot) — where this resolution is reused for GRUB
- [Display & Monitors](../cli-display) — changing resolution after installation

---

## Continue the walkthrough

**← Previous:** [Localization](Installation-Localization) · **Next →** [Storage & Encryption](Installation-Storage)

[⬆ Back to the Installation overview](Installation)
