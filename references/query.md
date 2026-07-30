# Query Reference

## /legalgraph query

When `legalgraph-out/graph.json` exists and the user asks a question about the legal corpus, answer from the graph:

```bash
legalgraph query "<question>"
```

### Query Types

1. **Clause lookup**: "What does Section 3.2 say about data retention?"
2. **Obligation search**: "What are our GDPR obligations?"
3. **Conflict detection**: "Are there any conflicts in the privacy policies?"
4. **Role-based**: "What does an employee need to do under the NDA?"
5. **Cross-document**: "How do the employment contract and handbook align on PTO?"

### Fallback

If `legalgraph query` CLI is unavailable, fall back to inline NetworkX traversal of `legalgraph-out/graph.json`. Expand the question against the graph's vocabulary to avoid wording mismatches.

### Answer Format

Always cite `source_location` from the graph node when citing a specific fact. Distinguish EXTRACTED from INFERRED in your answer.

---

## /legalgraph path

Find the relationship chain between two clauses:

```bash
legalgraph path "<clause A>" "<clause B>"
```

Shows the shortest path, all intermediate nodes, and edge types along the path.

---

## /legalgraph obligations

Find all obligations for a specific role, department, or entity:

```bash
legalgraph obligations "<role>"
```

Returns nodes of type `obligation` where `attributes.role` matches, plus any linked `penalty` or `condition` nodes.

---

## /legalgraph conflicts

Analyze for contradictory provisions:

```bash
legalgraph analyze conflicts
legalgraph analyze conflicts --domain "<domain>"
```

Returns edges of type `conflicts-with` and hyperedges of type `conflict-group`.

---

## /legalgraph explain

Plain-language explanation of a node/topic:

```bash
legalgraph explain "<clause name or topic>"
```

Returns the node text, linked context from connected nodes, a plain-language summary, and confidence assessment.