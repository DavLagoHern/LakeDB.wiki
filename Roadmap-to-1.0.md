# Roadmap to 1.0

![LakeDB Beta 3.0 product and QuerIA roadmap](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/roadmap/lakedb-roadmap-beta-3.0.png)

Beta 3.0 establishes LakeDB as a complete SQL client with an optional,
reviewable AI workflow. QuerIA prepares one schema-aware SELECT, DML or DDL
statement, shows it and waits for explicit local execution.

## Actual → Beta 3.0 → 1.0

| Stage | Direction |
| --- | --- |
| **Actual** | Complete local SQL foundation: independent workspaces, schema-aware editing, safe data tools, database operations and recovery. |
| **Beta 3.0 — new** | QuerIA natural-language documents, grounded SELECT, DML and DDL, visible SQL, explicit local execution and privacy opt-in. |
| **1.0 — direction** | Ideas include deeper understanding of tables, fields, relationships, indexes, procedures and SQL objects, measured quality, stable privacy, signed delivery and product polish. |

The roadmap is direction, not a fixed schedule. Safety findings, product
learning and real database workflows can change scope or order.

## Gates before 1.0

### AI quality

A repeatable evaluation set must cover grounding, syntax, dates, joins,
indexes, writes, DDL, clarification and rejection of unsafe output.

### Privacy and control

No service request before opt-in; no credentials, rows or results sent; no
retained questions, generated SQL or schema metadata; and a visible review step
before every execution.

### Signed distribution

Apple Developer ID signing and notarization, trusted Windows signing,
clean-machine installation tests, checksums and verified upgrade paths.

### Stability and compatibility

A documented MySQL/MariaDB and operating-system matrix, packaged smoke tests on
all platforms, upgrade tests from retained beta lines and a release-candidate
soak with no critical data or credential blockers.

### Product polish

Complete accessibility review, performance budgets, onboarding, recovery,
known-limit and troubleshooting documentation, and a frozen 1.0 candidate
scope.

See [Version History](Version-History) for build-level changes.
