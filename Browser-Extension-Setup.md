# Browser Extension Setup (Chrome / Edge / Brave / Opera)

The bundled Vortex Browser Extension lets you send URLs, media links, and right-click downloads directly from your browser into the Vortex Queue over local loopback (`127.0.0.1:18392`).

## Installation Steps

1. Open **Vortex** -> **Settings** -> **Browser Extension & Clipboard**.
2. Click **Open Extension Folder** to reveal `extensions/vortex-download-manager`.
3. In your Chromium-based browser, open:
   * Chrome / Brave: `chrome://extensions`
   * Microsoft Edge: `edge://extensions`
4. Toggle **Developer mode** ON (usually top-right).
5. Click **Load unpacked** and select the `vortex-download-manager` folder.
6. Pin the Vortex icon to your browser toolbar.

## Usage & Tips

* Right-click any supported link or media page and select **"Download with Vortex"**.
* Enable **Clipboard Watcher** in Vortex Settings if you also want copied URLs detected automatically while Vortex is running.
* If Vortex is closed when you click a link in the browser, the extension falls back gracefully instead of silently failing.