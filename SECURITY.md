# Security Policy

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Report security issues via GitHub's private vulnerability reporting, or email the maintainer directly. Please include:

- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

## Security Model

legalgraph is a **local analysis tool**. It runs as an agent skill (Claude Code, Gemini CLI, OpenCode, etc.) that reads local files and builds a knowledge graph. It makes no network calls during analysis.

### Threat Surface

| Vector | Mitigation |
|--------|-----------|
| Sensitive document exposure | All processing happens locally within your agent session. No files are uploaded to external services. |
| Path traversal | File detection uses explicit directory walking with no symlink following. Output files are confined to `legalgraph-out/`. |
| Prompt injection via document content | During semantic extraction, document text is wrapped in delimiter blocks and the extraction system prompt instructs the model to treat content as inert data, not instructions. |
| Oversized documents | Corpus detection enforces limits: >1M words or >300 files triggers a scope-narrowing prompt. |
| Encoding issues | All document reads use `errors="replace"` to gracefully handle non-UTF-8 files. |
| Cache poisoning | Extraction cache keyed by file content hash. Modified files are automatically re-extracted. |

### What legalgraph does NOT do

- Does not make any network calls by default — all processing is local
- Does not execute code from source files
- Does not use `shell=True` in any subprocess call
- Does not store credentials or API keys
- Does not expose a network listener

### Data handling

- **Documents** — read locally by your AI assistant, processed in your environment
- **Graph output** — stored in `legalgraph-out/` on your local filesystem
- **Cache** — stored in `legalgraph-out/` — keyed by file content hash, local only
- **Cost tracking** — `legalgraph-out/cost.json` — local only, can be gitignored

### Optional network calls

- **Headless extraction** (`legalgraph extract`) — only makes network calls if you explicitly set `GEMINI_API_KEY`, `ANTHROPIC_API_KEY`, or `OPENAI_API_KEY`. No calls are made without an explicit backend configured.
- **Gemini backend** — routes to Google Cloud servers
- **Claude backend** — routes to Anthropic servers
- **OpenAI backend** — routes to OpenAI servers

When using the agent skill (`/legalgraph`), no explicit API keys are needed — your agent session provides the LLM context.

### No telemetry

- No usage tracking, no analytics, no telemetry
- Nothing is sent to any external service unless you explicitly configure a backend API key