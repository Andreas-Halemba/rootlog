# Structured collaborative investigation editing

## Status
Accepted

## Context
Rootlog is used by a peer team of senior developers and should enable Team members to contribute without creating an Investigation Owner, Lead, or other hierarchy bottleneck. At the same time, investigations must preserve provenance, contradictions, and a trustworthy publication history.

## Decision
Team members with access to an Investigation may directly add and edit working Observations, Evidence, Timeline Events, Hypotheses, Unknowns, and comments.

The synthesized Investigation content—summary, Findings, and proposed Actions—is collaboratively editable through revisions. Each revision records its contributor, timestamp, and change details. Statements are not silently overwritten: conflicting claims remain separate typed statements that can be explicitly linked as supporting or contradicting one another.

Any Team member with access to the Investigation may publish a post-mortem revision through an explicit confirmation. Publication produces an immutable published revision. Later changes create a subsequent revision rather than changing the published record.

## Consequences
- Evidence gathering is immediate and has no approval bottleneck.
- Rootlog must provide revision history, contributor attribution, and statement relations in its web UI and MCP tools.
- Any accessible Team member may publish a working draft, but publication remains a deliberate, auditable action.
- Concurrent-edit conflict handling must protect against one contributor unintentionally replacing another's changes.
