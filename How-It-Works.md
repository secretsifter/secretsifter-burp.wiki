# How It Works

This page explains the idea behind SecretSifter and how the detection engine is built. You do not need to read it to use the tool, but it helps you understand why SecretSifter finds things other scanners miss, and why it stays quiet on things that look like secrets but are not.

## Served-response scanning vs repo / SAST / CI scanning

Traditional secret scanners inspect a source of truth that lives before deployment:

- **Repo scanners** read files in a Git repository and its history.
- **SAST tools** analyze source code for insecure patterns.
- **CI scanners** run at build time against the code being built.

All of these share one blind spot: they only see what is in the code. They do not see what the running application actually serves to a client. A secret can be absent from the repo (injected at build time, pulled from an environment variable, or bundled by a front-end toolchain) and still be shipped to every visitor's browser inside a JavaScript bundle, a config blob, or an API response.

SecretSifter scans the other side: **the served response**. It inspects the content a real client receives at runtime:

- JavaScript bundles and webpack chunks
- JSON and XML API responses
- HTML pages and inline `<script>` blocks
- Server-side-rendered state blobs (Next.js, Nuxt, Redux, SvelteKit, and similar)
- Request headers that carry credentials (for example `Authorization`, `x-api-key`, `Ocp-Apim-Subscription-Key`, `App_key`)

This makes SecretSifter complementary to repo and CI scanning, not a replacement. Use repo scanning to catch secrets in code, and SecretSifter to catch secrets that reach the client at runtime.

## The replay-authority criterion

Not every high-entropy string served to a browser is a secret worth reporting. Public client IDs, published analytics measurement IDs, and other client-side identifiers are meant to be public. Reporting them is noise.

SecretSifter uses a single guiding test to decide what counts:

> A served value is **secret-grade** only if replaying it grants the holder access or authority they did not already have.

If someone who captures the value can now do something they could not do before (call an API as a privileged principal, authenticate, read protected data, spend money), the value is secret-grade and SecretSifter reports it. If the value only identifies something that is already public, or grants no authority beyond what an anonymous visitor already has, it is not secret-grade and SecretSifter suppresses it.

Concrete consequences:

- A published OAuth **client ID**, a Firebase web app config, an analytics key, or an org/tenant identifier is **not** secret-grade. These are designed to be shipped to clients.
- A **client secret**, an API key that authorizes privileged calls, a database password, a private key, or a live payment key **is** secret-grade.

This criterion is why SecretSifter's false-positive rate on public identifiers is low: the engine's gates are built to enforce it.

## The two-layer detection engine

SecretSifter's core detection runs in two layers, plus a set of heuristic scanners for unlisted vendors.

### Layer 1: Anchored rules (high confidence)

Anchored rules match tokens with a fixed, unambiguous format: a known prefix and length that only one vendor's credential can have. Examples include GitHub personal access tokens, AWS access key IDs, Stripe live keys, Slack tokens, and OpenAI keys.

Because the format itself identifies the vendor, these rules have a near-zero false-positive rate and run at **every scan tier**. SecretSifter ships **134 anchored rules**.

### Layer 2: Context-gated rules

Some credentials have no distinctive format. A 32-character hex string could be anything. For these, a match only counts when a **context keyword** appears near the value, confirming which vendor it belongs to (for example a 40-character base62 string near the keyword `cloudflare` or `CF_API_TOKEN`).

This proximity requirement keeps generic-looking values from being reported out of context. SecretSifter ships **52 context-gated patterns**, and they run at the LIGHT and FULL tiers.

### Heuristic scanners (FULL tier)

Beyond the two rule layers, the FULL tier adds heuristic scanners for secrets that do not match any known vendor rule:

- **Generic key-value scanner:** flags `key = "value"` pairs where the key name is semantically a credential holder and the value looks like a real credential.
- **High-entropy scanner:** flags quoted strings with high Shannon entropy that sit near a secret-context keyword.
- **SSR state-blob scanner:** extracts config objects injected by server-side rendering frameworks and walks them for secrets.
- **JSON deep walker and XML leaf scanner:** recursively inspect structured API responses.
- **Getter-function scanner:** catches secrets returned from JavaScript functions rather than assigned as bare literals.
- **URL-credential scanner:** flags credentials embedded in URLs (`user:pass@host`, `?password=...`).
- **PII scanner:** SSNs (with a nearby context keyword) and credit card numbers (validated with the Luhn checksum).

Every heuristic hit passes through the same classification gates that enforce the replay-authority criterion (semantic key-name analysis, placeholder rejection, noise-key filtering, JWT and UUID suppression, and more). See [Detection Rules](Detection-Rules) for the rule model and [Configuration](Configuration) for the knobs that tune these gates.

## Scan tiers

Three tiers trade speed for coverage. You can change the tier in each edition's settings.

| Tier | What runs | Use when |
|---|---|---|
| **FAST** | Anchored rules and URL credentials | Quick recon, very large scopes |
| **LIGHT** | FAST plus database connection strings and the 52 context-gated patterns | Standard engagements |
| **FULL** | LIGHT plus the generic KV, high-entropy, SSR-blob, JSON, XML, getter, and PII scanners | Deep audits and bug bounty |

Custom rules run on **all** tiers; they are never tier-gated.
