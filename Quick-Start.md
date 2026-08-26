# Quick Start

Get your first findings in under five minutes. Pick your edition below. If you have not installed yet, see [Installation](Installation).

- [Burp extension](#burp-extension)
- [Browser extension](#browser-extension)
- [Desktop app](#desktop-app)

---

## Burp extension

### Fastest path: passive scanning

1. Load the extension (see [Installation](Installation#burp-suite-extension)). A **Secret Sifter** tab appears.
2. Open Burp's browser (or point your browser at Burp's proxy) and visit your target application.
3. As traffic flows through Burp, SecretSifter scans every response automatically.
4. View findings:
   - **Burp Professional:** Dashboard, Issue Activity.
   - **Any edition:** the **Secret Sifter, Bulk Scan** results table.

On load, SecretSifter also sweeps everything already in **Target, Site map**, so findings from earlier browsing show up right away.

### Bulk Scan (scan a list of URLs)

1. Open **Secret Sifter, Bulk Scan**.
2. Paste one URL per line into the URL box (or import a `.txt`, `.csv`, or `.har` file).
3. Choose a scan tier (start with **FULL**) and a thread count.
4. Click **Start Scan**.
5. Results populate the table live.
6. Export with **CSV**, **HTML Report**, or **HTML Report (per domain)**.

![Bulk Scan results populating live](images/02_bulk_scan_results.png)

The **HTML Report** is a single self-contained file you can hand to a client or attach to a ticket:

![Exported HTML report](images/03_html_report.png)

### Right-click rescan

In **Proxy, HTTP history** or **Repeater**, right-click any request and choose **Rescan for Secrets**. This expands to all site-map entries for the selected host.

![Right-click Rescan for Secrets](images/05_context_menu_rescan.png)

---

## Browser extension

1. Install the extension (see [Installation](Installation#browser-extension-chrome--firefox)).
2. Click the SecretSifter toolbar icon to open the popup.
3. Turn **Scanning** on. The status dot turns green.
4. Browse to your target application. SecretSifter scans the JavaScript, JSON, XML, and HTML the page loads, plus request headers.
5. The popup shows live counts (Critical, High, Medium) and how many JS, JSON, HTML, and request items were scanned.
6. Click **View All Findings (Cards)** to open the full results in a new tab.
7. For a live, per-request view, open the browser DevTools (F12) and select the **SecretSifter** tab.
8. Export results from the popup as **JSON**, **CSV**, or **HTML**, or export the scanned-URL list.

> Configure the CDN blocklist and suppressed key names from the extension's options page (the gear in the popup footer). See [Configuration](Configuration#browser-extension).

---

## Desktop app

1. Install and launch the Desktop app (Windows only, see [Installation](Installation#desktop-app-windows)).
2. On the **Scan** tab, paste one or more target URLs.
3. Click **Start Scan**.
4. Findings appear in the results table as the scan runs. Click a finding to see its request and response in the details panel.
5. Export a report from the results view (CSV, JSON, or HTML).

### Three ways to get traffic into the Desktop app

- **Direct scan:** paste URLs and scan them directly.
- **Browser Mode (Playwright crawler):** turn on Browser Mode to drive a real Chrome browser, capture everything the pages load, and follow in-app navigation. Useful for JavaScript-heavy single-page apps. See [Configuration](Configuration#desktop-app).
- **HAR import:** in your browser's DevTools, open **Network**, choose **Save all as HAR with content**, then in SecretSifter choose **Scan, Import HAR** and select the file. Every request and response in the HAR is scanned.
- **Embedded proxy:** start the built-in proxy (default `127.0.0.1:8888`), point your browser at it, and browse. See [Configuration](Configuration#embedded-proxy-desktop) for the one-time CA-certificate setup needed for HTTPS.
