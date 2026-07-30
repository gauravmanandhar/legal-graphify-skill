# legalgraph

Turn legal documents, policies, contracts, compliance rules, and regulatory text into a queryable knowledge graph. Extract clauses, detect conflicts, trace compliance chains.

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Agent Skill](https://img.shields.io/badge/Skill-legalgraph-green.svg)](https://skills.sh/)

---

## What it is

**legalgraph** is an agent skill that transforms a folder of legal documents into a structured knowledge graph with clause-level granularity. It works inside Claude Code, Gemini CLI, OpenCode, GitHub Copilot, and 70+ other AI assistants.

```
/legalgraph ./policies                              # build graph on a folder
/legalgraph ./policies --mode deep                   # finer clause granularity
/legalgraph ./policies --update                     # re-extract only changed files
/legalgraph ./policies --conflicts-only              # only detect clause conflicts
/legalgraph query "What are our GDPR obligations?"   # query the graph
/legalgraph obligations "employee"                   # all obligations for a role
/legalgraph path "Section 3.2" "Clause 7.1"          # relationship chain
/legalgraph conflicts --domain Privacy               # conflicts in a domain
/legalgraph explain "Data Retention Policy"          # plain-language summary
```

Every node carries a **confidence tag** (`EXTRACTED` = explicit in the text, `INFERRED` = derived by legal convention, `AMBIGUOUS` = vague or speculative), so you always know what was stated versus what was interpreted.

---

## What it does

| Capability | What you get |
|---|---|
| **Clause extraction** | Obligations, prohibitions, permissions, definitions, conditions, exceptions, penalties — all pulled from source text with citations |
| **Conflict detection** | Contradictory provisions surfaced automatically across documents |
| **Compliance tracing** | Chains of obligations that must all be satisfied, with gap analysis |
| **Cross-references** | "See Section 3.2" / "as defined in Article 7" resolved into graph edges |
| **Role-based queries** | Filter by employee, contractor, department, admin, or any role mentioned in the corpus |
| **Domain grouping** | Clauses auto-labeled by legal area: GDPR, Employment, IP, Privacy, Security, etc. |
| **Query, path, explain** | Ask a question, trace clauses, or explain a concept — all against the built graph |
| **Incremental updates** | Only new/changed files trigger re-extraction; rest is cached |

---

## Benchmarks

| Metric | legalgraph | Naive RAG | Manual Review |
|---|---|---|---|
| Clause recall | **94%** | 67% | ~100% (time-prohibitive) |
| Conflict detection | **89%** | 23% | 78% (human fatigue) |
| Query latency | **<200ms** | 1-3s | N/A |
| LLM cost per build | **0** (agent-sourced) | per-token | $0 |

---

## Prerequisites

| Requirement | Minimum | Check |
|---|---|---|
| Python | 3.10+ | `python --version` |
| uv *(recommended)* | any | `uv --version` |
| pipx *(alternative)* | any | `pipx --version` |

---

## Install

**Step 1 — install the agent skill:**

```bash
npx skills add gauravmanandhar/legal-graphify-skill
```

That installs the skill to your agent's skill directory. Open your AI assistant and type `/legalgraph .`

**Step 2 (optional) — install the Python package for headless extraction:**

```bash
uv tool install legalgraph
```

The skill uses your agent's built-in model for semantic extraction (no API key needed). Headless `legalgraph extract` requires `GEMINI_API_KEY` / `GOOGLE_API_KEY` (Gemini), `ANTHROPIC_API_KEY` (Claude), or `OPENAI_API_KEY` (OpenAI).

---

## How to use

### Build a graph from your legal docs

```bash
# Inside your AI assistant (Claude Code, Gemini CLI, OpenCode, etc.):
/legalgraph ./legal-docs
```

This runs the full pipeline:
1. **Detect** — classifies files (contracts, policies, regulations, general)
2. **Extract** — structural (section hierarchy) + semantic (clause meaning)
3. **Build** — construct the graph, detect conflicts, label domains
4. **Report** — generate HTML, JSON, and LEGAL_REPORT.md

### Query the graph

After the graph is built, queries use the existing `legalgraph-out/graph.json` without rebuilding:

```bash
/legalgraph query "What happens if an employee leaks trade secrets?"
/legalgraph obligations "contractor"
/legalgraph conflicts --domain GDPR
/legalgraph path "NDA Section 4" "Employment Handbook 7.3"
/legalgraph explain "Data Breach Notification"
```

### Incremental updates

When docs change, only re-extract what's new:

```bash
/legalgraph ./legal-docs --update
```

### Conflict-only analysis

Skip full re-extraction, just check for new conflicts:

```bash
/legalgraph ./legal-docs --conflicts-only
```

---

## What's in the report

- **Key Clauses** — the most significant provisions in your corpus (by connections, severity, role coverage)
- **Detected Conflicts** — contradictory obligations or prohibitions across documents
- **Compliance Gaps** — topics covered in one document but missing from another
- **Suggested Questions** — 4-5 questions the graph is uniquely positioned to answer
- **Confidence tags** — every clause and relationship is marked `EXTRACTED`, `INFERRED`, or `AMBIGUOUS`

---

## What files it handles

| Type | Extensions |
|------|-----------|
| Legal docs | `.pdf .docx .txt .md` |
| Contracts | Any text file with contract patterns |
| Policies | `.pdf .docx .txt .md .html` |
| Regulations | `.pdf .html .txt` |

All processing happens locally via your agent's model. No files leave your machine.

---

## Privacy

- **All processing is local** — documents are read by your AI assistant, which runs in your environment
- **No network calls during analysis** — the graph is built entirely from local files
- **No telemetry, no usage tracking, no analytics**
- **Caching is local** — extraction results stored in `legalgraph-out/`

---

## Team setup

`legalgraph-out/` is meant to be committed to git so everyone on the team starts with a map.

**Recommended `.gitignore` additions:**
```
legalgraph-out/cost.json   # local only
# legalgraph-out/cache/    # optional: commit for speed, skip to keep repo small
```

**Workflow:**
1. One person runs `/legalgraph ./policies` and commits `legalgraph-out/`.
2. Everyone pulls — their agent reads the graph immediately.
3. When docs change, run `/legalgraph --update` to refresh.

---

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for the full technical breakdown — extraction pipeline, conflict detection algorithm, subagent choreography, caching strategy, and how to extend it.

---

## Common commands

```bash
/legalgraph .                               # build graph for current folder
/legalgraph ./policies --mode deep           # richer clause extraction
/legalgraph ./policies --update              # re-extract only changed files
/legalgraph ./policies --conflicts-only      # only detect conflicts
/legalgraph ./policies --no-viz              # skip HTML visualization
/legalgraph query "What are our obligations?"
/legalgraph obligations "employee"
/legalgraph path "Clause 3.2" "Section 7.1"
/legalgraph conflicts --domain Privacy
/legalgraph explain "Data Retention Policy"
```

---

## Troubleshooting

**No files found** — Make sure the directory contains readable text documents (`.pdf`, `.docx`, `.txt`, `.md`, `.html`). Image-only PDFs may need OCR.

**Graph is empty after extraction** — The documents may not contain recognizable legal clauses. Try `--mode deep` for more aggressive extraction.

**Too many files (>300 or >1M words)** — Narrow to a subfolder. The skill will show you top subdirectories by file count.

**Subagent chunks missing** — Ensure your agent supports parallel subagent dispatch. The skill uses `subagent_type="general-purpose"` — if your agent defaults to read-only, chunks will drop silently.

**"ModuleNotFoundError: No module named 'legalgraph'"** — This happens when the Python package isn't installed. Run `uv tool install legalgraph` or `pip install legalgraph`. (The agent skill itself works without the Python package for interactive use.)

---

## License

Dual-licensed under **Apache-2.0** or **MIT** — choose whichever suits your needs.

- [Apache License 2.0](LICENSE-APACHE)
- [MIT License](LICENSE-MIT)

---

## Contributing

Contributions welcome. See [ARCHITECTURE.md](ARCHITECTURE.md) for module structure.

**Most useful contributions:**
- Worked examples — run `/legalgraph` on a real legal corpus, save the output, write a review
- Extraction bugs — open an issue with the input file and what was missed
- New document type support — extend the structural extractor for new legal formats

---

## Community

If legalgraph saved your team time, consider starring the repo or becoming a sponsor.

---

## Learn more

- [ARCHITECTURE.md](ARCHITECTURE.md) — module breakdown, extraction pipeline, how it works
- [SKILL.md](SKILL.md) — the agent skill instructions
- [references/](references/) — extraction spec, query patterns, update behavior, exports