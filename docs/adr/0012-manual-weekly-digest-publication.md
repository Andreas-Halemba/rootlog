# Manual weekly digest publication

## Status
Accepted

## Context
Weekly Digests are generated from qualitative engineering records and AI-produced analysis. Even in a peer team without hierarchical approval, publishing an inaccurate or poorly framed digest can misrepresent the team's learnings.

## Decision
The scheduled process generates a Weekly Digest only as a draft. Rootlog never auto-publishes a digest after a time window or when no one edits it.

Any accessible Team Member may review, edit, and explicitly publish the draft. Each publication records the publishing Team Member, time, source records, generation metadata, and revision history.

## Consequences
- Every published digest has an explicit human accountability event without introducing a Lead approval gate.
- A missed review delays publication rather than publishing potentially misleading AI output.
- The dashboard must clearly distinguish draft from published digests and notify the relevant Team about pending drafts.
