# Team-visible investigations and post-mortems

## Status
Accepted

## Context
Quick Captures are private by default so contributors can refine low-friction, potentially incomplete notes before sharing. Investigations and post-mortems serve a different purpose: they need early collaboration, shared evidence gathering, and visible proof of Rootlog's team value.

## Decision
A new Investigation starts visible to its selected Team. When no specific Team is selected, it starts in the Default Team. Its working statements, timeline, evidence, draft post-mortem, and approved revisions are visible to members of that Team, subject to standard authorization.

A caller may explicitly select `private` visibility only when an investigation requires restricted handling. Private investigations must not contribute content to results, patterns, or digests outside their authorized audience.

## Consequences
- Team members can contribute evidence and reduce duplicated investigation work from the beginning.
- Rootlog's shared feed and investigation views show meaningful activity during adoption.
- The investigation-start UI and MCP tool must default to the selected Team scope rather than private visibility.
- Restricted investigations remain possible, but are an explicit exception.
