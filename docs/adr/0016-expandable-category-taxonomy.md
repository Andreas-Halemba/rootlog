# Expandable initial category taxonomy

## Status
Accepted

## Context
Rootlog needs a small, consistent category set for useful filtering, trend analysis, pattern detection, and weekly digests. A fixed taxonomy that cannot change will become inaccurate as the team's practices and AI tooling evolve.

## Decision
Rootlog starts with these canonical categories:

- Hallucination / false claim;
- Context or prompt problem;
- Insufficient validation or tests;
- Tooling or integration problem;
- Security or privacy;
- Architecture or design;
- Process or collaboration;
- Positive learning or best practice.

The taxonomy is controlled but expandable. Administrators may add, rename, deprecate, merge, or define aliases for categories. Deprecation prevents new selection without rewriting historical records. Merging maps future use and reporting to the canonical category while preserving the original category assignment in each Event Record, Learning revision, and audit history.

AI may suggest existing canonical categories and tags, but cannot silently create new categories.

## Consequences
- Initial analytics are comparable without preventing future vocabulary changes.
- Taxonomy management and category aliasing are MVP administration features, not deferred custom-taxonomy work.
- AI categorization output must distinguish a canonical category suggestion from free-form tags.
