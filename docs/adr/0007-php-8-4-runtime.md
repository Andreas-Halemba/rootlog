# PHP 8.4 runtime

## Status
Accepted

## Context
Laravel 13 requires PHP 8.3 or newer. Rootlog uses Herd for local development and FrankenPHP in production, so both environments need one supported runtime baseline.

## Decision
Rootlog requires PHP 8.4 for local development, automated tests, and production containers.

The committed Herd configuration isolates the project to PHP 8.4. The FrankenPHP image and CI runtime use PHP 8.4 as well.

## Consequences
- Application dependencies, static analysis, and tests may use PHP 8.4 language and runtime features.
- Every production image and CI job must pin a PHP 8.4-compatible base/runtime.
- Raising the PHP baseline later requires an explicit dependency and deployment compatibility review.
