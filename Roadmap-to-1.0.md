# Roadmap: 1.0 and beyond

![LakeDB 1.1.0 roadmap](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/docs/assets/roadmap/lakedb-roadmap-1.1.0.png)

## Foundation → Beta 3 → Beta 4 → Beta 5 → Beta 6 → Beta 7 → Beta 8 → 0.9 → 1.0 → 1.1

| Stage | Direction |
| --- | --- |
| **SQL foundation** | Independent workspaces, schema-aware editing, safe data tools, database operations and recovery. |
| **Beta 3** | QuerIA natural-language documents, grounded SQL, visible review, explicit local execution and privacy opt-in. |
| **Beta 4 — complete** | Reusable business context, Normal and Agentic generation, cross-database relationships, structure and index inspection, `EXPLAIN` review and Beta Tester feedback. |
| **Beta 5 — complete** | SQLite, visual relationships, system schemas and reviewable access management. |
| **Beta 6 — complete** | Native PostgreSQL connections, metadata, safe editing, design, exports, operations, transfer paths and review-first AI. |
| **Beta 7 — complete** | Reliable connection recovery, focused database refresh and clearer shared search, building on structure-first comparison, explicit data checks and reviewable migrations. |
| **Beta 8 — complete** | Independent windows in one app, shared saved connections, restored workspaces and Apple distribution preparation. |
| **0.9.0 — released** | Clearer QuerIA cards, refinement and clarification; pending Enterprise access checks; initial Redshift transports with live AWS validation pending. |
| **1.1.0 — current** | Codex connection tabs and server-side result tools. |
| **1.0.0 — released** | Consistent interface scaling, readable numeric/empty cells, direct row-limit settings and background query notifications. |
| **Next directions** | SQL parameters, row-level differences, live Redshift validation and wider compatibility. |

The roadmap is direction, not a fixed schedule.

0.9.0 improves QuerIA and Enterprise access and introduces initial Redshift
transports. Live AWS validation, compatibility and upgrade checks remain gates
with Redshift remaining experimental in 1.0. Read [Redshift](Redshift) for requirements and limits.

Beta 8.0 adds independent window workspaces with shared saved connections and
credentials. Apple sign-in, subscriptions and deletion are prepared in the
Apple edition; App Store availability follows review separately.

Beta 7.3 improves lost-connection recovery, makes Retry open a fresh session,
refreshes the database affected by routine SQL schema changes and clarifies
shared search with a link button and tooltips. It continues the Beta 7 milestone;
the existing roadmap artwork is retained.

Beta 7.2 refreshes the explorer after successful metadata-changing SQL and
starts table analysis with structure checks only. Exact counts and full-content
checksums remain opt-in, results identify which checks matched, and migration
plans explain Merge versus Replace data. Local foreign-key schema names no
longer create a false difference by themselves. Access-management refreshes
preserve the selected scope, and definition preparation uses bounded
concurrency.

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

## Continuing quality work

### AI quality

A repeatable evaluation set must cover direct and agentic table selection,
relationships, dates, joins, indexes, placeholders, writes, DDL and unsafe
output.

### Privacy and control

No service request before opt-in; no credentials, rows or results sent; no
retained questions, generated SQL, selected business context or schema names;
bounded investigation; and visible review before every execution.

### Signed distribution

Apple Developer ID signing and notarization are already delivered for macOS,
and every package includes checksums. Windows 1.0 is unsigned; trusted Windows
signing remains future work. Broader clean-machine installation and upgrade
testing continue alongside releases.

### Stability and compatibility

A documented PostgreSQL/MySQL/MariaDB/SQLite and operating-system matrix, packaged smoke tests on
all platforms, retained-beta upgrade tests and a release-candidate soak.

See [Version History](Version-History) for build-level changes.
