# Export Reference

## HTML Export

Always generated unless `--no-viz`:

```bash
legalgraph export html
```

Produces an interactive graph in `legalgraph-out/legalgraph.html` with:
- Domain-colored clusters
- Clause nodes sized by severity
- Conflict edges highlighted in red
- Click-to-expand clause text
- Filter by domain, type, role

---

## JSON Export

Always generated:

```bash
legalgraph export json  # writes legalgraph-out/graph.json
```

Schema:
```json
{
  "nodes": [...],
  "edges": [...],
  "hyperedges": [...],
  "domains": {"0": "Data Privacy", "1": "Employment", ...},
  "metadata": {
    "files": 12,
    "words": 150000,
    "generated_at": "2025-01-15T10:30:00Z"
  }
}
```

---

## Compliance Report Export

Generate a structured compliance checklist:

```bash
legalgraph export compliance --domain "<domain>"
```

Outputs a checklist of all obligations in the given domain, grouped by role, with source citations and linked penalties for non-compliance.