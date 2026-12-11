---
name: postgresql-optimization
description: >
  Design, troubleshoot, and optimize PostgreSQL schemas, SQL, indexes, transactions, and database operations using evidence and safe migration practices.
---

# PostgreSQL Optimization

## Diagnose before changing
- Capture the exact SQL, parameters, table sizes, row estimates, indexes, PostgreSQL version, and relevant workload context.
- Use `EXPLAIN (ANALYZE, BUFFERS)` only when safe to execute; remember ANALYZE runs the query.
- Compare estimated and actual rows, scan types, join strategy, sort/hash spills, buffer reads, and execution time.
- Check statistics freshness and query frequency before proposing changes.

## Query optimization
- Retrieve only required columns and rows.
- Avoid N+1 queries, unnecessary DISTINCT, repeated correlated work, and unbounded result sets.
- Use keyset pagination for large/changing datasets when suitable.
- Ensure predicates and join conditions are selective and type-compatible.
- Avoid applying functions/casts to indexed columns unless a matching expression index is justified.
- Prefer set-based operations over row-by-row application loops when appropriate.

## Index design
- Add indexes based on measured query patterns and selectivity, not speculation.
- Consider composite index column order, partial indexes, expression indexes, covering indexes, and index-only scan requirements.
- Account for write amplification, storage, vacuum, and maintenance costs.
- Avoid duplicate or redundant indexes.
- Verify that the planner actually uses the proposed index under representative conditions.

## Schema and transactions
- Use appropriate data types, NOT NULL, CHECK, UNIQUE, and foreign-key constraints.
- Define transaction boundaries and isolation requirements explicitly.
- Keep transactions short; avoid holding locks during external network calls.
- Understand lock levels and deadlock risks before DDL or bulk updates.
- Use safe production migration patterns, including staged expand/contract changes for risky schema updates.
- Do not run destructive DDL or large data rewrites without an approved backup, maintenance, and rollback plan.

## Operations
- Review connection pooling, max connections, autovacuum, bloat, WAL, backups, restore testing, and replication lag as relevant.
- Use least-privilege database roles and schema permissions.
- Never include credentials or sensitive data in SQL examples or logs.

## Deliverables
Provide the observed bottleneck, evidence, proposed SQL/index/migration, expected trade-offs, validation method, and rollback plan. Do not claim a performance improvement without measurement.
