# Architecture

## Overview

**legalgraph** transforms legal documents into a queryable knowledge graph. It follows a graphify-inspired architecture optimized for the legal/policy domain with clause-level granularity, conflict detection, and compliance tracing.

```
┌─────────────────────────────────────────────────────────┐
│                    legalgraph Skill                      │
│                                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │
│  │ Detect   │→ │ Struct   │→ │ Semantic │→ │ Build  │  │
│  │ Files    │  │ Extract  │  │ Extract  │  │ Graph  │  │
│  └──────────┘  └──────────┘  └──────────┘  └────┬───┘  │
│                                                  │      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────▼───┐  │
│  │ Query    │← │ Analyze  │← │ Conflict │← │ Export │  │
│  │ Engine   │  │ & Report │  │ Detect   │  │ HTML   │  │
│  └──────────┘  └──────────┘  └──────────┘  └────────┘  │
└─────────────────────────────────────────────────────────┘
```

## Phases

### Phase 1: Detect

Scans the input directory and classifies files by document type.

**Output:** `legalgraph-out/.legalgraph_detect.json`

```
Corpus: X files · ~Y words
  contracts:    N files
  policies:     N files
  regulations:  N files
  general:      N files
```

Corpus limits:
- > 1M words or > 300 files → prompt user to narrow scope
- Lists top 5 subdirectories by file count for narrowing

### Phase 2: Extract

Two parallel tracks:

**Part A — Structural Extraction (deterministic)**

- Parses document structure, heading hierarchy, section numbering
- Identifies cross-reference patterns ("See Section 3.2", "as defined in Article 7")
- No LLM required — rule-based AST-like parsing

**Output:** `legalgraph-out/.legalgraph_structural.json`

**Part B — Semantic Extraction (LLM-powered)**

- Chunked processing: 15-20 files per subagent
- Dispatched **in parallel** (not sequentially)
- Uses `general-purpose` subagent type (needs write access)
- Supports Gemini backend if `GEMINI_API_KEY` is set
- Falls back to Claude Code subagents

**Per-file extraction identifies:**

| Node Type      | Signal Words              | Example                        |
|----------------|---------------------------|--------------------------------|
| obligation     | shall, must, required     | "Employee shall report..."      |
| prohibition    | shall not, must not, prohibited | "Data must not be..." |
| permission     | may, permitted, allowed   | "Admin may access..."           |
| definition     | "means", "defined as"     | "Personal Data means..."        |
| condition      | if, provided that         | "If the employee..."            |
| exception      | except, unless            | "Except in cases of..."         |
| penalty        | fine, termination, sanction | "Violation results in..."   |

**Edges identified:**

| Edge Type      | Meaning                    |
|----------------|----------------------------|
| references     | Clause A cites Clause B    |
| conflicts-with | Contradictory requirements |
| depends-on     | Prerequisite relationship   |
| amends         | Clause B modifies Clause A |
| supercedes     | Clause B replaces Clause A |
| part-of        | Sub-clause hierarchy       |
| implies        | Logical implication        |

**Hyperedges:**

| Type            | Meaning                            |
|-----------------|------------------------------------|
| conflict-group  | Multiple clauses creating inconsistency |
| compliance-chain| Sequence required for full compliance |
| policy-set      | Clauses covering same topic from different docs |

**Caching:** Semantic results cached per-file hash. Rebuilds only extract new/changed files.

### Phase 3: Merge

Combines structural + semantic extractions. Deduplicates by node ID.

**Output:** `legalgraph-out/.legalgraph_extract.json`

### Phase 4: Build & Analyze

Constructs the NetworkX graph and runs:

1. **Domain labeling** — Groups nodes by legal area (GDPR, Employment, IP, Privacy, Security)
2. **Conflict detection** — Finds contradictory obligations/prohibitions
3. **Gap analysis** — Identifies topics covered in one document but missing in another
4. **Key clause identification** — Surfaces the most connected/significant clauses
5. **Compliance path mapping** — Traces chains of obligations that must all be satisfied

**Outputs:**
- `legalgraph-out/LEGAL_REPORT.md` — Full report
- `legalgraph-out/graph.json` — Raw graph data
- `legalgraph-out/legalgraph.html` — Interactive visualization

### Phase 5: Query (post-build)

After the graph is built, queries use the existing graph without rebuilding:

```
/legalgraph query "What are our GDPR obligations?"
/legalgraph obligations "employee"
/legalgraph path "Clause 3.2" "Section 7.1"
/legalgraph conflicts --domain GDPR
/legalgraph explain "Data Retention Policy"
```

## Data Flow

```
Input Docs
    │
    ▼
Detect → Classification (contracts, policies, regulations)
    │
    ▼
    ├─→ Structural Extract → Section hierarchy, cross-references
    │
    └─→ Semantic Extract (parallel subagents)
           │
           ├─→ Cache check (skip unchanged)
           │
           ├─→ Chunk split (15-20 files)
           │
           ├─→ Dispatch subagents (parallel)
           │
           ├─→ Collect + merge chunks
           │
           └─→ Update cache
                  │
                  ▼
              Merge A + B → Combined extraction
                  │
                  ▼
              Build Graph → Domain labels, conflicts, gaps
                  │
                  ▼
              Generate Outputs → Report, JSON, HTML
```

## Persistence

| File                                | Purpose                          |
|-------------------------------------|----------------------------------|
| `legalgraph-out/graph.json`         | Main graph (always kept)         |
| `legalgraph-out/legalgraph.html` | Interactive visualization    |
| `legalgraph-out/LEGAL_REPORT.md`        | Audit report                   |
| `legalgraph-out/.legalgraph_python`     | Interpreter path               |
| `legalgraph-out/.legalgraph_root`       | Scan root path                 |
| `legalgraph-out/.legalgraph_manifest.json` | File manifest for --update |
| `legalgraph-out/.legalgraph_*.json`  | Cache storage                  |
| `legalgraph-out/cost.json`          | Cumulative token cost tracker  |

Temp files (`.legalgraph_chunk_*.json`, `.legalgraph_detect.json`, etc.) are cleaned up after each run.

## Subagent Architecture

```
Host Agent
    │
    ├── Subagent 1 (files 1-15)
    ├── Subagent 2 (files 16-30)
    ├── Subagent 3 (files 31-45)
    └── ... (all dispatched in ONE message = parallel)
    
    │
    ▼
Collect chunks from disk
    │
    ▼
Merge → Build → Analyze → Export
```

**Critical rule:** Subagents must be `general-purpose` type (read+write). Read-only agents silently drop extraction results.

## Confidence Model

| Level       | Meaning                                          |
|-------------|--------------------------------------------------|
| EXTRACTED   | Explicitly stated in text                        |
| INFERRED    | Strongly implied by context or legal convention  |
| AMBIGUOUS   | Vague language or speculative relationship       |

## Interpreter Detection

The skill auto-detects the correct Python interpreter across uv, pipx, venv, and system installs. The resolved path is cached in `.legalgraph_python` and reused across runs.

```
1. uv tool run → most reliable
2. Shebang from binary → pipx/direct pip
3. python3 fallback
```

## Deep Mode

When `--mode deep` is passed:
- Sentence-level clause splitting (finer granularity)
- Implicit obligation extraction from passive voice
- Indirect conflict detection (A + B together contradict C)
- Jurisdictional and territorial scope tracking
- Effective/expiration date extraction

## Error Handling

| Scenario                     | Response                                  |
|------------------------------|-------------------------------------------|
| Zero files found             | Stop with message                         |
| Graph is empty after extract | Stop, possible causes listed              |
| >50% subagent chunks fail | Stop, re-run with general-purpose agent   |
| Missing chunk file           | Warn, don't silently skip                 |
| Corpus too large             | List subfolders, ask to narrow            |

## Skill Installation Paths

```
~/.agents/skills/legalgraph          # Universal (Claude, Gemini, OpenCode, etc.)
~/.claude/skills/legalgraph          # Claude Code (symlinked)
~/.opencode/skills/legalgraph        # OpenCode (symlinked)
~/.continue/skills/legalgraph        # Continue (symlinked)
~/.openclaw/skills/legalgraph        # OpenClaw (symlinked)
```

## Dependencies

- `legalgraph` (Python package) — core extraction, graph building, conflict detection
- NetworkX (via legalgraph) — graph operations
- Gemini API (optional) — alternative LLM backend for semantic extraction
- Python 3.9+ — minimum version

## Reference Files

| File                         | Content                                    |
|------------------------------|--------------------------------------------|
| `SKILL.md`                   | Main skill instructions                    |
| `references/extraction-spec.md` | Subagent prompt + schema + rules          |
| `references/query.md`        | Query, path, obligations, conflicts, explain |
| `references/update.md`       | Incremental rebuild and conflict-only mode |
| `references/exports.md`      | HTML, JSON, compliance report exports      |
| `ARCHITECTURE.md`            | This file                                |