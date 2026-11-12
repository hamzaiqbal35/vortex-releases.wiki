# Troubleshooting & FAQ

### Windows shows "Windows protected your PC" (SmartScreen)
The installer is currently unsigned. Verify your download against `SHA256SUMS-windows.txt` using PowerShell (`Get-FileHash`), then click **More info** -> **Run anyway**.

### Clicking the Vortex icon doesn't open a second window
Vortex enforces a single-instance lock so two processes do not fight over loopback port `18392` or the SQLite database. Launching Vortex again brings the existing or tray-minimized window back to focus.

### Where are my settings, workflows, and downloaded history stored?
* **Windows:** `%APPDATA%\Vortex`
* **Linux:** `~/.config/Vortex`

Database migrations automatically save `.v<N>.bak` snapshots inside the `database` folder before modifying tables.

### Black screen, flickering, or GPU glitches on older graphics drivers
Open **Settings**, toggle **Hardware GPU Acceleration** off, and restart Vortex. The preference is saved in `boot-flags.json` and applied before Chromium initializes.

### Document conversions (`.pdf` / `.docx`) in Converter fail
FFmpeg handles audio, video, and image formats automatically, while document formats rely on local Python 3 bridges. Run:
```bash
pip install pypandoc pdf2docx docx2pdf
```
On Windows, `docx2pdf` also requires Microsoft Word to be installed.

### How do I check for updates?
Open **Settings -> About Vortex, Runtime & Updates** and click **Check for Updates**. Vortex does not auto-poll in the background without your action.

### Still stuck?
Open an issue on the **[Vortex Releases Issue Tracker](https://github.com/hamzaiqbal35/vortex-releases/issues)** and include:
1. Your OS & version (e.g., Windows 11, Ubuntu 24.04)
2. Your Vortex version (shown in **Settings -> About** or the status bar)
3. Exact steps to reproduce or screenshots of the error