# Herd-native local development

## Status
Accepted

## Context
Rootlog developers use Laravel Herd locally and do not want Docker for local development. The production deployment remains Docker Compose on a Linux host.

## Decision
Local development uses Laravel Herd to serve the application and Herd Pro services for PostgreSQL and Redis. The local PostgreSQL service must include `pgvector` so migrations and semantic retrieval are exercised against the production database capabilities. PHP and Node tooling run natively through Herd and the local shell; Docker Compose is not a local-development prerequisite.

A committed `herd.yml` describes the required PHP version and Herd services. Local environment variables point Laravel to the Herd-managed PostgreSQL and Redis instances.

## Consequences
- Local setup is fast and does not require Docker Desktop.
- Developers must have Herd Pro, or install compatible local PostgreSQL with `pgvector` and Redis independently.
- Production-specific Compose, Traefik, and FrankenPHP behavior is validated by CI or an explicit deployment/staging workflow, rather than every local request.
