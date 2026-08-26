# Contributing

Contributions are welcome: new detection rules, new "carriers" (places secrets hide), bug fixes, and documentation improvements. The SecretSifter Burp edition is open source under the MIT License.

## Ways to contribute

- **Detection rules:** add a vendor token pattern the tool does not yet cover.
- **Carriers:** improve how SecretSifter extracts content from a new kind of response (a framework's state blob, a new bundle format, a new structured body).
- **False-positive fixes:** report or fix a value that is reported but is not secret-grade under the [replay-authority criterion](How-It-Works#the-replay-authority-criterion).
- **Bug reports and features:** open an issue describing what you saw and how to reproduce it.
- **Documentation:** fix or extend these wiki pages.

## Contributing a detection rule

Rules use the format described in [Detection Rules](Detection-Rules):

```
RuleName | regex | severity
```

Before submitting, please check:

1. **It is not a duplicate.** SecretSifter already ships 134 anchored rules and 52 context-gated patterns. Confirm the vendor is not already covered.
2. **It is anchored where possible.** Prefer a fixed prefix and length so the format alone identifies the vendor (near-zero false positives). If the value is generic, make it context-gated by requiring a nearby vendor keyword.
3. **The regex is Java-flavor and valid.** Test it before submitting. Write `\b`, not `\\b`.
4. **The severity is justified.** Use CRITICAL / HIGH / MEDIUM / LOW / INFORMATION per the [severity model](Detection-Rules#severity-and-confidence), and apply the replay-authority test: if replaying the value grants no new authority, it is not a rule worth adding.
5. **Include a public reference** to the vendor's token format if one exists.

### Community rules

Broad vendor coverage that does not belong in the built-in set lives in the community rule files:

```
community-rules/community-rules-standard.txt
community-rules/community-rules-extended.txt
```

To add a community rule, append it to the appropriate file in the same format, keep it grouped under the relevant vendor category, and open a pull request. Add standard, near-zero-false-positive vendor patterns to the standard file; put broader or noisier long-tail patterns in the extended file.

## Building from source (Burp edition)

### Prerequisites

- Java 17 or later
- Gradle 8 or later (or use the bundled `./gradlew`)

### Build

```bash
git clone https://github.com/secretsifter/burp-secret-scanner
cd burp-secret-scanner
./gradlew buildAll
```

Outputs land in `build/libs/`:

| File | Description |
|---|---|
| `secretsifter-mcp-*.jar` | Full build: Burp AI triage plus the MCP bridge |
| `secretsifter-store-*.jar` | Store-clean build: Burp AI triage only |

To build a single JAR: `./gradlew shadowJarFull` (MCP) or `./gradlew shadowJar` (store-clean).

### Run the tests

```bash
./gradlew test
```

The test report is written to `build/reports/tests/test/index.html`. Please add a test for any new rule or detection change.

## Pull request process

1. Fork the repository and create a branch for your change.
2. Make the change, and add or update tests where it applies.
3. Run `./gradlew test` and confirm it passes.
4. Keep the change focused, and describe what it does and why in the PR.
5. For a new rule, include a sample matching value (redacted or synthetic) and a public reference to the token format.
6. Open the pull request against the default branch.

## Reporting security issues

If you believe you have found a vulnerability in SecretSifter itself (rather than a false positive or a missing rule), please report it privately through a **GitHub security advisory** on the repository (the **Security** tab, **Report a vulnerability**) rather than opening a public issue.

## Maintainer

SecretSifter is maintained by an independent security researcher.
