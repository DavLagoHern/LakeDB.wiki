# Roadmap to 1.0

![LakeDB Beta 5.2 review-first roadmap](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/docs/assets/roadmap/lakedb-roadmap-beta-5.2.png)

## Foundation → Beta 3 → Beta 4 → Beta 5 → 1.0

| Stage | Direction |
| --- | --- |
| **SQL foundation** | Independent workspaces, schema-aware editing, safe data tools, database operations and recovery. |
| **Beta 3** | QuerIA natural-language documents, grounded SQL, visible review, explicit local execution and privacy opt-in. |
| **Beta 4 — complete** | Reusable business context, Normal and Agentic generation, cross-database relationships, structure and index inspection, `EXPLAIN` review and Beta Tester feedback. |
| **Beta 5.2 — current** | Selective database comparison, separated review and migration actions, reusable object definitions and explicit production writes. |
| **1.0 — direction** | Measured quality, trusted signing and distribution, compatibility validation, accessibility and product polish. |

The roadmap is direction, not a fixed schedule.

Beta 5.2 makes database work review-first: choose the objects and checks that
matter, inspect a readable summary, and move to explicit migration actions only
when ready. Definitions for views, routines, triggers and events retain their
connection context and production safeguards.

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

A documented MySQL/MariaDB/SQLite and operating-system matrix, packaged smoke tests on
all platforms, retained-beta upgrade tests and a release-candidate soak.

See [Version History](Version-History) for build-level changes.
