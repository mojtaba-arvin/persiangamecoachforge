# Evidence and provenance

## Purpose

The product concept depends on game-specific performance evidence. Before any coaching conclusion can be trusted, the project must learn where that evidence comes from, what it represents, and how its limitations should be communicated.

No evidence ingestion, parsing, analysis, or provenance system is currently established by the available repository evidence.

## Discovery questions for evidence quality

- What exact game, version, mode, role, session, and time window does a record describe?
- Who created or exported the evidence, and does the player have permission to share it?
- Is the record complete, sampled, manually entered, transformed, or inferred?
- Can an observation be traced back to the source record and the relevant context?
- What uncertainty, missing fields, patches, or version changes could affect interpretation?
- How can a player challenge an incorrect observation or add context?

## Principles to evaluate

These are proposed evaluation principles, not implemented guarantees:

1. Keep source facts distinguishable from derived observations and coaching hypotheses.
2. Preserve enough context to avoid comparing unlike games, modes, roles, or versions.
3. Make missing, stale, incomplete, or uncertain evidence visible.
4. Avoid presenting a correlation or isolated event as proof of skill, cause, or improvement.
5. Use synthetic examples in public documentation, tests, and demonstrations until safe data-handling rules are defined.
6. Establish consent, permitted use, access, retention, and deletion rules before collecting player-linked records.

## No unsupported conclusions

Do not invent performance scores, benchmark thresholds, game-specific metrics, data schemas, APIs, vendor integrations, or analysis accuracy claims. A future design must be based on selected game contexts and validated evidence sources.
