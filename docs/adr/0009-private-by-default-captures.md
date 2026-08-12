# Private-by-default Quick Captures

## Status
Accepted

## Context
Rootlog should make it easy to capture AI-assisted learnings without immediately filling the shared Default Team feed with incomplete, duplicate, or low-value entries. At the beginning of adoption, contributors need space to inspect and refine a capture before sharing it.

## Decision
A new Quick Capture defaults to `private` visibility. It is initially accessible only to its submitting Rootlog Account and explicitly invited users.

The submitter may later share the captured knowledge with a Team after review. Once shared, the resulting Learning follows Rootlog's collaborative Team-owned model: accessible Team members may refine, archive, and restore it, while the original private Event Record remains immutable and retains its provenance.

The default can be reconsidered after pilot evidence demonstrates that automatic Team sharing improves knowledge quality without creating noise.

## Consequences
- A capture is low-risk and low-friction for an individual developer.
- The Default Team feed begins as an intentionally shared knowledge base instead of an unfiltered inbox.
- Related-record retrieval, patterns, weekly digests, and AI processing must never disclose a private capture to users without access.
- The UI must make private status and the explicit sharing action clear.
