<p align="center"><img src="https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/lakedb-logo.png" width="480" alt="LakeDB"></p>

<p align="center"><strong>A local-first, multi-database desktop client with reviewable AI.</strong></p>

<p align="center">Currently supporting MySQL, MariaDB and SQLite.</p>

## Visible database context in Beta 5.4

![LakeDB Beta 5.4 community feedback update](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/docs/assets/releases/beta5.4/beta-5.4-release-1920x1080.png)

Open **View relationships** from a MySQL or MariaDB database in Object Explorer
to see real foreign keys and LakeDB-only relationships in one map. Real
constraints use solid lines; local relationships stay dashed, never alter the
database and are marked stale when a referenced table or column disappears.
Drag tables, pan the canvas and zoom with the mouse wheel.

MySQL and MariaDB system schemas now live in a collapsible group at the bottom
of Object Explorer, with `INFORMATION_SCHEMA` first. Beta 5.4 also adds
reviewable user and privilege management for connected accounts that have the
required server permissions.

## Community feedback update in Beta 5.3

LakeDB can learn your preferred SQL formatting from separate `SELECT`,
`INSERT`, `UPDATE` and `DELETE` examples. Detected rules appear while you type
and can be saved as **Custom: My Style**. Analysis is local and deterministic:
examples are never sent to QuerIA or another service, and Compact and Expanded
remain available unchanged. See [SQL Editor](SQL-Editor) and the original
[community Discussion #25](https://github.com/DavLagoHern/LakeDB/discussions/25).

Beta 5.3 also identifies the exact failed statement in a script while keeping
completed results, remembers export folders and table column widths, and lets
you hide noisy tables locally in Object Explorer.

## SQLite in Beta 5.1

Open local `.db`, `.sqlite` and `.sqlite3` files beside MySQL and MariaDB
connections. SQLite workspaces support tables, views, triggers, transactional
SQL, safe row editing, `EXPLAIN QUERY PLAN`, local diagnostics and reviewable
AI help.

LakeDB shows only capabilities supported by the active engine. SQLite does not
currently expose server monitoring, SSH/TLS, database dump/restore, schema
comparison or table copy. Read [SQLite Files](SQLite-Files) for the exact
boundary and the safe way to inspect a copy of LakeDB's internal schema.

## QuerIA Agent Mode in Beta 4.0

QuerIA brings natural language into the normal LakeDB query workflow. Use
**Normal** generation for a direct SQL draft or **Agentic** generation when the
answer may require more tables, relationships or index review.

![LakeDB Beta 4.0 QuerIA Agent Mode](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/releases/beta4/agent-mode.png)

Agentic generation can inspect relevant structures across accessible
databases, review keys and indexes, relate sources and validate `SELECT` plans
with `EXPLAIN`. It then returns visible SQL. Nothing runs automatically.

Read [Using QuerIA](Using-QuerIA) before enabling the beta.

## Private until you opt in

QuerIA starts disabled. LakeDB makes no request to LakeDB Service until you
review the privacy notice and beta terms and choose **Activate and try
QuerIA**. Activation remains available later in **Settings**.

Database credentials, rows and query results are never sent. Questions,
selected business context, generated SQL, schema metadata and table names are
processed temporarily and are not retained. Reusable context profiles remain
stored locally. See [Privacy](Privacy) for the exact boundary.

## Still the complete LakeDB workspace

Every connection keeps its own SQL and QuerIA editors, object explorer, table
tabs, result workspace and active schema. Beta 4 also adds connection search
on Home and in the connection picker.

![Multiple connections with independent SQL and table tabs](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/multitab.png)

The complete client includes schema-aware SQL completion, safe table editing,
Explain plans, transactions, Quick Open, streaming exports, backup, restore,
schema comparison and Migration Studio on macOS, Windows and Linux.

## Beta Tester

Request Beta Tester access from **Settings → Account**. Add an alias, email and
a short description of the workflow you want to test. Do not include
credentials, customer data or confidential SQL.

## Start here

1. [Install LakeDB](Installation).
2. Follow [Getting Started](Getting-Started).
3. Configure [connections, SSL and SSH](Connections-SSL-and-SSH).
4. Learn [Using QuerIA](Using-QuerIA).
5. Learn the complete [SQL Editor](SQL-Editor).

## Help

- [Troubleshooting](Troubleshooting)
- [Frequently Asked Questions](Frequently-Asked-Questions)
- [Roadmap to 1.0](Roadmap-to-1.0)
- [Report a bug](https://github.com/DavLagoHern/LakeDB/issues/new?template=bug-report.yml)
