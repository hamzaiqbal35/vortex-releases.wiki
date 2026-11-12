# Welcome to Vortex

**Vortex** is a local-first desktop utility suite built for engineers, analysts, creators, and power users. It brings web scraping, technical SEO auditing, developer & network diagnostics, visual automation workflows, wireless LAN transfer, and local media/file utilities together in a single offline-capable desktop app.

---

## Quick Links

* **[Latest Release Downloads](https://github.com/hamzaiqbal35/vortex-releases/releases/latest)**
* **[Installation & Verification](Installation-and-Verification)** — Windows & Linux install steps, SmartScreen guidance, and SHA-256 checksums
* **[Modules & Toolkit Guide](Modules-and-Toolkit-Guide)** — Full breakdown of every Vortex module and keyboard shortcut
* **[Browser Extension Setup](Browser-Extension-Setup)** — Connect Chrome, Edge, or Brave to Vortex Queue
* **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** — Common setup fixes, data locations, and update behavior
* **[Report a Bug or Request a Feature](https://github.com/hamzaiqbal35/vortex-releases/issues)**

---

## Which File Should I Download?

From the **[Releases](https://github.com/hamzaiqbal35/vortex-releases/releases)** page, choose the file for your system:

| Platform | File Pattern | Notes |
| :--- | :--- | :--- |
| **Windows (Recommended)** | `Vortex Setup <version>.exe` | Standard Windows installer (Start Menu shortcut, uninstaller, supports auto-updates). |
| **Windows (Portable)** | `Vortex <version>.exe` | Single standalone executable — runs directly without installation. |
| **Linux (Debian / Ubuntu)** | `Vortex_<version>_amd64.deb` | System package for Ubuntu, Debian, Linux Mint, and Pop!_OS. |
| **Linux (Universal)** | `Vortex-<version>.AppImage` | Portable Linux image supporting built-in auto-updates. |
| **Checksums** | `SHA256SUMS-windows.txt` / `SHA256SUMS-linux.txt` | Optional cryptographic hashes to verify file integrity before running. |

---

## Core Design Principles

* **Local-First & Zero Mandatory Telemetry:** Your preferences, workflows, history, and SQLite database stay strictly on your machine. No user files or local audit targets are uploaded to Vortex servers.
* **Two Workspace Profiles:**
  * **Pro Core Suite (Default):** Keeps the sidebar focused on productivity, scraping, SEO, developer tools, automation, and file utilities.
  * **Full Personal Suite:** Unlocks `Toolbox`, `Internet Radio`, `Live Television`, and `CineMatch` — or toggle individual modules anytime in **Settings**.
* **Per-Module Fault Isolation:** Built-in error boundaries allow individual views to recover cleanly without closing running background tasks.