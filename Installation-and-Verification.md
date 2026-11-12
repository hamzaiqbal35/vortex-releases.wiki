# Installation & Verification

## Windows 10 / 11

### Option A: Installer (`Vortex Setup <version>.exe`)
1. Download `Vortex Setup <version>.exe` from **[Latest Releases](https://github.com/hamzaiqbal35/vortex-releases/releases/latest)**.
2. Run the installer.
3. If Windows Defender SmartScreen displays *"Windows protected your PC"*:
   * Because the installer is not signed with a commercial Authenticode certificate yet, Windows flags new open builds by default.
   * Verify the file's SHA-256 hash (see below), then click **More info** -> **Run anyway**.
4. Vortex installs locally, registers background desktop notification support, and launches cleanly.

### Option B: Portable (`Vortex <version>.exe`)
1. Download `Vortex <version>.exe`.
2. Move it to a folder of your choice and double-click to run — no admin install wizard required.

---

## Linux

### System Prerequisites
Install the required system libraries for Chromium, audio, and FFmpeg support:

* **Ubuntu / Debian / Mint / Pop!_OS:**
  ```bash
  sudo apt update && sudo apt install ffmpeg libnss3 libatk1.0-0 libasound2 -y
  ```
* **Arch / Manjaro:**
  ```bash
  sudo pacman -S ffmpeg nss atk alsa-lib
  ```
* **Fedora / RHEL:**
  ```bash
  sudo dnf install ffmpeg nss atk alsa-lib
  ```

### Option A: `.deb` Package (Ubuntu / Debian)
```bash
sudo apt install ./Vortex_<version>_amd64.deb
```

### Option B: `.AppImage` (Universal)
```bash
chmod +x Vortex-<version>.AppImage
./Vortex-<version>.AppImage
```

---

## Optional Python Dependencies (Document Conversion Only)

Audio, video, and image conversions inside **Converter** work out of the box using bundled FFmpeg. If you also want `.pdf` / `.docx` / `.odt` document conversions, install Python 3 along with:

```bash
pip install pypandoc pdf2docx docx2pdf
```

*(Note: on Windows, `docx2pdf` requires Microsoft Word to be installed locally.)*

---

## Verifying Downloads with SHA-256

Download `SHA256SUMS-windows.txt` or `SHA256SUMS-linux.txt` alongside your installer, then compare hashes:

### Windows (PowerShell)
```powershell
Get-FileHash ".\Vortex Setup <version>.exe" -Algorithm SHA256
Get-Content ".\SHA256SUMS-windows.txt"
```

### Linux (Bash)
```bash
sha256sum -c SHA256SUMS-linux.txt --ignore-missing
```

---

## Updates & Local Data Storage

* **Checking for Updates:** Open **Settings -> About Vortex, Runtime & Updates** and click **Check for Updates**. Vortex only checks GitHub Releases when you explicitly trigger it (no silent background telemetry).
* **Local Data & Database Directory:**
  * **Windows:** `%APPDATA%\Vortex` (`C:\Users\<YourUser>\AppData\Roaming\Vortex`)
  * **Linux:** `~/.config/Vortex`
  * SQLite schema upgrades automatically create versioned database backups (`.v<N>.bak`) inside the `database` folder before migrating.