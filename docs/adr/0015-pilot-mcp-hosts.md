# Pilot MCP host support

## Status
Accepted

## Context
Rootlog is accessed by AI agents through MCP. The pilot team uses Cursor, ChatGPT/Codex, Claude Code, and Zed Agent. Different hosts can vary in remote MCP transport support, static-header handling, credential storage, tool approval UX, and support for MCP instructions or skills.

## Decision
Rootlog's first pilot officially targets these MCP hosts:

- Cursor;
- ChatGPT/Codex;
- Claude Code;
- Zed Agent.

Rootlog exposes a standard remote Streamable HTTP MCP endpoint behind Traefik and authenticates calls with a personal bearer token. Each target host must receive a tested, client-specific setup guide that covers endpoint configuration, safe local token storage, connection verification, tool approval behavior, and the Rootlog investigation skill workflow.

Support is not considered complete merely because a host can connect. The compatibility test suite must exercise authentication, tool discovery, Quick Capture, a Team-visible Investigation, typed statement recording, authorization failures, and a publication-confirmation flow for every target host.

## Consequences
- Rootlog does not promise support for all MCP-capable clients during the MVP.
- Client compatibility becomes an explicit pilot acceptance and regression-testing responsibility.
- If a target host cannot supply the bearer token to the remote endpoint safely, its supported configuration must use a documented secure bridge or be deferred until a safe alternative exists.
