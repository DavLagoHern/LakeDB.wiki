<p align="center"><img src="https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/docs/assets/lakedb-logo.png" width="480" alt="LakeDB"></p>

<p align="center"><strong>A local-first, multi-database desktop client with reviewable AI.</strong></p>

<p align="center">PostgreSQL · MySQL · MariaDB · SQLite</p>

![LakeDB 1.0 — Your databases. Your next move.](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/docs/assets/releases/1.0.0/lakedb-1.0.0-1920x1080.png)

## Current release: 1.1.0

Use [Codex in a database tab](Using-Codex) to inspect a connection, ask questions
about SQL and review proposed changes. Supported large results can be sorted,
filtered and searched on the server. See the [1.1.0 release notes](https://github.com/DavLagoHern/LakeDB/releases/tag/v1.1.0).

## LakeDB 1.0.0

1.0 drops the beta release label and adds consistent interface scaling,
readable numeric and empty result cells, direct row-limit settings and optional
background query notifications without SQL or result data. Existing profiles
are preserved. Install manually when coming from historical `1.0.0-beta.*`
builds; older updater channels may not offer the transition.


QuerIA now keeps each request, SQL and numbered Run action together. Refine a
selected query or start an independent question. Focused clarification resolves
real ambiguity after metadata inspection; generating SQL never executes it.
Read [Using QuerIA](Using-QuerIA) for the workflow and privacy boundary.

Enterprise login connects directly, and pending requests keep a Check access
button. Connections, field help, initial SQL tabs and migration views are clearer.

Initial [Amazon Redshift](Redshift) support uses the official Python connector
or AWS Data API. Redshift remains experimental while live AWS validation is pending; unsupported
tools remain disabled. Direct connections require an external Python environment.

Independent windows and shared connections from Beta 8 remain available; see
[Independent Windows](Independent-Windows). Apple's App Store distribution
continues through its own review and update channel.

Read the [1.0.0 release notes](https://github.com/DavLagoHern/LakeDB/releases/tag/v1.0.0).

### Also included from Beta 7.2

Create or alter an object in SQL and see the explorer refresh automatically,
including changes completed before a later script error. Table comparison
starts with structure; exact row counts and content checksums are explicit
choices. Results say which checks matched, and migration plans explain **Merge**
and **Replace data** before execution.

Beta 7.2 also avoids false foreign-key differences caused only by different
local schema names and preserves your permission scope when refreshing access
details. Read the [release notes](https://github.com/DavLagoHern/LakeDB/releases/tag/v1.0.0-beta.7.2)
and the [comparison and migration guide](Backup-Import-and-Migrations).

## Start here

1. [Install LakeDB](Installation) and check [Compatibility](Compatibility).
2. Follow [Getting Started](Getting-Started).
3. Configure [connections, SSL and SSH](Connections-SSL-and-SSH), or open a
   [SQLite file](SQLite-Files).
4. Learn the [SQL Editor](SQL-Editor) and [Tables and Safe Editing](Tables-and-Safe-Editing).

## Your workspace

Each connection keeps its own SQL tabs, table tabs, selected namespace and
layout. LakeDB restores documents and session state; production connections
return disconnected and reconnect when you choose them.

![Multiple connections with independent SQL and table tabs](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/multitab.png)

The client includes schema-aware completion, personal SQL formatting,
configurable shortcuts, filtered history, Explain plans, transactions, Quick
Open, streaming exports and database tools. Features follow each engine's
capabilities: [PostgreSQL](PostgreSQL) has a native runtime, while
[SQLite](SQLite-Files) works with local files and omits unsupported server tools.

Use [Backup, Import and Migrations](Backup-Import-and-Migrations) for importing
SQLyog or DBeaver profiles, configuration recovery and reviewable database
changes. Structure comparison queries metadata; optional counts, checksums and
data copies can still be expensive. Review the work before running it against
a production database.

## Optional, reviewable AI

QuerIA starts disabled. You can activate it after reviewing the privacy notice
and beta terms in **Settings**. Normal generation returns a direct SQL draft;
Agentic generation can inspect relevant structures, relationships, indexes and
SELECT plans before returning visible SQL. Execution always remains explicit.

QuerIA requests exclude credentials, rows and query results. Codex has a separate [data-sharing boundary](Using-Codex). Questions, selected
business context, generated SQL and schema metadata are processed temporarily
and are not retained. Reusable context profiles stay local. Read
[Using QuerIA](Using-QuerIA) and [Privacy](Privacy) for the exact boundary.

## Updates, feedback and help

Official macOS packages are Developer ID signed and Apple notarized. Windows 1.1.0 packages are unsigned. Every download has a SHA-256 file; updates are
installed only after an explicit action. See [Installation](Installation) and
[Updates, Recovery and Restores](Updates-Recovery-and-Restores).

Request Beta Tester access from **Settings → Account** using a short description
of the workflow you want to test. Keep credentials and confidential data out of
feedback.

- [Troubleshooting](Troubleshooting) and [Frequently Asked Questions](Frequently-Asked-Questions)
- [Community, Ideas and Requests](Community-Ideas-and-Requests)
- [Version History](Version-History) and [Roadmap to 1.0](Roadmap-to-1.0)
- [Report a bug](https://github.com/DavLagoHern/LakeDB/issues/new?template=bug-report.yml)
