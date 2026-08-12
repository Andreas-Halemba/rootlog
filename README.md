# Rootlog

> Turn AI-assisted mistakes into engineering intelligence.

Rootlog is an open-source, internal-first Laravel application for turning AI-assisted development mistakes, investigations, and positive learnings into shared engineering knowledge.

AI agents connect through Rootlog's remote MCP interface. A separate investigation skill guides agents through blameless, evidence-oriented capture and post-mortem workflows. Rootlog stores immutable Event Records, collaboratively maintained Learnings, revisions, related-record suggestions, and manually published weekly digests.

## Status

Rootlog is in early development. The repository contains the Laravel application scaffold and documented product and architecture decisions; it is not ready for production use.

## Core principles

- **Explicit sharing:** Rootlog receives only context a user chooses to share.
- **Blameless and evidence-oriented:** facts, hypotheses, findings, and unknowns remain distinct.
- **Collaborative by default:** Team Members work as peers; no Lead or Investigation Owner approval gate exists.
- **Secure by design:** personal MCP tokens are revocable bearer credentials, server-side AI credentials never reach clients, and secrets must never enter this public repository.
- **Human publication:** post-mortems and weekly digests require explicit Team Member publication.

## Technical direction

- Laravel 13 and PHP 8.4
- Inertia, Vue 3, TypeScript, and Tailwind
- PostgreSQL with `pgvector` for relational data, full-text search, and semantic retrieval
- Redis, Horizon, and the Laravel scheduler for asynchronous processing
- An internal OpenAI-compatible endpoint for structured AI generation and embeddings
- Remote Streamable HTTP MCP behind Traefik, using personal bearer tokens
- Docker Compose and FrankenPHP/Octane in production; Laravel Herd and native services locally

## Documentation

- [Product requirements document](docs/PRD.md)
- [Shared domain language](CONTEXT.md)
- [Architecture decision records](docs/adr/)

The ADRs are the source of truth for decisions that are costly to reverse, including data architecture, deployment, authentication, collaboration, retention, and open-source secret handling.

## Local development

Rootlog uses [Laravel Herd](https://herd.laravel.com/) for Docker-free local development. Install or start Herd services for PostgreSQL (with `pgvector`) and Redis before running the application.

```bash
composer setup
composer check
```

`composer setup` installs PHP and JavaScript dependencies, creates a local `.env` from `.env.example` when necessary, generates an application key, runs migrations, and builds frontend assets.

`composer check` runs Pest, Laravel Pint, Larastan/PHPStan, TypeScript checking, the Vite production build, and repository secret scanning when `gitleaks` is installed.

Copy `.env.example` to `.env` only through the setup command or manually for local use. Never commit `.env`, MCP tokens, database passwords, AI gateway credentials, or real production host details.

## Supported MCP pilot hosts

The planned first pilot supports and validates Cursor, ChatGPT/Codex, Claude Code, and Zed Agent. Client-specific setup guides will be added with the remote MCP implementation.

## Contributing

Contributions are welcome once the initial foundation is in place. Read the PRD and relevant ADRs before proposing architectural changes.

Do not include secrets, tokens, passwords, credential-bearing URLs, private certificates, or production configuration in commits, documentation, tests, fixtures, screenshots, or issues. Report a suspected security issue privately to the maintainers rather than opening a public issue with sensitive details.

## License

The license will be added before the first public release.
