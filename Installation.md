# Installation

SecretSifter has three editions. Install the one that fits how you work. Each section below is self-contained, so jump straight to your edition.

- [Burp Suite extension](#burp-suite-extension)
- [Browser extension (Chrome / Firefox)](#browser-extension-chrome--firefox)
- [Desktop app (Windows)](#desktop-app-windows)

> **Which edition should I pick?**
> On macOS or Linux, use the **Burp extension** or the **browser extension**. The standalone Desktop app is **Windows-only** (see the note in the Desktop section). All three share the same detection engine.

---

## Burp Suite extension

### Prerequisites

| Item | Requirement |
|---|---|
| SecretSifter | Burp edition **v1.0.3** (latest release) |
| Burp Suite | Professional or Community, version 2024.7 or later |
| Java | 17 or later (bundled with Burp, nothing to install separately) |
| OS | macOS (Intel or Apple Silicon), Windows (x64), or Linux |

> **Community Edition note:** the automatic passive-scan check requires Burp Suite **Professional**. Every other feature (Bulk Scan, right-click rescan, sitemap sweep, proxy handler, reports) works in Community Edition. In Community, findings appear in the SecretSifter Bulk Scan table and in the exported reports rather than in Dashboard, Issue Activity.

### Choose your JAR

SecretSifter ships more than one JAR. Pick one:

| JAR | Use when |
|---|---|
| `secretsifter-bapp-*.jar` | You installed from the Burp BApp Store |
| `secretsifter-store-*.jar` | You downloaded from GitHub and do not need the MCP bridge |
| `secretsifter-mcp-*.jar` | You want the local MCP bridge for AI-agent integration (see [MCP Integration](MCP-Integration)) |

### Option A: install from the BApp Store

1. Open Burp Suite.
2. Go to the **Extensions** tab, then **BApp Store**.
3. Search for **Secret Sifter**.
4. Click **Install**. Burp downloads and loads it automatically.
5. A **Secret Sifter** tab appears in the main tab bar.

### Option B: install a downloaded JAR

1. Download the JAR you chose above from the Releases page.
2. Open Burp Suite and go to the **Extensions** tab, then **Installed**.
3. Click **Add**.
4. Set **Extension type** to **Java**.
5. Click **Select file** and browse to the downloaded JAR.
6. Click **Next**. The extension loads and a **Secret Sifter** tab appears.

If nothing appears, open **Extensions, Output** and check for errors. See [Troubleshooting](Troubleshooting-FAQ).

---

## Browser extension (Chrome / Firefox)

The browser extension scans the responses and requests your browser receives as you visit pages. It runs entirely locally.

### Prerequisites

| Item | Requirement |
|---|---|
| Chrome | A recent Chromium-based browser (Chrome, Edge, Brave) |
| Firefox | Version 116 or later |

### Install in Chrome (unpacked)

1. Download or clone the extension so you have the `chrome/` folder on disk (it contains `manifest.json`).
2. Open Chrome and go to `chrome://extensions`.
3. Turn on **Developer mode** (toggle in the top-right corner).
4. Click **Load unpacked**.
5. Select the `chrome/` folder.
6. The SecretSifter icon appears in the toolbar. Pin it for easy access.

### Install in Firefox (temporary add-on)

1. Download or clone the extension so you have the `firefox/` folder on disk.
2. Open Firefox and go to `about:debugging`.
3. Click **This Firefox** in the left sidebar.
4. Click **Load Temporary Add-on**.
5. Select the `firefox/manifest.json` file inside the `firefox/` folder.
6. The SecretSifter icon appears in the toolbar.

> A temporary add-on is removed when Firefox restarts; reload it the same way after a restart. For a permanent install, use the signed build from the project's Firefox Add-ons listing when available.

### First launch

Click the SecretSifter toolbar icon to open the popup, then turn **Scanning** on. See [Quick Start](Quick-Start#browser-extension).

---

## Desktop app (Windows)

> **Platform support:** the standalone Desktop app is **Windows-only** (Windows 10 or 11, x64). There is no macOS or Linux Desktop build. On macOS or Linux, use the Burp extension or the browser extension instead.

### Prerequisites

| Item | Requirement |
|---|---|
| OS | Windows 10 or 11 (x64) |
| Disk | About 500 MB free |
| Admin rights | Not required (installs per-user) |
| Java | Bundled. No separate JRE needed. |
| Chrome | Recommended for Browser Mode, but optional (falls back to a bundled Chromium or system Edge) |

### Install

1. Download the Windows installer (`SecretSifter-<version>-Setup.exe`) from the latest release.
2. Double-click the installer.
3. If Windows SmartScreen appears, click **More info**, then **Run anyway**.
4. The app installs per-user to `%LOCALAPPDATA%\SecretSifter` and creates Start menu and (optionally) Desktop shortcuts.
5. Launch **SecretSifter** from the Start menu.

### First scan

On the **Scan** tab, paste a URL and click **Start Scan**. See [Quick Start](Quick-Start#desktop-app).

### Optional: enable the REST / MCP interface

The Desktop app can expose a local REST API and an MCP server for automation and AI-agent workflows. Both are **off by default** and bind to localhost only. See [MCP Integration](MCP-Integration#desktop-edition).
