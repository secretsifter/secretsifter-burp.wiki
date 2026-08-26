# AI Triage

AI Triage is an **optional, analyst-assist** feature. It uses a large language model to help you sort findings faster: it assesses severity and flags likely false positives so you can focus on what matters.

> **AI Triage does not replace the deterministic rules.** The [detection engine](How-It-Works) always runs on fixed, reviewable rules and heuristics. AI Triage is a layer on top that reviews findings the engine already produced. It never decides on its own what is or is not a secret at detection time, and it is off unless you turn it on.

## What it does

- Reviews each finding (rule name, key name, matched value, context line, source URL, and severity) and returns a verdict: real or false positive.
- Suggests a severity (CRITICAL, HIGH, MEDIUM, LOW, or INFORMATION) with a short reason.
- Lets you triage one finding at a time or all findings at once.

After the model returns a verdict, SecretSifter applies its own deterministic severity rules for confirmed-real findings, so the final severity stays consistent with the engine's model rather than drifting with the LLM.

## What it does not do

- It does not run automatically. You explicitly trigger it.
- It does not send any data anywhere unless you have selected a provider and, for external providers, supplied your own API key.
- It does not override the detection rules or suppress findings on its own; you stay in control of accept or delete.

## Enabling AI Triage (Burp edition)

1. Open **Secret Sifter, Settings** and find the **AI Triage** section.
2. Choose a provider:
   - **Burp AI (Pro):** uses Burp Suite Professional's built-in AI. Requires Burp Pro with AI features enabled (Settings, AI, with "Disable AI features" unchecked). This is the default provider. No external network call is made by SecretSifter itself.
   - **Anthropic API:** sends findings to `api.anthropic.com` using **your own** Anthropic API key.
   - **OpenAI / compatible:** sends findings to the OpenAI API or a self-hosted OpenAI-compatible endpoint (for example Ollama or LM Studio) that you configure.
   - **Claude via MCP** (`secretsifter-mcp` JAR only): routes triage through a local MCP client such as Claude Code. See [MCP Integration](MCP-Integration).
3. Paste your API key if the provider needs one, and save.
4. Right-click any finding and choose **Triage with AI**, or click **AI Triage All** to triage every finding at once.

> If **AI Triage All** is greyed out on the Burp AI provider, confirm you are running Burp **Professional** with AI enabled, then reload the extension. See [Troubleshooting](Troubleshooting-FAQ#ai-triage-all-is-greyed-out).

![AI Triage and MCP settings](images/07_ai_mcp.png)

*Example only. The token shown is a local, regenerable bearer token for the localhost MCP server (`127.0.0.1:8765`); generate your own in **Settings, AI / MCP**. Never reuse the one in this screenshot.*

## Enabling AI Triage (Desktop edition)

The Desktop app delivers AI-assisted triage through its **MCP server** and a Claude client (Claude Desktop, Claude Code, or a compatible MCP client). You drive triage in natural language: show findings, change a severity, delete false positives, export a report. See [MCP Integration](MCP-Integration#desktop-edition) for the full setup.

The Desktop **Settings, AI / MCP** tab also has an optional **AI Provider API Key** field (for example Anthropic or OpenAI). It is stored locally only and is not transmitted except to the provider you configure.

> The Desktop edition supports Anthropic and OpenAI-compatible providers. The **Settings, AI / MCP** tab lists the providers available in your build.

## Privacy and data handling

- When you use **Burp AI**, findings go to Burp's own local AI provider; SecretSifter makes no external call.
- When you use **Anthropic** or **OpenAI / compatible**, the finding fields listed above are sent to the endpoint you selected, authenticated with your own key.
- API keys are stored locally (Burp stores them via its encrypted Preferences API; the Desktop app stores them in local user preferences). Keys are never logged or written to disk in plaintext, and they are never sent anywhere except the provider you configured.
- SecretSifter does not send telemetry and does not phone home. The only outbound calls are the AI-provider calls you explicitly trigger.
