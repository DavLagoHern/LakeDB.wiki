<p align="center"><img src="https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/docs/assets/lakedb-logo.png" width="480" alt="LakeDB"></p>

<p align="center"><strong>A local-first, multi-database desktop client with reviewable AI.</strong></p>

<p align="center">Currently supporting PostgreSQL, MySQL, MariaDB and SQLite.</p>

## Reviewable changes and workspace controls in Beta 7.1

Customize shortcuts, inspect clearer query history and server information,
compare database models without a row scan, and analyze only the tables you
choose. Review migrations before execution or export SQL for manual review.
See the [Beta 7.1 release](https://github.com/DavLagoHern/LakeDB/releases/tag/v1.0.0-beta.7.1).

## Password recovery and workflow polish in Beta 7.0

Change an expired MySQL password directly in LakeDB, with confirmation and
server-enforced policy checks. Wide table grids retain horizontal position,
and activated organization accounts show their name and configured color.
See [Connections, SSL and SSH](Connections-SSL-and-SSH) and the
[Beta 7.0 release](https://github.com/DavLagoHern/LakeDB/releases/tag/v1.0.0-beta.7.0).

## Native PostgreSQL in Beta 6

![LakeDB Beta 6 native PostgreSQL](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/docs/assets/releases/beta6/lakedb-beta-6-postgresql-1920x1080.png)

Connect to PostgreSQL directly or through SSH with PostgreSQL-specific TLS and
authentication. Browse databases, schemas and `search_path`, then inspect
tables, views, materialized views, functions, procedures, sequences and types.

Safe editing uses stable identities and optimistic conflict checks. Exports,
table design, plans, schema backup/restore, comparison, transactional table
copy, operations, roles, QuerIA and AI correction all follow PostgreSQL
semantics and retain explicit review. See [PostgreSQL](PostgreSQL).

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
