<p align="center"><img src="https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/lakedb-logo.png" width="480" alt="LakeDB"></p>

<p align="center"><strong>A local-first, multi-database desktop client with reviewable AI.</strong></p>

<p align="center">Currently supporting MySQL, MariaDB and SQLite.</p>

## Comparison and object definitions in Beta 5.2

Database Tools now lets you choose exactly what to analyze: tables, views,
procedures, functions, triggers and events. Table checks can include structure,
row counts or both. The comparison opens with a readable **Summary**, while the
separate **Migrate** view contains the table-action checkboxes and runs only the
items you select. Row values are not compared or synchronized.

Opening a procedure, function, view, trigger or event creates a reusable object
definition tab instead of treating it as an ad-hoc query. LakeDB prepares a
reviewable `DROP` + `CREATE` script with the required delimiters, applies the
connection's production safeguards and reuses the existing tab when the same
object is opened again.

![Choose the Beta 5.2 comparison scope](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/docs/assets/releases/beta5.2/database-comparison-scope-1920x1080.png)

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
