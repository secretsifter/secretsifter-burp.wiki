# MCP Integration

SecretSifter can expose its scanning workflow to AI agents through the **Model Context Protocol (MCP)**. This lets a tool such as Claude Code or Claude Desktop start scans, read findings, triage them, manage rules, and export reports on your behalf. The Desktop edition also exposes a plain **REST API** for the same operations.

Both interfaces:

- are **off by default** and must be enabled explicitly,
- bind to **localhost only** (not reachable from the network),
- require a **Bearer token** for every request.

Two editions expose MCP, and they differ. Read the section that matches your edition.

- [Burp edition (MCP bridge)](#burp-edition-mcp-bridge)
- [Desktop edition (MCP + REST)](#desktop-edition)

---

## Burp edition (MCP bridge)

The MCP bridge is available **only in the `secretsifter-mcp-*.jar` build** (the full GitHub build). The BApp Store and store-clean builds do not include it.

### Enable it

1. Load the `secretsifter-mcp` JAR in Burp (see [Installation](Installation#burp-suite-extension)).
2. Open **Secret Sifter, Settings, MCP Bridge**.
3. Turn the MCP server on.
4. Note the auth token shown. A persistent token is generated on first run and saved in Burp's preferences; you can regenerate it.

The bridge runs a JSON-RPC 2.0 server on `127.0.0.1:8765` at the path `/mcp`.

### Connect an AI agent

Register the bridge with Claude Code (the **Copy CLI Command** button in the settings gives you this command with your live token already filled in):

```
claude mcp add --transport http secretsifter http://127.0.0.1:8765/mcp --header "Authorization: Bearer <TOKEN>"
```

Restart Claude Code (or reopen the session) so it loads the new server, then run `/mcp` to confirm `secretsifter` is connected.

### Tools exposed

The Burp bridge exposes `secretsifter_`-prefixed tools, including:

| Tool | Purpose |
|---|---|
| `secretsifter_start_bulk_scan` | Start a bulk scan |
| `secretsifter_cancel_scan` | Cancel the running scan |
| `secretsifter_get_scan_status` | Read scan progress |
| `secretsifter_get_findings` | Read findings |
| `secretsifter_get_target_status` | Per-target outcome |
| `secretsifter_update_finding_severity` | Change a finding's severity |
| `secretsifter_delete_finding` | Delete a finding (false positive) |
| `secretsifter_clear_results` | Clear all findings |
| `secretsifter_export_report` | Export a report |
| `secretsifter_get_custom_rules` / `secretsifter_set_custom_rules` | Read or replace custom rules |
| `secretsifter_get_settings` / `secretsifter_update_settings` | Read or update settings |
| `secretsifter_get_logs` | Read the log buffer |
| `secretsifter_get_triage_request` / `secretsifter_submit_triage_results` | Cooperative AI-triage handshake (see below) |

### Cooperative AI Triage over MCP

When you pick **Claude via MCP** as the AI Triage provider (see [AI Triage](AI-Triage)), SecretSifter queues the findings and waits. Your MCP client calls `secretsifter_get_triage_request` to fetch them, analyzes them, and calls `secretsifter_submit_triage_results` to return verdicts. This keeps the LLM call inside your own local MCP client.

---

## Desktop edition

The Desktop app exposes both an **MCP server** and a **REST API** from a single local HTTP server.

### Enable the server

1. Open the Desktop app, go to **Settings, AI / MCP**.
2. Turn **Enable MCP server** on and click **Apply**.
3. Note the **Token** value; you will need it to authenticate. It is a random token stored in local user preferences and can be regenerated.
4. The status label shows the server is running and on which port.

> **Port and transport:** the Desktop MCP + REST server uses HTTP JSON-RPC at the path `/mcp` on the local port shown in **Settings, AI / MCP** (assigned per install). Use the **Copy CLI Command** button there to get the exact command with your port and token already filled in.

### Connect an AI agent (example)

Using the value shown in Settings, register the server with Claude Code. The setup guide's example:

```
claude mcp add --transport http secretsifter http://localhost:<port>/mcp --header "Authorization: Bearer <TOKEN>"
```

Then restart Claude Desktop (or reopen your Claude Code terminal) so it picks up the new server, and verify with:

```
/mcp
```

You should see the `secretsifter` server connected with its tools listed.

### Drive scans in natural language

Once connected, you can ask your agent things like:

- "Scan https://example.com and show me all HIGH findings."
- "Load targets from C:\pentest\targets.txt and scan the first 15."
- "Delete the findings at index 3 and 7, they are false positives."
- "Export the report as HTML to my Desktop."
- "Scan the HAR file at C:\Users\me\capture.har."

### Desktop MCP tools

The Desktop MCP server exposes tools for the full workflow, including `start_scan`, `stop_scan`, `pause_scan`, `resume_scan`, `get_scan_status`, `get_target_status`, `get_findings`, `get_summary`, `update_finding`, `delete_finding`, `bulk_delete_findings`, `clear_findings`, `export_report`, `get_custom_rules`, `set_custom_rules`, `list_builtin_patterns`, `get_settings`, `set_settings`, `get_cdn_blocklist`, `set_cdn_blocklist`, `get_key_filters`, `set_key_filters`, `get_logs`, `clear_logs`, `scan_har_file`, and `preview_targets_file`.

> The Desktop server exposes **unprefixed** tool names (listed above); the Burp bridge uses **`secretsifter_`-prefixed** names. Your MCP client lists the exact tool names once connected.

### REST API

The Desktop app also serves a REST API on the same local server. Authenticate every request with the Bearer token from **Settings, AI / MCP**.

Representative endpoints (base URL `http://localhost:<port>`):

| Method and path | Purpose |
|---|---|
| `POST /api/scan` with `{"urls":["..."]}` | Start a scan |
| `GET /api/scan` or `GET /api/scan/status` | Scan status |
| `DELETE /api/scan` | Stop the scan |
| `GET /api/findings` (filters `?severity=` and `?target_url=`) | Read findings |
| `PATCH /api/findings/<row>` | Update a finding |
| `DELETE /api/findings/<row>` or `DELETE /api/findings` | Delete one or all findings |
| `POST /api/report` with `{"format":"csv|json|html","path":"..."}` | Export a report |
| `GET` / `PATCH /api/settings` | Read or update settings |
| `GET` / `PUT` / `POST /api/rules` | Read, replace, or append custom rules |
| `GET` / `DELETE /api/logs` | Read or clear logs |

Example (PowerShell), starting a scan and reading HIGH findings:

```powershell
$base = "http://localhost:<port>"   # the port shown in Settings, AI / MCP
$headers = @{ Authorization = "Bearer <TOKEN>" }

# Start a scan
Invoke-RestMethod -Method POST -Uri "$base/api/scan" -Headers $headers `
  -Body (@{ urls = @("https://example.com") } | ConvertTo-Json) -ContentType "application/json"

# Read HIGH findings
Invoke-RestMethod -Method GET -Uri "$base/api/findings?severity=HIGH" -Headers $headers
```

A request without a valid Bearer token is rejected with `401 Unauthorized`.

> The REST API shares the MCP server's port. Use the exact port shown in **Settings, AI / MCP**.

## Security notes

- Both interfaces bind to loopback only and are unreachable from other machines.
- Keep the Bearer token private. It is stored in local user preferences. Regenerate it from Settings if it may have been exposed, then update your agent's configuration.
- Start SecretSifter (with the server enabled) **before** the agent tries to connect.
