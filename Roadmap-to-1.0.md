# Roadmap to 1.0

![LakeDB Beta 7.1 roadmap](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/docs/assets/roadmap/lakedb-roadmap-beta-7.1.png)

## Foundation → Beta 3 → Beta 4 → Beta 5 → Beta 6 → Beta 7 → 1.0

| Stage | Direction |
| --- | --- |
| **SQL foundation** | Independent workspaces, schema-aware editing, safe data tools, database operations and recovery. |
| **Beta 3** | QuerIA natural-language documents, grounded SQL, visible review, explicit local execution and privacy opt-in. |
| **Beta 4 — complete** | Reusable business context, Normal and Agentic generation, cross-database relationships, structure and index inspection, `EXPLAIN` review and Beta Tester feedback. |
| **Beta 5 — complete** | SQLite, visual relationships, system schemas and reviewable access management. |
| **Beta 6 — complete** | Native PostgreSQL connections, metadata, safe editing, design, exports, operations, transfer paths and review-first AI. |
| **Beta 7 — current** | Expired-password recovery, customizable shortcuts, clearer history and reviewable model and table migrations. |
| **1.0 — direction** | Measured quality, trusted signing and distribution, compatibility validation, accessibility and product polish. |

The roadmap is direction, not a fixed schedule.

Beta 7.1 adds customizable shortcuts, clearer history and server information.
Model comparison avoids row scans; selected-table analysis checks counts,
content, structure and partitions. Migration plans can be executed after review
or exported as SQL, including supported MySQL/MariaDB `ALTER TABLE` statements.

Beta 7.0 adds an expired MySQL password dialog with confirmation, server policy
handling and secure saved-credential updates. It preserves horizontal position
in wide table grids and displays activated organization branding.

Beta 6 adds PostgreSQL across the complete LakeDB workflow. Engine-specific
catalogs, types, quoting and capabilities preserve explicit SQL review and
production safeguards.

Beta 6.3 adds prioritized, dialect-aware keyword completion, faster and more
legible relationship maps across all four engines, and actionable recovery
states when a database or LakeDB Service cannot be reached.

## Gates before 1.0

### AI quality

A repeatable evaluation set must cover direct and agentic table selection,
relationships, dates, joins, indexes, placeholders, writes, DDL and unsafe
output.

### Privacy and control

No service request before opt-in; no credentials, rows or results sent; no
retained questions, generated SQL, selected business context or schema names;
bounded investigation; and visible review before every execution.

### Signed distribution

Apple Developer ID signing and notarization, trusted Windows signing,
clean-machine installation tests, checksums and verified upgrade paths.

### Stability and compatibility

A documented PostgreSQL/MySQL/MariaDB/SQLite and operating-system matrix, packaged smoke tests on
all platforms, retained-beta upgrade tests and a release-candidate soak.

See [Version History](Version-History) for build-level changes.
