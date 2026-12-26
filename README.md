# PersianGameCoachForge

**A competitive gaming coaching concept for Persian-speaking players.**

PersianGameCoachForge explores how game-specific performance evidence could be translated into focused practice, improvement goals, and useful feedback for Persian-speaking competitive players.

The project is at the product-discovery and documentation stage. The repository description establishes the product direction, not a claim that a coaching application, analytics pipeline, or game integration is already implemented.

## Product concept

The concept has three connected parts:

1. **Understand performance evidence** in the context of a particular game and competitive activity.
2. **Turn observations into focused practice** rather than generic advice.
3. **Support improvement over time** through goals and feedback that players can review.

The evidence formats, supported games, analysis methods, coaching model, and feedback workflow remain open discovery questions.

## Intended audience

Persian-speaking players who participate in competitive gaming and want structured, game-specific support for practice and improvement. The exact player segments, game genres, skill levels, and competitive contexts have not yet been selected.

## Current project status

This repository currently provides the inherited engineering baseline and product-discovery documentation. It does not establish that the following exist:

- game integrations, telemetry ingestion, replay or match-history processing;
- automated performance scoring, player ranking, recommendations, or an AI coaching model;
- a coach marketplace, human-coach network, or certified coaching service;
- player accounts, social features, payments, or a deployed application;
- data-retention, privacy, security, anti-cheat, or regulatory controls beyond the repository's inherited engineering baseline.

These are not accepted requirements or delivered capabilities. See [capability scope](docs/capability-scope.md) and [product discovery questions](docs/product-discovery-questions.md).

## Product documentation

- [Product overview](docs/product-overview.md) — the accepted concept and its boundaries.
- [Capability scope](docs/capability-scope.md) — what is established, hypothetical, and unknown.
- [Evidence and provenance](docs/evidence-and-provenance.md) — questions for trustworthy use of performance evidence.
- [Hypothesized user journeys](docs/user-journeys.md) — discovery hypotheses, not implemented workflows.
- [Product discovery questions](docs/product-discovery-questions.md) — decisions that need evidence before requirements are accepted.
- [Documentation index](docs/product-documentation-index.md) — navigation across product documents.
- [Product positioning and repository metadata](docs/project-positioning.md) — public description, audience, and topics.

## Engineering baseline

This repository retains its inherited engineering and agent-work governance while product requirements are discovered.

- The canonical public Agent Skills catalog is at [.agents/skills/README.md](.agents/skills/README.md).
- Repository-specific agent guidance is in [AGENTS.md](AGENTS.md).
- The inherited Pending Work recovery contract is documented in [docs/architecture/pending-work-recovery.md](docs/architecture/pending-work-recovery.md); it describes repository engineering workflow, not a PersianGameCoachForge product capability.
- The original template README and positioning are preserved at [docs/bootstrap-template-reference.md](docs/bootstrap-template-reference.md) and [docs/bootstrap-template-positioning.md](docs/bootstrap-template-positioning.md).

## Contributing

Product changes should be grounded in explicit discovery evidence. Keep open questions visible, use synthetic examples in public documentation and tests, and do not imply support for a game, data source, analysis method, or coaching outcome until it is implemented and verified.

See [CONTRIBUTING.md](CONTRIBUTING.md), [repository governance](docs/repository-governance.md), and [security policy](SECURITY.md).

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE).
