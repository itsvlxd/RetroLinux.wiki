# Services

These steps enable the background services you may need: **Bluetooth**, **fingerprint**, **printing**, and **SSH**. Each is a simple yes/no (or a few options), you can change all of them later with the `retro` CLI.

---

## Step 16 · Bluetooth

Enable the **Bluetooth service** if you use Bluetooth headphones, keyboards, mice, or other devices.

- **Enable** — Bluetooth is available out of the box.
- **Disable** — the service is not started; you can enable it later with `retro bluetooth`.

<img src="assets/installation-setup-bluetooth.png" width="800" alt="Bluetooth service prompt" style="border-radius: 12px;">

---

## Step 17 · Fingerprint

Optionally enable **fingerprint authentication** for login and sudo.

- This requires a fingerprint reader on your hardware.
- If your hardware has no reader, leave it disabled, it would do nothing useful.

> [!NOTE]
> If enabled, `fprintd` is installed and PAM is configured so you can unlock with your fingerprint once you enroll one.

<img src="assets/installation-setup-fingerprint.png" width="800" alt="Fingerprint authentication prompt" style="border-radius: 12px;">

---

## Step 18 · Printing (CUPS)

Enable the **CUPS printing service** to connect and manage printers.

- If you own a printer, enable it.
- If not, skip it, you can enable it later with `retro service` or `retro print`.

<img src="assets/installation-setup-cups-printing.png" width="800" alt="CUPS printing service prompt" style="border-radius: 12px;">

---

## Step 19 · SSH

> [!NOTE]
> ### What is SSH?
>
> **SSH** (Secure Shell) is a protocol for securely logging into and managing a computer over a network. The name comes from the original tool that replaced insecure remote shells: instead of sending your password and commands as plain text over the wire, SSH encrypts everything between your machine and the remote one. It lets you open a terminal on another computer as if you were sitting in front of it, no matter where it is — a laptop on the same Wi-Fi, a server in a data center, or a machine behind a firewall.
>
> SSH works in two parts on your machine: the **server** (`sshd`) listens for incoming connections so you can log in from elsewhere, and the **client** (`ssh`) is what you type into when you connect out to another machine. Enabling the SSH service below makes your computer reachable remotely.

The installer asks several questions:

1. **Enable SSH?** — if no, this step ends.

   <img src="assets/installation-setup-ssh.png" width="800" alt="SSH enable prompt" style="border-radius: 12px;">

2. **Port** — the port the SSH server listens on (default `22`). Pick something non-standard to reduce automated scans.

   <img src="assets/installation-setup-ssh-port.png" width="800" alt="SSH port input" style="border-radius: 12px;">

3. **Password login** — allow logging in with passwords.

   <img src="assets/installation-setup-ssh-password-login.png" width="800" alt="SSH password login prompt" style="border-radius: 12px;">

4. **Public key login** — allow logging in with SSH keys.

   <img src="assets/installation-setup-ssh-auth-key.png" width="800" alt="SSH key authentication prompt" style="border-radius: 12px;">

5. **Root login** — whether the root account can log in over SSH.

   <img src="assets/installation-setup-ssh-root-login.png" width="800" alt="SSH root login prompt" style="border-radius: 12px;">

> [!TIP]
> If you enable SSH, prefer **key-based** login and keep **root login disabled**. Passwords are brute-forceable; SSH keys are not. See the [SSH](../cli-ssh) page for details after install.

---

## Related

- [Bluetooth](../cli-bluetooth), [Fingerprint](../cli-fingerprint), [SSH](../cli-ssh), [Services](../cli-service)
- [Arch Wiki: Bluetooth](https://wiki.archlinux.org/title/Bluetooth), [Arch Wiki: CUPS](https://wiki.archlinux.org/title/CUPS), [Arch Wiki: OpenSSH](https://wiki.archlinux.org/title/OpenSSH)

---

## Continue the walkthrough

**← Previous:** [Mirror Regions](Installation-Mirrors) · **Next →** [Software Choices](Installation-Software)

[⬆ Back to the Installation overview](Installation)
