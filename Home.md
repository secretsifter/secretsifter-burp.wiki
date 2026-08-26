# SecretSifter

SecretSifter is a secret-detection tool that scans the traffic and content your browser actually receives at runtime, and flags exposed API keys, credentials, tokens, connection strings, and PII before an attacker finds them.

It is maintained by an independent security researcher. The Burp edition documented in this wiki is open source under the MIT License.

![SecretSifter findings in the Burp dashboard](images/01_dashboard_issues.png)

## What problem does it solve?

Most secret scanners look at source code: a Git repository, a CI pipeline, a container image. That misses a large class of real leaks, because a secret can be perfectly clean in the repo and still be shipped to the browser at runtime. Front-end JavaScript bundles, single-page-app config blobs, server-side-rendered state, JSON and XML API responses, and even request headers routinely carry live credentials that never appear in a static code scan.

SecretSifter scans what the client actually receives. It reads the served response bodies (JS, JSON, XML, HTML) and request headers that flow through your browser or proxy, and reports the secrets that are exposed there.

To keep results actionable, SecretSifter applies a **replay-authority** test: a served value is treated as secret-grade only if replaying it would grant the holder access or authority they did not already have. Public client IDs, published analytics keys, and similar client-side identifiers are *not* secret-grade and are filtered out. See [How It Works](How-It-Works) for the full explanation.

> On a locked, published benchmark, SecretSifter recovers a substantially higher share of real runtime secrets than static scanners do. The dataset and methodology are open: [Zenodo 10.5281/zenodo.19464445](https://doi.org/10.5281/zenodo.19464445).

## The three editions

SecretSifter ships as three editions that share the same detection engine. Pick the one that fits how you work.

| Edition | Best for | Where secrets come from |
|---|---|---|
| **Burp Suite extension** | Pentesters and bug-bounty hunters already living in Burp | Everything flowing through Burp's proxy, the site map, plus a Bulk Scan tab |
| **Browser extension** (Chrome / Firefox) | Quick, zero-setup runtime scanning while you browse | Responses and requests observed for the pages you visit |
| **Desktop app** (Windows / macOS) | Standalone scanning at scale, automation, and agent workflows | A Playwright crawler, an embedded MITM proxy, HAR imports, plus a REST and MCP interface |

All three detect the same secrets using the same two-layer engine: **134 anchored high-confidence rules** plus **52 context-gated patterns**. See [Detection Rules](Detection-Rules).

## Key features

- Runtime, served-response scanning instead of static repo scanning
- Two-layer detection: anchored vendor-token rules plus context-gated patterns
- Replay-authority filtering to suppress non-secret public identifiers
- Generic key-value and high-entropy heuristics for unlisted vendors
- PII detection (SSN, Luhn-validated credit card numbers)
- Custom regex rules and an importable community rule set
- HTML, CSV, and JSON reports
- Optional AI Triage (analyst-assist, LLM-backed) that never replaces the deterministic rules
- Optional MCP / REST interface for AI-agent and automation workflows

## Quick links

- [Installation](Installation) - install any edition, step by step
- [Quick Start](Quick-Start) - your first scan in under five minutes
- [How It Works](How-It-Works) - the detection model and the replay-authority idea
- [Detection Rules](Detection-Rules) - anchored vs context-gated, and how to add your own
- [AI Triage](AI-Triage) - optional LLM-assisted triage
- [MCP Integration](MCP-Integration) - drive scans from an AI agent
- [Configuration](Configuration) - every setting explained
- [Troubleshooting and FAQ](Troubleshooting-FAQ)
- [Contributing](Contributing) - contribute rules, carriers, and fixes

## License

The Burp edition documented in this wiki is open source under the **MIT License**: free to use, modify, and distribute. The browser and desktop editions are free to use.
