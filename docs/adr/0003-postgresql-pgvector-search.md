# PostgreSQL, pgvector, and Redis processing

## Status
Accepted

## Context
Rootlog needs one durable store for its relational collaboration model, immutable Event Records, versioned Learnings, authorization scopes, full-text search, and semantic retrieval. The infrastructure provides Redis and can provision PostgreSQL with the `pgvector` extension enabled. MySQL would require a separate or provider-specific vector-search solution, while Laravel's first-party semantic-search support targets PostgreSQL with `pgvector`.

## Decision
Rootlog uses PostgreSQL, with the `pgvector` extension enabled, as its sole persistent application database. MySQL is not part of the Rootlog persistence architecture.

PostgreSQL stores relational application data, native full-text indexes, and embeddings associated with searchable knowledge. Semantic retrieval is scoped by Rootlog authorization before results are returned or exposed to AI processing.

Redis provides ephemeral infrastructure only: Laravel queue transport, Horizon operations, cache, rate-limit state, and distributed locks. It is not a source of record for Event Records, Learnings, revisions, or embeddings.

Embedding generation, related-record retrieval, pattern proposals, and weekly digest generation are queued, idempotent jobs. Creating an Event Record or editing a Learning never waits for an AI or embedding request. Failed processing preserves the original persisted data and can be retried.

The internal OpenAI-compatible AI endpoint provides embedding models. The selected embedding model and its dimensions are environment-configured and versioned with generated output so a changed model can be migrated or re-indexed deliberately.

## Consequences
- Rootlog has one transactional data store and no synchronization between MySQL and PostgreSQL.
- The MVP can provide both PostgreSQL full-text and pgvector semantic retrieval without another search service.
- PostgreSQL operations must support the `pgvector` extension, backup/restore, and vector-index monitoring.
- Search queries must always apply Team access constraints and exclude Archived Learnings before ranking results.
- Embeddings are derivatives of Learning content and must follow Rootlog retention and reprocessing policies.
