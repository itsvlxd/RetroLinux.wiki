# User Accounts

These three steps set up the people who use the machine: your daily account, the root administrator account, and the computer's name on the network.

---

## Step 4 · User account

This creates the account you will log in with every day.

1. **Username** — your login name. Lowercase letters, numbers, and underscores only (for example `alex` or `alex_2`). This becomes your home folder name (`/home/alex`) too.

   <img src="assets/installation-setup-your-user.png" width="800" alt="Username input" style="border-radius: 12px;">

2. **Password** — create one and confirm it. It must not be empty, and the two entries must match. This is the password you type at login, so make it something you can remember but that is not trivial.

   <img src="assets/installation-setup-user-password.png" width="800" alt="Password input" style="border-radius: 12px;">

3. **Sudo access** — whether your user gets `sudo` (administrator) rights. Enable this unless you have a specific reason not to, almost everything RetroLinux does after install (`retro setup`, `retro --update`, installing packages) needs sudo.

   <img src="assets/installation-setup-user-sudo.png" width="800" alt="Sudo access prompt" style="border-radius: 12px;">

---

## Step 5 · Root password

The **root** account is the system administrator account, the most powerful account on the machine. You have two choices:

- **Use the same password as your user** — convenient, but less secure. If an attacker gets your user password, they also have root.
- **Enter a different root password** — recommended. Keep this one safe; you need it for emergency recovery (for example booting into single-user mode or repairing the system).

> [!TIP]
> On a normal day you will almost never type the root password directly, you use `sudo` with your user password instead. The root password is your emergency key.

<img src="assets/installation-setup-user-root-pwd.png" width="800" alt="Root password prompt" style="border-radius: 12px;">

---

## Step 6 · Hostname

The **hostname** is your computer's name on the network, what other machines call it, and what your terminal prompt shows. The default is `retrolinux`.

You can pick anything you like, but stick to letters, numbers, dashes, and underscores (for example `my-laptop`, `gaming-rig`, `retro-pc`). It is used for SSH, network discovery, and logs.

<img src="assets/installation-setup-hostname.png" width="800" alt="Hostname input" style="border-radius: 12px;">

---

## Related

- [Users](../cli-users) — managing users after installation

---

## Continue the walkthrough

**← Previous:** [Installation Basics](Installation-Basics) · **Next →** [Localization](Installation-Localization)

[⬆ Back to the Installation overview](Installation)
