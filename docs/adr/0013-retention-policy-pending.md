# Retention policy pending team agreement

## Status
Accepted interim decision

## Context
Rootlog can contain approved chat excerpts, immutable Event Records, editable Learnings, embeddings, AI-generated derivatives, and audit history. The team has not yet agreed on applicable internal retention requirements.

## Decision
Rootlog implements no automatic retention-based deletion until the team agrees on a documented retention policy.

Archiving remains a reversible visibility action only; it is not deletion. Event Records, Learning revisions, embeddings, and AI-generation metadata remain retained under the existing access controls. Any future automated deletion or irreversible purge requires a new retention decision, an implementation design, and a migration plan.

## Consequences
- The initial implementation must not schedule retention-deletion jobs.
- Storage use must be monitored while retention is undecided.
- The team must decide retention periods, deletion authority, legal/security exceptions, backup retention, and treatment of derived data before automatic deletion is introduced.
