# Troubleshooting and FAQ

Jump to your edition, or read the [FAQ](#faq) at the end.

- [Burp extension](#burp-extension)
- [Browser extension](#browser-extension)
- [Desktop app](#desktop-app)
- [FAQ](#faq)

---

## Burp extension

### The extension does not load

- Confirm Burp Suite is version 2024.7 or later.
- Open **Extensions, Output** and check for error messages.
- Make sure you loaded the shadow JAR (`secretsifter-mcp-*.jar` or `secretsifter-store-*.jar`), not a plain compile output.

### No findings appear for a secret I know is there

- Set **Settings, Scan tier** to **FULL** for maximum coverage.
- Confirm the response actually flows through Burp's proxy.
- For JavaScript-heavy single-page apps, use **Bulk Scan** with **Follow script-src** and **Follow webpack chunks** enabled, or browse the target through Burp's browser and then use **Scan Site Map**.
- For secrets in request headers (for example `App_key`), confirm **Scan request headers** is enabled.

### Burp slows down during passive scanning

- Switch the scan tier to **FAST**.
- Expand the CDN blocklist to skip high-volume analytics traffic.
- Turn off PII detection if you do not need it.

### Findings show in the Bulk Scan table but not in the Dashboard

Dashboard, Issue Activity requires Burp **Professional**. In Community Edition, findings are available in the Bulk Scan table and in the HTML/CSV export.

### AI Triage All is greyed out

- Requires Burp **Professional** with AI features enabled.
- Go to **Settings, AI** and make sure **Disable AI features** is unchecked.
- Reload the extension; the button becomes active on the next load.

### Headless Browse does nothing / Chrome not found

- Make sure Chrome or Chromium is installed and on your `PATH`.
- Check **Extensions, Output** for a "Chrome/Chromium not found" message.
- Confirm Burp is listening on the configured proxy port; Headless Browse routes all traffic through it.

---

## Browser extension

### Scanning is on but I see no findings

- Confirm the **Scanning** toggle is on (green status dot) for the current tab.
- The site may serve everything from hosts in the CDN blocklist; review the blocklist on the options page.
- Reload the page after enabling scanning so the extension observes the responses.

### The Firefox add-on disappeared after restart

Temporary add-ons loaded through `about:debugging` are removed on restart. Reload it (see [Installation](Installation#install-in-firefox-temporary-add-on)).

### Chrome shows a "started debugging this browser" banner

The Chrome edition uses the debugger interface to observe responses. The banner is expected while scanning is on. Turning **Scanning** off removes it.

---

## Desktop app

### Windows SmartScreen blocks the installer

Click **More info**, then **Run anyway**. The app installs per-user and does not require admin rights.

### There is no macOS or Linux Desktop app

The Desktop edition is Windows-only. On macOS or Linux, use the [Burp extension](Installation#burp-suite-extension) or the [browser extension](Installation#browser-extension-chrome--firefox).

### An agent cannot connect to the MCP server (`/mcp` shows nothing or "failed")

- Confirm **Settings, AI / MCP** shows the server running.
- Use the exact URL, port, transport, and token shown in Settings (use the "Copy CLI Command" button). Port and transport can differ between builds.
- Token must match exactly on both sides. Regenerate it, update the agent config, and reconnect.
- If the port is in use, change it in Settings and re-add the server with the new port.
- Restart the agent (Claude Desktop reads MCP config only at startup; quit fully and reopen).

### A scan completes but finds nothing

- Check the scan tier; FAST only runs anchored rules and URL credentials. Use FULL for the deepest scan.
- Make sure the target domain is not in the CDN blocklist.
- For single-page apps, enable Browser Mode so the Playwright crawler loads dynamic resources.

### Custom rules are not triggering

- Confirm the rules are saved and custom rules are enabled.
- Check the format: `RuleName | regex | severity`, with spaces around the pipes.
- Test the regex in a Java-flavor tester; invalid patterns are silently skipped.
- Write `\b`, not `\\b`; do not double-escape in the text area.
- The value may be caught by noise filters (all digits, all lowercase, short pure-hex, placeholder-like). Add the key name to the Key Name Allowlist to force it through.

### HTTPS pages are not captured through the embedded proxy

- Import the exported CA certificate into your browser's trusted-root store, and point the browser's HTTP and HTTPS proxy at `127.0.0.1:8888`.
- HSTS-preloaded sites refuse the per-host certificate even after import. Use direct scan, Browser Mode, or HAR import for those.

---

## FAQ

**Is SecretSifter free and open source?**
The Burp edition is open source under the MIT License: free to use, modify, and distribute. The browser and desktop editions are free to use but are distributed separately.

**Does it send my data anywhere?**
No, not by default. There is no telemetry and no update check. The only outbound calls are ones you explicitly trigger: fetching URLs you scan, and (if you enable it) sending findings to an AI provider you configured. See [AI Triage](AI-Triage#privacy-and-data-handling).

**How is this different from a repo or CI secret scanner?**
Those scan source code. SecretSifter scans what the running application actually serves to a client at runtime: JS bundles, JSON/XML responses, HTML, SSR state blobs, and request headers. Use both; they cover different blind spots. See [How It Works](How-It-Works).

**Why did it skip something that looks like a secret?**
SecretSifter applies the replay-authority criterion: a value is reported only if replaying it grants access or authority the holder did not already have. Public client IDs, analytics keys, and similar public identifiers are intentionally suppressed. See [How It Works](How-It-Works#the-replay-authority-criterion).

**How many rules ship built in?**
134 anchored high-confidence rules plus 52 context-gated patterns, plus heuristic scanners at the FULL tier. You can add your own; see [Detection Rules](Detection-Rules).

**Does AI Triage replace the detection rules?**
No. AI Triage is analyst-assist and optional. The deterministic rules always drive detection; AI Triage only helps you sort findings that were already produced.

**Which edition should I use on macOS?**
The Burp extension or the browser extension. The Desktop app is Windows-only.

**Where do I report a bug or request a rule?**
See [Contributing](Contributing).
