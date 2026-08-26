# Detection Rules

SecretSifter detects secrets with a two-layer rule engine plus heuristic scanners. This page explains the two rule types, how to write your own custom rule, and how to use the community rule set.

For the design rationale (including the replay-authority criterion) see [How It Works](How-It-Works).

## Anchored rules vs context-gated rules

### Anchored rules (high confidence)

An anchored rule matches a token whose format is unique to one vendor: a fixed prefix and a fixed length that only that vendor's credential can have. The format alone identifies the secret, so no surrounding context is needed.

- Near-zero false-positive rate
- Run at **every** scan tier (FAST, LIGHT, FULL)
- **134 rules** ship built in

Examples: GitHub personal access tokens (`ghp_...`), AWS access key IDs (`AKIA...`), Stripe live secret keys (`sk_live_...`), Slack tokens (`xox...`), OpenAI keys (`sk-...`, `sk-proj-...`), SendGrid, Twilio, Google API keys, Azure connection strings, PEM private keys, and many more.

### Context-gated rules

A context-gated rule matches a value whose format is too generic to identify on its own (for example a bare 32-character hex string). The match only counts when a **context keyword** for that vendor appears close to the value, confirming what it is.

- Suppresses generic-looking values that appear out of context
- Run at the **LIGHT and FULL** tiers
- **52 patterns** ship built in

Examples: Cloudflare API tokens near `cloudflare` / `CF_API_TOKEN`, Datadog keys near `DD_API_KEY`, Auth0 client secrets near `AUTH0_CLIENT_SECRET`, Snowflake, Jira, Salesforce, Heroku, Azure APIM subscription keys near the `Ocp-Apim-Subscription-Key` header, and more.

### Heuristic scanners (FULL tier)

For secrets that match no known vendor rule, the FULL tier adds heuristic scanners: a generic key-value scanner, a high-entropy scanner, SSR state-blob extraction, a JSON deep walker, an XML leaf scanner, a JavaScript getter-function scanner, URL-credential detection, and PII detection. Each hit passes the same classification gates that enforce the replay-authority criterion.

## Severity and confidence

Each finding carries a severity and a confidence.

| Severity | Meaning |
|---|---|
| **CRITICAL** | Live credential with broad scope (for example AWS key plus secret, Stripe live key, Azure client secret) |
| **HIGH** | Active credential or token with significant access |
| **MEDIUM** | Token confirming a live integration with limited standalone impact |
| **LOW** | Identifier or key with limited standalone risk |
| **INFORMATION** | Public identifier or structural signal, unlikely to be exploitable |

| Confidence | Meaning |
|---|---|
| **CERTAIN** | Fixed-format anchored match: the value can only be one vendor's token |
| **FIRM** | Semantic key plus a probable value, but theoretically could be a false positive |

## Writing a custom rule

Custom rules let you add your own token patterns on top of the built-in rules. They run on **all** scan tiers.

![Custom detection rules](images/06_custom_rules.png)

### Format

```
RuleName | regex | severity
```

- Fields are separated by a pipe (`|`) with spaces around it.
- `RuleName` is a short label shown on the finding.
- `regex` is a Java-flavor regular expression.
- `severity` is one of `HIGH`, `MEDIUM`, `LOW`, or `INFORMATION` (case-insensitive; stored uppercase).
- Lines starting with `#` are comments and are ignored.

### Examples

```
# Messaging
TelegramBotToken | \b[0-9]{5,16}:A[0-9A-Za-z_-]{34}\b | HIGH
DiscordBotToken  | \b[MN][A-Za-z0-9]{23}\.[A-Za-z0-9_-]{6}\.[A-Za-z0-9_-]{27}\b | HIGH

# AI / ML platforms
HuggingFaceToken | \bhf_[A-Za-z0-9]{34}\b | HIGH
ReplicateToken   | \br8_[A-Za-z0-9]{38}\b | HIGH
```

### Where to add rules per edition

- **Burp extension:** Settings tab, Custom Rules section. Paste rules, enable custom rules, and save. You can also import from a `.txt` file.
- **Desktop app:** Settings tab, Custom Regex Rules section. Enable custom rules and save. You can Import `.txt` and Export `.txt`, or set them through the MCP `set_custom_rules` tool.
- **Browser extension:** the options page manages the CDN blocklist and suppressed key names. Free-form custom regex rules are added in the Burp and Desktop editions.

### Tips for writing a working regex

- Write `\b`, not `\\b`. Do not double-escape in a UI text area.
- Test your pattern at a Java-flavor regex tester before adding it. Invalid regexes are silently skipped.
- Custom-rule matches still pass through the same noise filters as built-in rules. Values that are all digits, all lowercase letters, short pure-hex, or placeholder-like (`xxx`, `test`, `your_token_here`) are filtered out.
- If a real credential is being suppressed, add its key name to the Key Name Allowlist and save.

## Community rules

SecretSifter ships an optional community rule set that extends coverage without duplicating the built-in rules. The files are vendor-specific patterns with a near-zero false-positive rate, safe to enable on all tiers.

Location in the repository:

```
community-rules/community-rules-standard.txt
community-rules/community-rules-extended.txt
```

They use the same `RuleName | regex | severity` format described above. To use them:

1. Open your edition's custom-rules settings.
2. Import from file and select `community-rules-standard.txt` (start here) or `community-rules-extended.txt`.
3. Enable custom rules and save.

The standard file covers vendors such as Telegram, Discord, Microsoft Teams webhooks, New Relic, Dynatrace, Grafana, Sentry, Datadog, Notion, Linear, Postman, Atlassian, Asana, Hugging Face, and more. The extended file adds a broader long tail.

To contribute a new community rule, see [Contributing](Contributing).
