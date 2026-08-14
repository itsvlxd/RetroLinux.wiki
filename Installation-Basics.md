# Installation Basics

The first three questions are about the *shape* of your installation: how much gets installed, which release you run, and who owns your configuration.

---

## Step 1 · Installation type

The installer asks whether you want a **Complete** or **Minimal** install.

- **Complete install** — installs all available modules: desktop tools, utilities, themes, wallpapers, and full system integration. Best for new setups where you want everything ready to go.
- **Minimal install** — installs only the core system: essential services, package management, and basic desktop functionality. A lightweight starting point if you prefer to add things yourself later.

> Both install the exact same base system. The only difference is which optional modules get included on top.

<img src="assets/installation-select-type.png" width="800" alt="Installation type selection" style="border-radius: 12px;">

---

## Step 2 · Release branch

Next, pick which branch of RetroLinux you want to run:

- **Stable (`main`)** — tested, stable releases only. Best for everyday use.
- **Rolling (`develop`)** — the latest development changes, updated continuously. Best for testing and for following along with active development.

> [!NOTE]
> Stable releases ship on `main` and are the recommended choice for everyday use. Choose `develop` if you want the newest changes as soon as they land, at the cost of occasionally running into rough edges.

Your choice is saved as the `RETRO_BRANCH` variable and used later when the RetroLinux repo is deployed to `/opt/retrolinux`.

<img src="assets/installation-select-release-branch.png" width="800" alt="Release branch selection" style="border-radius: 12px;">

---

## Step 3 · Ricing mode

This controls how your desktop configuration is managed after install:

- **Managed mode (recommended)** — your config files are **symlinks** to the RetroLinux repository. You customize via `retro` CLI variables and the Settings app, and updates flow straight into your configs.
- **Manual mode** — config files are **copied** to your system. You edit them freely, and updates will never overwrite your changes. You manage your own customizations.

> The mental model: *Managed* = the repo owns your config; *Manual* = you own it.

<img src="assets/installation-select-ricing-mode.png" width="800" alt="Ricing mode selection" style="border-radius: 12px;">

---

## Related

- [Theming](../Theming) — what managed/manual ricing means once you're installed

---

## Continue the walkthrough

**Next →** [User Accounts](Installation-Accounts)

[⬆ Back to the Installation overview](Installation)
