# PostgreSQL

LakeDB Beta 6 adds PostgreSQL as a native engine, with PostgreSQL-specific
runtime behaviour rather than a MySQL compatibility layer.

## Included in Beta 6

- direct, SSH and TLS connections with PostgreSQL authentication and SSL modes;
- cancellable execution, explicit transactions and connection diagnostics;
- databases, schemas, `search_path`, tables, views, materialized views,
  functions, procedures, sequences and types;
- PostgreSQL quoting, filtering, pagination and typed values including JSONB,
  arrays, UUID, numeric, temporal and binary data;
- stable row-identity detection, optimistic editing and complete-query exports;
- table design, plans, schema backup/restore, comparison, transactional table
  copy, operations and roles where the connected role has permission;
- PostgreSQL-aware completion, diagnostics, QuerIA generation and AI fixes,
  with visible SQL and explicit local execution.

## Compatibility boundary

PostgreSQL 18 is the validated Beta 6 baseline. Versions 14–17 and managed
services are best effort while beta coverage expands. Partial and expression
indexes can be inspected but are not visually editable. Foreign tables can be
inspected, but complete foreign-table design and migration are not declared.
Cross-engine PostgreSQL/MySQL conversion is not available.

Feature controls remain capability-aware: LakeDB exposes an operation only
when its complete PostgreSQL runtime path exists. Normal read-only,
environment and destructive-SQL safeguards still apply.
