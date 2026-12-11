---
name: mongodb-optimization
description: >
  Design, troubleshoot, and optimize MongoDB data models, queries, indexes,
  aggregation pipelines, and operational settings using evidence and safe
  migration practices. Use when developing or reviewing MongoDB-backed services.
---

# MongoDB Optimization

## Objective
Improve MongoDB query latency, throughput, storage efficiency, and operational reliability without compromising correctness, consistency, or data safety. Diagnose with representative workload evidence before changing schemas, indexes, or application behavior.

## Diagnose before optimizing
- Identify MongoDB server version, deployment topology (standalone, replica set, or sharded cluster), driver/ODM version, collection sizes, document sizes, and workload patterns.
- Capture representative query filters, projections, sorts, limits, aggregation pipelines, read/write patterns, and latency targets.
- Use `explain("executionStats")` or the equivalent driver/Compass explain facility to inspect winning plans, keys/documents examined, returned documents, execution stages, and sort behavior.
- Review profiler/slow-query data carefully; apply profiling thresholds and retention controls to avoid excessive overhead or sensitive-data exposure.
- Distinguish database execution time from application, network, connection-pool, and serialization overhead.
- Do not claim an optimization is effective until it is measured against representative data and load.

## Data modeling
- Choose embedding versus referencing based on access patterns, document growth, relationship cardinality, update frequency, and consistency requirements.
- Embed bounded data that is commonly read and updated with its parent when this reduces round trips and duplication remains manageable.
- Reference large, unbounded, independently queried, or many-to-many data.
- Avoid unbounded arrays and documents approaching the BSON document size limit.
- Design for atomicity: single-document writes are atomic; multi-document workflows require deliberate transaction and consistency design.
- Use schema validation where practical to protect data quality.
- Define stable field types and avoid inconsistent representations of the same logical value.
- Consider document growth, hot documents, write contention, and shard-key implications before choosing a model.

## Query optimization
- Filter early and selectively; return only required fields with projections.
- Apply pagination and bounded limits; prefer range/keyset pagination over large `skip` offsets for deep pagination.
- Make sort requirements explicit and support them with suitable indexes.
- Avoid fetching full documents when only a few fields are needed.
- Avoid N+1 query patterns from application code; batch reads or use suitable aggregation/lookups when appropriate.
- Use `$lookup` deliberately: verify join keys are indexed and inspect the pipeline plan and cardinality.
- Keep aggregation pipelines efficient: reduce documents early, project only needed fields, and avoid unnecessary stages or repeated transformations.
- Use bulk operations for suitable high-volume writes, while handling partial failures and retry semantics correctly.
- Avoid regex patterns that prevent index use; use an appropriate search capability for the requirement.
- Set appropriate query and operation time limits where supported; handle timeouts as failures, not as successful empty results.

## Index design
- Create indexes based on measured query and sort patterns, selectivity, and workload frequency.
- Evaluate compound index field order using equality, sort, and range requirements; verify with explain plans rather than applying rules mechanically.
- Consider partial, sparse, multikey, TTL, text, wildcard, and geospatial indexes only when their semantics match the use case.
- Remember that multikey indexes have array-related constraints and can increase index size.
- Avoid redundant, unused, or overly broad indexes; every index adds storage and write-maintenance cost.
- Review index size, cache pressure, build impact, and write amplification.
- Use hidden indexes or controlled testing where supported to assess index removal safely.
- Do not drop or build production indexes without an approved change plan, monitoring, and rollback approach.

## Aggregation pipeline standards
- Place selective `$match` stages as early as semantics allow.
- Use `$project` to reduce payload when it helps later stages or output size.
- Ensure `$sort` and `$group` operations are supported by suitable indexes or bounded inputs where possible.
- Understand memory limits and disk-spill behavior for blocking stages; do not enable disk use as a substitute for fixing an inefficient pipeline.
- Validate `$unwind` cardinality and avoid accidental document multiplication.
- For `$lookup`, project/filter on the foreign collection where supported and verify index usage.
- Test pipelines with realistic document distributions, not only tiny fixtures.

## Transactions, consistency, and concurrency
- Prefer atomic single-document updates when the data model supports them.
- Use multi-document transactions only when required; keep them short and avoid external network calls inside transactions.
- Understand read concern, write concern, read preference, retryable writes, and causal consistency requirements.
- Make retried operations idempotent where possible.
- Use conditional updates or version fields to prevent lost updates where concurrency matters.
- Handle duplicate-key and transient transaction errors explicitly.
- Never assume a read from a secondary is immediately consistent with a recent primary write.

## Connection and application-layer performance
- Reuse MongoDB clients rather than creating a new client per request.
- Configure connection pools and timeouts according to application concurrency and deployment limits.
- Close clients gracefully at application shutdown.
- Use the correct sync or async driver consistently; do not block an async event loop with synchronous database calls.
- Avoid excessive parallel queries that overwhelm the server or connection pool.
- Select only required BSON fields and avoid expensive repeated object mapping.
- Keep driver and server versions compatible and review upgrade notes before changing either.

## Replication and sharding
- For replica sets, monitor replication lag, elections, oplog window, and primary/secondary workload.
- Choose read preference based on consistency requirements, not latency alone.
- For sharded clusters, choose shard keys based on cardinality, distribution, query targeting, and write patterns.
- Avoid monotonically increasing shard keys that create hotspots unless the workload and design explicitly address them.
- Verify queries are targeted and understand scatter-gather behavior.
- Monitor chunk distribution, balancing, jumbo chunks, and shard-level resource skew.
- Do not change shard keys or topology without a reviewed migration and recovery plan.

## Security and operations
- Apply least-privilege database users and role-based access.
- Require TLS for network connections where appropriate and restrict network exposure.
- Store credentials in a secret manager or protected runtime configuration; never commit them.
- Avoid logging full documents, credentials, tokens, or personal data.
- Enable authentication and avoid exposing unauthenticated database ports publicly.
- Monitor CPU, memory, disk I/O, disk capacity, cache pressure, connections, locks, replication lag, slow queries, and index usage.
- Verify backup schedules and perform restore tests; a successful backup job alone does not prove recoverability.
- Plan upgrades, maintenance, and index builds according to the deployment topology and availability requirements.

## Testing and validation
- Test query results and semantics before and after optimization.
- Use representative data volume and distributions, including skewed and high-cardinality values.
- Compare latency percentiles, throughput, documents/keys examined, index size, CPU, memory, and write overhead.
- Include tests for missing fields, nulls, empty arrays, duplicate values, large documents, and concurrent updates.
- Validate behavior on the same MongoDB major version and topology used in the target environment where feasible.

## Safety guardrails
- Never run destructive commands such as `dropDatabase`, `drop`, mass deletes, or broad updates without explicit approval and a verified recovery plan.
- Do not execute production load tests, profiler changes, index drops, or schema migrations without authorization.
- Use backups or snapshots and a rollback plan before risky data/index changes.
- Mask real customer data in examples, logs, and reports.

## Required optimization report
For each proposed or completed optimization, provide:
1. Observed bottleneck and workload context.
2. Evidence (explain plan, metrics, profiler sample, or reproducible benchmark).
3. Proposed query, schema, index, or configuration change.
4. Expected benefits and trade-offs, including write/storage costs.
5. Test and measurement results before/after, if available.
6. Deployment and rollback plan.
7. Remaining risks and monitoring signals.

## Completion checklist
- Query semantics and API behavior remain correct.
- Explain plans and representative benchmarks support the change.
- Indexes are justified and redundant indexes are considered.
- Transaction, consistency, and retry behavior are understood.
- Tests and relevant lint/type checks pass.
- Operational, backup, security, and rollback considerations are documented.
