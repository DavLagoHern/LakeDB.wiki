<p align="center"><img src="https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/lakedb-logo.png" width="480" alt="LakeDB"></p>

<p align="center"><strong>A complete MySQL and MariaDB desktop client with reviewable AI.</strong></p>

## Meet QuerIA in Beta 3.0

QuerIA brings natural language into the normal LakeDB query workflow. Write
several requests in a line-based document, prepare only the active line, review
the exact SQL and decide whether to copy or run it locally.

![Real LakeDB QuerIA workflow](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/queria.png)

QuerIA can prepare one reviewable statement at a time, including complex
`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `CREATE`, `ALTER` and other supported
MySQL/MariaDB statements. It uses the active schema, columns, keys, indexes and
relationships, but never executes generated SQL automatically.

Read [Using QuerIA](Using-QuerIA) before enabling the beta.

## Private until you opt in

QuerIA starts disabled. LakeDB makes no request to LakeDB Service until you
review the privacy notice and beta terms and choose **Activate and try
QuerIA**. Choosing **Do not activate yet** keeps the complete SQL client
offline from that service; activation remains available later in Preferences.

Database credentials, rows and query results are never sent. Questions,
generated SQL and schema metadata are processed temporarily and are not
retained. See [Privacy](Privacy) for the exact boundary.

## Still the complete LakeDB workspace

Every connection keeps its own SQL and QuerIA editors, object explorer, table
tabs, result workspace and active schema. Switching between local, staging and
production changes the complete workspace instead of mixing context.

![Multiple connections with independent SQL and table tabs](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/multitab.png)

Beta 3.0 also includes:

- schema-aware SQL completion for databases, tables, aliases, columns, primary
  keys and indexes;
- safe table and eligible query-result editing;
- Explain plans, transactions, persistent snippets and Quick Open;
- streaming exports, backup, restore, schema comparison and Migration Studio;
- English and Spanish UI on macOS, Windows and Linux.

## Start here

1. [Install LakeDB](Installation).
2. Follow [Getting Started](Getting-Started).
3. Configure [connections, SSL and SSH](Connections-SSL-and-SSH).
4. Learn [Using QuerIA](Using-QuerIA).
5. Learn the complete [SQL Editor](SQL-Editor).

## Guides

- [Tables and Safe Editing](Tables-and-Safe-Editing)
- [Backup, Import and Migrations](Backup-Import-and-Migrations)
- [Appearance, Language and Sessions](Appearance-Language-and-Sessions)
- [Updates, Recovery and Restores](Updates-Recovery-and-Restores)
- [Security and Privacy](Security-and-Privacy)
- [Roadmap to 1.0](Roadmap-to-1.0)

## Help and community

- [Community, Ideas and Requests](Community-Ideas-and-Requests)
- [Troubleshooting](Troubleshooting)
- [Frequently Asked Questions](Frequently-Asked-Questions)
- [Report a bug](https://github.com/DavLagoHern/LakeDB/issues/new?template=bug-report.yml)
