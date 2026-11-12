# Modules & Toolkit Guide

Press **`Ctrl + K`** (or **`Cmd + K`**) anywhere in Vortex to open the **Command Palette** and jump straight to any module, legacy alias (`"web scraper"` -> CrawlDeck, `"seo"` -> RankPulse), or sub-tool.

---

## Overview & Productivity

* **Dashboard (`System Overview`):** Displays active jobs, failed tasks, processed totals, enabled workflows, TimeBlock hours, file-type breakdown charts, and timeline filters (`Last 7 Days`, `Last 30 Days`, `Last 90 Days`, `All Time`, `Custom Date`).
* **Settings:** Configure download/workflow/OmniDrop directories, parallel download chunking, browser extension integration, Clipboard Watcher, Hardware GPU Acceleration, Startup & Tray behavior, Desktop Notifications + Test Alert, UI Scale, Workspace Profile (`Pro Core` vs `Full Suite`), and manual updates.

---

## Data Extraction & Technical SEO

* **CrawlDeck (Dual-Engine Visual Web Scraper):**
  * Automatically uses fast static HTTP parsing (`Cheerio`) and escalates to headless Chromium rendering for dynamic SPAs (`React`, `Next.js`, `Vue`) and infinite-scroll feeds.
  * Includes `Auto-Detect Schema`, `Inspect Page` DOM/OpenGraph viewer, regex & CSS field transforms, 5 built-in presets, interactive media lightbox, direct handoff to **Queue** or **CSV Cleaner**, and exports to `CSV` (UTF-8 BOM), `JSON`, `NDJSON`, and `Markdown`.
* **RankPulse (9-Workstation Technical SEO & AI-Readiness Workbench):**
  * Runs 100% locally against live websites or private `http://localhost` / Docker / staging targets (with a 10 MB response cap).
  * Workstations: Technical Auditor (`0–100` score), Focus Keyphrase Studio, SERP & Social Card Preview, Heading Hierarchy Tree, Schema.org JSON-LD Validator & Generator, `robots.txt` & XML Sitemap Auditor (including AI crawler simulation), Broken Link & Redirect Spider, AI/LLM Search Readiness (GEO), and Master SEO Playbook.
  * Exports audit reports to `HTML`, `Markdown`, `CSV`, and `JSON`.
* **CSV Cleaner:** Cleans preamble rows, performs column-keyed deduplication (`Title + Artist` smart defaults), supports inline cell editing and 100-row paginated search, and exports clean CSVs.

---

## Developer, Network & Automation

* **DevStation:** Multi-tab operations studio containing:
  * **Network & Systems:** Wi-Fi LAN Sentinel & vendor OUI lookup, DNS Record Visualizer (`A`, `AAAA`, `MX`, `TXT`, `CNAME`, `NS`, `SOA`, `PTR`), Ping Telemetry sparklines, IPv4 CIDR/Subnet Calculator, TCP Port Prober + localhost PID inspector, Multi-Port Range Scanner, and SSL/TLS X.509 Certificate Inspector.
  * **Developer Formats:** JSON Formatter/Minifier, offline Zero-Leakage JWT Debugger, Regex Sandbox, HTTP Request Repeater, Payload/Obfuscation Studio, Cyber Decoder & AES-256-GCM Cipher Workbench, and UNIX Cron Visualizer.
  * **Security & Telemetry:** Streaming multi-file checksums (`MD5`, `SHA-1`, `SHA-256`, `SHA-512`), OWASP Security Headers Linter (`A+` to `F`), Hash Format Identifier, UUID/Secret/Diceware Generator, offline Ed25519/RSA SSH Key Pair Generator, Password Entropy Analyzer, and live CPU/RAM/LAN hardware monitors.
* **Workflows (Visual Automation Builder):** Drag-and-drop node editor chaining 14 node types (`Import CSV`, `URL Fetcher`, `Clean Duplicates`, `Smart Match`, `yt-dlp Downloader`, `Folder Scanner`, `Filter Files`, `Limit Node`, `File Renamer`, `Batch Converter`, `Video Compressor`, `Move / Copy Files`, `Metadata Writer`, `Organize Files`), with SQLite persistence and portable `.json` workflow import/export.

---

## Downloading, Sharing & Media Library

* **Queue:** 8-chunk parallel segmented HTTP downloads, native BitTorrent/Magnet swarm support, resilient playlist downloads, social media asset extraction, keyboard range selection (`Shift + Click`, `Shift + ↑ / ↓`), and **Send Selected to Phone**.
* **OmniDrop:** Zero-app wireless LAN/hotspot transfers via QR code with rotatable Security PIN pairing, live device list, on-the-fly folder ZIP streaming, shared clipboard with lockable history, and configurable receive directory.
* **Library Sync & Match Engine:** Imports Shazam/Spotify CSV exports or public playlist links, scores search matches against your confidence threshold, enriches metadata, and dispatches tracks to the Queue.
* **History:** Searchable archive of completed items filterable by category (`All`, `Audio`, `Video`, `Image`, `Document`, `Torrent`) with direct phone transfer via OmniDrop.

---

## Local File Utilities

* **Converter:** FFmpeg conversions across audio (`mp3`, `wav`, `flac`, `ogg`, `aac`), video (`mp4`, `mkv`, `webm`, `avi`, `mov`), and images (`jpg`, `png`, `webp`, `gif`, `svg`, `ico`, `tiff`), plus optional Python document bridges (`docx`, `pdf`, `odt`, `txt`).
* **Compressor:** Image downscaling/compression and multi-threaded FFmpeg video compression presets.
* **Splitter:** Header-preserving CSV Row Splitter and Folder Batch Splitter.
* **Batch Process:** Live side-by-side bulk file renamer with Regex Find & Replace, Prefix/Suffix, Casing, Extension Overrides, and Sequential Counters.
* **Metadata:** Bulk ID3/tag editor and embedded cover artwork manager for `.mp3`, `.flac`, `.m4a`, `.wav`, and `.ogg` files.
* **Duplicate Finder:** Offline byte-level SHA-256 duplicate file scanner with cancel support and reclaimable storage totals.

---

## Optional Modules (`Full Personal Suite` or Toggle in Settings)

* **Toolbox:** Unit Converters & Radix Helpers, Nerdamer CAS Scientific Calculator + 2D KaTeX Graphing, Financial Markets (optional API keys in Settings), Chrono NLP TimeBlock Calendar + Focus Timers, and Bulk Meme Generator + Morse Code Audio Synthesizer.
* **Internet Radio:** Curated & global station streaming with background Audio Mutex support.
* **Live Television:** Global channel streams and custom `.m3u8` HLS playlist editor with Picture-in-Picture (PiP).
* **CineMatch (Experimental):** Media catalog search and player with subtitle/audio sync tools and automated `.stream-cache` cleanup on exit. *(Users are solely responsible for verifying authorization and legal access rights to any third-party URLs or streams.)*