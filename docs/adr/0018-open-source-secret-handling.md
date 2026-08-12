# Open-source secret handling

## Status
Accepted

## Context
Rootlog will be developed as an open-source project while connecting to security-sensitive systems: PostgreSQL, Redis, the internal AI gateway, SMTP, Traefik, and personal MCP tokens. A public repository must be safe to clone, inspect, fork, and contribute to without exposing any environment-specific credential.

## Decision
Secret protection is a non-negotiable Rootlog security rule.

- No real secret, password, API key, bearer token, private key, connection string with credentials, certificate, or production host detail may be committed to the repository, documentation examples, fixtures, screenshots, tests, or issue templates.
- `.env` files containing values are ignored. The repository contains only a reviewed `.env.example` with empty or clearly non-secret placeholders.
- Production and staging secrets are injected at runtime through the deployment environment; local secrets remain on each developer's machine.
- The internal AI gateway credential is server-side only. It must never be sent to the browser, an MCP client, queued-job output, or a user-visible error.
- Personal Rootlog MCP Tokens are shown once, stored only as secure hashes, redacted from logs, and never accepted through URLs or source-controlled configuration.
- Application, web, MCP, queue, exception, proxy, and audit logging must redact authorization headers, cookies, connection credentials, and known secret formats.
- Pull requests and releases require automated secret scanning. A detected secret is treated as an incident: revoke or rotate it, remove it from reachable history where appropriate, assess exposure, and document remediation.

## Consequences
- Compose manifests, `herd.yml`, and examples use environment-variable references, never real values.
- Test suites use fake credentials and Laravel AI fakes; they do not call internal services by default.
- Documentation must use placeholders such as `{{ROOTLOG_AI_API_KEY}}`, not credential-shaped example values.
- Secret scanning is part of `composer check` or an equivalent repository-local check before the first public release.
