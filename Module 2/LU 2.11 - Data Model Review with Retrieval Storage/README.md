# Incident Retrieval Schema

This project stores incident retrieval chunks in PostgreSQL with pgvector. The authoritative incident records live in `incidents`; each incident can have multiple independently embedded chunks in `incident_chunks`.

## Setup and Tests

Requirements: PostgreSQL with pgvector and pgTAP installed, plus Node.js and npm.

Start a PostgreSQL instance with the required extensions available, then run:

```bash
npm install
npm run db:reset
npm test
```

`npm run db:reset` recreates the `incident_retrieval_test` database and applies the migration. Do not use it against a database containing data you need.

## Retrieval-Model Decisions

### Decision 1: Per-chunk vector embeddings
Spec said: Store each chunk's embedding as a non-null `vector(1536)`.
Schema decided: `incident_chunks.embedding` is `vector(1536) NOT NULL`, with an HNSW index using `vector_cosine_ops`.
Reason: Native vectors support cosine similarity search and ANN indexing for retrieval.

### Decision 2: Cascade deletion
Spec said: `incident_chunks.incident_id` references `incidents.id` with `ON DELETE CASCADE`.
Schema decided: The `BIGINT NOT NULL` foreign key cascades deletes from `incidents`.
Reason: Chunks are derived data with no meaning after their authoritative incident is deleted; cascading prevents orphaned chunks.

### Decision 3: Denormalised filter metadata
Spec said: Store non-null `team_id BIGINT` and `severity TEXT` on each chunk.
Schema decided: `incident_chunks` stores both filter values alongside each chunk.
Reason: The retrieval query can filter candidates by team and severity while ranking by vector similarity.

## Rejected Shape

### Shape: One embedding column on `incidents`
What it was: A single `incidents.embedding` value intended to represent the incident's full description.
Why rejected: A long, multi-paragraph description must be split into multiple chunks, each with its own embedding.
What would break: One vector cannot preserve chunk-level retrieval granularity. Relevant passages would not be independently searchable or retrievable, reducing the ability to surface the specific text needed to ground a summary.
