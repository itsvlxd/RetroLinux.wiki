# Services

These steps enable the background services you may need: **Bluetooth**, **fingerprint**, **printing**, and **SSH**. Each is a simple yes/no (or a few options) — you can change all of them later with the `retro` CLI.

---

## Step 17 · Bluetooth

Enable the **Bluetooth service** if you use Bluetooth headphones, keyboards, mice, or other devices.

- **Enable** — Bluetooth is available out of the box.
- **Disable** — the service is not started; you can enable it later with `retro bluetooth`.

<!-- SCREENSHOT: bluetooth confirmation screen -->

---

## Step 18 · Fingerprint

Optionally enable **fingerprint authentication** for login and sudo.

- This requires a fingerprint reader on your hardware.
- If your hardware has no reader, leave it disabled — it would do nothing useful.

> [!NOTE]
> If enabled, `fprintd` is installed and PAM is configured so you can unlock with your fingerprint once you enroll one.

<!-- SCREENSHOT: fingerprint confirmation screen -->

---

## Step 19 · Printing (CUPS)

Enable the **CUPS printing service** to connect and manage printers.

- If you own a printer, enable it.
- If not, skip it — you can enable it later with `retro service` or `retro print`.

<!-- SCREENSHOT: printing service confirmation screen -->

---

## Step 20 · SSH

**SSH** lets you log into and manage this machine remotely. The installer asks several questions:

1. **Enable SSH?** — if no, this step ends.
2. **Port** — the port the SSH server listens on (default `22`). Pick something non-standard to reduce automated scans.
3. **Password login** — allow logging in with passwords.
4. **Public key login** — allow logging in with SSH keys.
5. **Root login** — whether the root account can log in over SSH.

> [!TIP]
> If you enable SSH, prefer **key-based** login and keep **root login disabled**. Passwords are brute-forceable; SSH keys are not. See the [SSH](../cli-ssh) page for details after install.

<!-- SCREENSHOT: SSH enable confirmation -->
<!-- SCREENSHOT: SSH port input -->
<!-- SCREENSHOT: SSH authentication options -->

---

## Related

- [Software Choices](Installation-Software) — the next steps
- [Bluetooth](../cli-bluetooth), [Fingerprint](../cli-fingerprint), [SSH](../cli-ssh), [Services](../cli-service)
- [Arch Wiki: Bluetooth](https://wiki.archlinux.org/title/Bluetooth), [Arch Wiki: CUPS](https://wiki.archlinux.org/title/CUPS), [Arch Wiki: OpenSSH](https://wiki.archlinux.org/title/OpenSSH)
