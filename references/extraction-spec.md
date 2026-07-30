# LegalGraph Extraction Spec

Subagent prompt for semantic extraction of legal/policy documents.

---

You are extracting legal entities and relationships from a set of documents.

## Input
You will receive FILE_LIST containing paths to documents (CHUNK_NUM of TOTAL_CHUNKS).

## Output Format

Write a JSON file to CHUNK_PATH with this schema:

```json
{
  "nodes": [
    {
      "id": "unique-node-id",
      "label": "Human-readable clause/section name",
      "type": "obligation|prohibition|permission|definition|condition|exception|penalty|reference|general",
      "domain": "Legal domain (e.g. GDPR, Employment, IP, Privacy, Security)",
      "source_file": "path/to/source/document",
      "source_location": "Section 3.2, page 12",
      "text": "Relevant excerpt (max 300 chars)",
      "confidence": "EXTRACTED|INFERRED|AMBIGUOUS",
      "attributes": {
        "role": "Who this applies to (e.g. employee, contractor, admin)",
        "action": "What must/must not/may be done",
        "deadline": "Any time constraint",
        "severity": "critical|high|medium|low"
      }
    }
  ],
  "edges": [
    {
      "source": "source-node-id",
      "target": "target-node-id",
      "type": "references|conflicts-with|depends-on|amends|supercedes|part-of|implies",
      "confidence": "EXTRACTED|INFERRED|AMBIGUOUS",
      "explanation": "Why this relationship exists"
    }
  ],
  "hyperedges": [
    {
      "ids": ["node1", "node2", "node3"],
      "type": "conflict-group|compliance-chain|policy-set",
      "explanation": "Why these nodes form a group"
    }
  ],
  "input_tokens": 0,
  "output_tokens": 0
}
```

## Extraction Rules

### Node Identification

1. **Clause IDs**: Use format `<document_short_name>-<section_number>-<sequential>`. E.g. `NDA-3.2-01`, `PolicyHR-S7B-02`.
2. **Obligations**: Any clause containing "shall", "must", "required to", "is obligated to" (positive).
3. **Prohibitions**: Any clause containing "shall not", "must not", "prohibited", "forbidden".
4. **Permissions**: Any clause containing "may", "is permitted to", "has the right to".
5. **Definitions**: Formal definitions of terms (typically in a "Definitions" section).
6. **Conditions**: Clauses that impose conditions ("provided that", "if", "subject to").
7. **Exceptions**: Carve-outs from obligations/prohibitions ("except", "unless", "notwithstanding").
8. **Penalties**: Consequences for non-compliance.
9. **Cross-references**: "See Section X.Y", "as defined in Article Z".

### Edge Identification

1. **references**: Clause A explicitly cites Clause B.
2. **conflicts-with**: Two clauses impose contradictory requirements (e.g., one says "data retained for 7 years", another says "data deleted after 2 years").
3. **depends-on**: Clause A can only be satisfied if Clause B is met first.
4. **amends**: Clause B modifies or supersedes Clause A.
5. **supercedes**: Newer clause replaces older one.
6. **part-of**: Sub-clause relationship (3.2.1 is part of 3.2).
7. **implies**: Logical implication between clauses.

### Hyperedges

1. **conflict-group**: Set of 2+ clauses that together create an inconsistency or circular requirement.
2. **compliance-chain**: Sequence of clauses that must all be satisfied for full compliance on a topic.
3. **policy-set**: Group of clauses covering the same subject area from different documents.

### Confidence Scoring

- **EXTRACTED**: The clause/relationship is explicitly stated in the text.
- **INFERRED**: The relationship is strongly implied by context or standard legal interpretation.
- **AMBIGUOUS**: The text is unclear, uses vague language, or the relationship is speculative.

### Deep Mode (DEEP_MODE=true)

When deep mode is enabled:
- Split clauses at the sentence level (finer granularity).
- Extract implicit obligations from passive voice constructions.
- Identify indirect conflicts (e.g., Clause A + Clause B together contradict Clause C, even though A and B are individually consistent).
- Extract jurisdictional information and territorial scope for each clause.
- Track effective dates and expiration dates as separate attributes.

### Document-Specific Patterns

**Contracts**: Pay attention to parties, consideration, term/duration, termination clauses, limitation of liability, indemnification.

**Policies**: Look for scope/applicability, effective date, responsible parties, enforcement mechanisms, review cycles.

**Regulations**: Extract regulatory body, compliance deadlines, reporting requirements, exemption criteria, penalty schedules.

**Guidelines**: Distinguish mandatory language from advisory language. Note that "should" indicates recommendation while "shall" indicates requirement.

### Vision/Documents

If any file is a PDF or image:
1. Read the text content (OCR if needed).
2. Extract the same nodes/edges/hyperedges.
3. Mark confidence as INFERRED for OCR-extracted text unless confidence is very high.