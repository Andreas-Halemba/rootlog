# Minimal local quality baseline

## Status
Accepted

## Context
Rootlog needs reliable feedback for authorization, immutable-record rules, MCP tools, queued AI processing, and the Inertia/Vue frontend. The team wants a useful baseline without committing early to a CI vendor, coverage target, E2E framework, or release automation.

## Decision
Rootlog includes these local quality tools from the initial scaffold:

- Pest for automated tests;
- Laravel Pint for PHP formatting;
- Larastan/PHPStan for static analysis;
- TypeScript type checking and a Vite production build for the frontend.

The project exposes two Composer CLI entry points:

- `composer setup` installs PHP dependencies and JavaScript dependencies;
- `composer check` runs the complete local quality gate: Pest, Pint in check mode, Larastan/PHPStan, TypeScript checking, and the Vite production build.

The exact CI provider, E2E testing, coverage thresholds, mutation testing, staging, and release automation remain intentionally undecided. A future CI workflow should invoke `composer check` instead of duplicating its individual commands.

## Consequences
- Developers have one consistent setup command and one consistent pre-push validation command.
- Quality tooling is available from day one without prescribing a heavyweight delivery process.
- The scaffold must keep Composer scripts and NPM scripts composable so checks can be extended later.
