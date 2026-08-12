# Docker Compose deployment behind Traefik

## Status
Accepted

## Context
Rootlog is an internal single-tenant application and will run on a Dockerized Linux server. The team will deploy it with Docker Compose and expose it through a Traefik reverse proxy.

## Decision
Rootlog is deployed as Docker Compose services on the Linux host:

- a Laravel application service for web and remote MCP traffic;
- one or more Laravel queue-worker services managed by Horizon;
- a scheduler service that runs Laravel's scheduler;
- PostgreSQL with `pgvector`;
- Redis;
- Traefik as the externally facing reverse proxy and TLS termination point.

PostgreSQL and Redis use named Docker volumes backed by host-persistent storage. Application containers are stateless and replaceable. Traefik routes only the intended Rootlog HTTP(S) endpoints; PostgreSQL and Redis are private to the Compose network and are not publicly exposed.

## Consequences
- Deployment configuration, health checks, restart policies, backups, migrations, and secret injection must be defined for Docker Compose.
- Database migrations run as a controlled one-off deployment step, before application services receive new traffic.
- PostgreSQL backups are mandatory and must be tested through restore drills; Redis persistence is operationally useful but is not a substitute for PostgreSQL backups.
- Horizon workers and the scheduler scale as separate services without scaling the web/MCP service.
- Traefik owns TLS certificates and proxy headers; Laravel must be configured to trust the proxy correctly.
