# Update and Conflict-Only Reference

## /legalgraph --update

Incremental extraction - only processes new or changed files:

1. Read `legalgraph-out/.legalgraph_manifest.json` (saved during initial run).
2. Compare current file list against manifest using mtime + file size.
3. Only dispatch subagents for files that are new or modified.
4. Merge with cached results for unchanged files.
5. Rebuild graph, re-check conflicts (conflicts can emerge when new clauses interact with existing ones).

```bash
$(cat legalgraph-out/.legalgraph_python) -c "
import json
from legalgraph.detect import detect, save_manifest, compare_manifest
from pathlib import Path

result = detect(Path('INPUT_PATH'))
changed, unchanged = compare_manifest(result['files'], Path('legalgraph-out/.legalgraph_manifest.json'))

print(f'Update: {len(changed)} files changed, {len(unchanged)} unchanged')
save_manifest(result.get('all_files') or result['files'])
"
```

---

## /legalgraph --conflicts-only

Skip extraction; only analyze existing graph for conflicts:

1. Check that `legalgraph-out/graph.json` exists.
2. Run conflict detection against the graph.
3. Output conflict report with:
   - Direct conflicts (explicitly contradictory clauses)
   - Indirect conflicts (clauses that together create inconsistency)
   - Gaps (topics covered in one document but missing from another)
   - Ambiguities (clauses with vague language that could lead to conflict)

```bash
$(cat legalgraph-out/.legalgraph_python) -c "
import json
from legalgraph.build import build_from_json
from legalgraph.conflict import find_conflicts, find_gaps
from pathlib import Path

extraction = json.loads(Path('legalgraph-out/.legalgraph_extract.json').read_text(encoding='utf-8'))
G = build_from_json(extraction)
conflicts = find_conflicts(G)
gaps = find_gaps(G)

print(f'Found {len(conflicts)} conflicts and {len(gaps)} gaps')
"
```