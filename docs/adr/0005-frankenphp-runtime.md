# FrankenPHP application runtime

## Status
Accepted

## Context
Rootlog is deployed through Docker Compose behind Traefik and needs a responsive HTTP runtime for the Inertia web application and remote MCP endpoints. A separate Nginx and PHP-FPM container pair would add operational complexity without a current requirement for it.

## Decision
The Rootlog web application and remote MCP service run in a FrankenPHP container using Laravel Octane's worker mode. Traefik proxies HTTP(S) traffic to this service.

Horizon workers and the scheduler remain separate Compose services; they do not run inside the long-lived web-worker process.

Code executed in long-lived workers must not retain request-specific mutable state. Application services must reset state correctly between requests, and deployments must reload Octane workers after a new application image is available.

## Consequences
- The web/MCP runtime requires fewer containers than Nginx plus PHP-FPM.
- Rootlog must include Octane-worker lifecycle checks in development, tests, and deployment procedures.
- Long-running or unreliable AI work remains queued rather than executing in a web worker.
- The Compose deployment needs a graceful worker reload or service replacement step after deployment.
