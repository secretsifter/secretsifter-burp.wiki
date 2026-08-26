# Configuration

This page lists the settings for each edition and what they do. Defaults are shown where known. For rule-writing, see [Detection Rules](Detection-Rules).

- [Common concepts](#common-concepts)
- [Burp extension settings](#burp-extension-settings)
- [Browser extension settings](#browser-extension-settings)
- [Desktop app settings](#desktop-app-settings)

---

## Common concepts

- **Scan tier** (FAST / LIGHT / FULL): trades speed for coverage. See [How It Works](How-It-Works#scan-tiers).
- **Entropy threshold:** minimum Shannon entropy (bits per character) for the high-entropy scanner. Default `3.5`. Lower it to catch more, raise it to reduce noise.
- **CDN blocklist:** hostnames whose responses are skipped entirely (analytics, ad networks, third-party UI libraries). Substring match, so `example.com` also matches `cdn.example.com`.
- **Key name blocklist:** substring patterns; a finding whose key name matches is suppressed.
- **Key name allowlist:** substring patterns; a matching key is always reported regardless of entropy. The allowlist wins over the blocklist.

---

## Burp extension settings

Open **Secret Sifter, Settings**.

![Scanner settings tab](images/04_settings_scanner.png)

| Setting | Default | Effect |
|---|---|---|
| Scan tier | FULL | Which scan phases run |
| Entropy threshold | 3.5 | Minimum entropy for the high-entropy scanner |
| PII detection | Enabled | Toggle SSN and credit-card scanning |
| Scan request headers | Enabled | Scan custom request headers (for example `App_key`, `Ocp-Apim-Subscription-Key`) for credentials |
| Allow insecure SSL | Disabled | Accept invalid TLS certs during bulk scan |
| Custom rules enabled | Enabled | Toggle user-defined regex rules |
| CDN blocklist | 25+ pre-populated | Hostnames to skip, one per line |
| Key name blocklist | 3 pre-populated | Suppress matching key names |
| Key name allowlist | Empty | Always report matching key names |
| Custom rules | Empty | `RuleName \| regex \| severity`, one per line |
| AI Triage | Burp AI (Pro) | Provider and API key for triage (see [AI Triage](AI-Triage)) |
| MCP Bridge | Off | Local JSON-RPC server (`secretsifter-mcp` build only; see [MCP Integration](MCP-Integration)) |

### Bulk Scan options

Set on the **Bulk Scan** tab per run:

| Option | Description |
|---|---|
| Tier | FAST / LIGHT / FULL for this scan |
| Threads | 1 to 50 concurrent URL workers (default 25) |
| Follow script-src | Fetch and scan `<script src>` URLs found in HTML |
| Follow webpack chunks | Follow chunk references inside JS bundles (depth 1) |
| Scope Monitor | Capture passive proxy findings for watched hosts into the results table |
| Cross-origin APIs | Capture XHR/Fetch calls a watched host makes to other domains |
| Headless Browse | Launch Chrome/Chromium through Burp's proxy to capture dynamic JS calls |
| Scan Site Map | Scan JS/HTML already captured in Burp's site map |

> Headless Browse is opt-in and asks for consent on first use. It routes all traffic through Burp's local proxy, uses a throwaway Chrome profile in a temp directory, and requires Chrome or Chromium on your `PATH`.

---

## Browser extension settings

Open the options page from the gear button in the popup footer.

| Section | What it controls |
|---|---|
| **Pattern Library** | Read-only summary of loaded rules, CDN entries, and noise keys |
| **CDN / Noise URL Blocklist** | Hostnames whose JS/JSON/XML responses are skipped. Add, remove, or reset to defaults. Substring match. |
| **Suppressed Key Names** | Findings whose key name exactly matches an entry are suppressed as noise. Add your own, or reset to defaults. |

Click **Save Settings** to apply. Popup controls: a **Scanning** on/off toggle, live severity counts, **View All Findings (Cards)**, a **DevTools Panel** hint (open DevTools with F12, then the SecretSifter tab), **Clear**, and export buttons (JSON, CSV, HTML, and the scanned-URL list).

> The browser options page manages the CDN blocklist and suppressed key names. For free-form custom regex rules and scan-tier selection, use the Burp or Desktop edition.

---

## Desktop app settings

Open the **Settings** tabs in the Desktop app.

### Scanner tab

| Setting | Default | Effect |
|---|---|---|
| Enable scanning | On | Master on/off |
| Scan tier | FULL | FAST / LIGHT / FULL |
| Entropy threshold | 3.5 | Minimum entropy for the high-entropy scanner |
| PII detection | On | SSN and credit-card scanning |
| Scan request headers | On | Scan request headers for credentials |
| Browser path | Auto | Path to the browser used by Browser Mode |
| Playwright max pages | 100 | Crawl cap for Browser Mode |
| URL timeout (seconds) | 0 (no limit) | Per-URL fetch timeout |
| Cross-origin APIs | Off | Capture cross-origin API calls |
| Strict scope | Off | Restrict scanning to the target scope |
| Key blocklist | 5 entries (`STORAGE_KEY_`, `STATE_KEY_`, `NEXT_PUBLIC_`, `REACT_APP_PUBLIC_`, `VUE_APP_PUBLIC_`) | Suppress matching key names |
| Key allowlist | Empty | Always report matching key names (wins over blocklist) |

### Custom Rules tab

| Setting | Default | Effect |
|---|---|---|
| Custom rules text | Empty | `RuleName \| regex \| severity`, one per line |
| Enable custom rules | On | Custom rules are additive to built-ins |
| Use custom rules ONLY | Off | Raw mode: run only custom rules and bypass all noise filters |

Import from a `.txt` file with **Import .txt**, and save your set with **Export .txt**.

### AI / MCP tab

| Setting | Default | Effect |
|---|---|---|
| Enable MCP server | Off | Start the local MCP + REST server (see [MCP Integration](MCP-Integration)) |
| Port | Assigned per install | Localhost-only server port |
| Token | Random, regenerable | Bearer token for MCP and REST auth |
| AI Provider API Key | Empty | Optional outbound key (for example Anthropic or OpenAI), stored locally only |

### Proxy tab

| Setting | Default | Effect |
|---|---|---|
| Proxy port | 8888 | Embedded MITM proxy listen port |
| Start / Stop | Stopped | Start or stop the proxy |
| Export CA Certificate | - | Export `SecretSifterCA.crt` for HTTPS interception |

#### Embedded proxy (Desktop)

To capture HTTPS traffic through the embedded proxy:

1. On the **Proxy** tab, click **Start Proxy** (default `127.0.0.1:8888`).
2. Click **Export CA Certificate** and save `SecretSifterCA.crt`.
3. Import that certificate into your browser's trusted-root / Authorities store.
4. Set your browser's HTTP and HTTPS proxy to `127.0.0.1:8888`.
5. Browse. Each intercepted request is captured and scanned.

> The embedded proxy is HTTP/1.1 only, and HSTS-preloaded sites will refuse the per-host certificate even after you import the CA. For those sites, use direct scan, Browser Mode, or HAR import instead.

### Persistence

Desktop settings, custom rules, the MCP token, and the AI provider key are stored locally in the Windows per-user preferences (registry, under the SecretSifter key) and are never transmitted externally. Captured traffic is held in memory, bounded, and discarded when the app exits.
