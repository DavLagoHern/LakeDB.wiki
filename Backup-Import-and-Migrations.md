# Backup, Import and Migrations

![Database tools](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/database-tools.png)

## Connection and configuration backups

Export connections as JSON or CSV. Passwords are excluded unless you explicitly request an unencrypted export and pass the reinforced confirmation. Configuration backups include non-secret connections, preferences and session state; local encryption keys and passwords are never included.

Use **File → Restore configuration…** to restore a LakeDB configuration backup. LakeDB strictly validates the file, rejects files over 10 MB and creates a timestamped safety backup of the current configuration before changing anything. SQL contents and local file paths are not restored through a configuration backup.

Saved credentials are retained only when a restored connection still has the same driver, host, port, user, TLS identity and SSH destination. If any of those fields change, LakeDB clears the old credential instead of attaching it to a different server.

## Import connections with review

Connection imports never write directly to the saved list. DBeaver, SQLyog, LakeDB JSON/CSV and SQL files containing MySQL or JDBC URLs first open a review table where you can:

- select only the connections you want;
- edit imported names and users;
- apply one password to selected rows or enter passwords individually; and
- skip duplicates, update existing connections or import them as copies.

LakeDB tries both supported SQLyog password formats. Passwords it cannot recover safely are flagged and left empty rather than saved as encrypted source text. See [Connections, SSL and SSH](Connections-SSL-and-SSH) for the complete connection workflow.

## SQL tools

LakeDB can export schema structure and data, restore a SQL file, compare schemas, and copy a table's structure or data between connections. Production restore and copy operations require typing `PRODUCTION`.

SQL files are size-checked before being loaded. Before a restore, LakeDB writes a full recovery dump of the target schema and reports that path in the result. Exports stream to disk in batches so a large database dump does not have to fit entirely in application memory.

Before local settings migrations, LakeDB creates a versioned SQLite snapshot next to its local database. Automated upgrade tests cover the original schema through the current schema and verify that connection, preference and session data survive.

### PostgreSQL tools

Beta 6 can back up and restore a selected PostgreSQL schema, create a recovery
backup before restore, compare PostgreSQL tables and copy a table
transactionally between PostgreSQL connections. Native copies retain required
custom types, secondary indexes, comments, foreign keys and identity or
`serial` sequence state.

LakeDB restricts the PostgreSQL restore statement set and keeps all generated
SQL reviewable. Cross-engine MySQL/PostgreSQL conversion is intentionally
unavailable until a type-safe conversion path exists. Foreign tables can be
inspected but are not declared as complete design or migration targets.

## Selective comparison and migration

For MySQL and MariaDB, **Database Tools → Compare and migrate** lets you choose
the scope before analysis:

- object types: tables, views, procedures, functions, triggers and events;
- table definitions and structure; and
- table row counts.

The shortcuts **Tables only** and **All objects** make common scopes immediate.
The **Summary** view reports objects missing from either side, different
definitions and equal definitions. Tables can expand to show column, index and
foreign-key drift, including types, nullability, defaults, auto-increment,
engine, charset and collation.

The separate **Migrate** view contains the actionable table checkboxes. Select
only the table changes you intend to apply and then run them explicitly;
completion or failure feedback stays visible inside the migration workspace.
Views, routines, triggers and events are definition-comparison targets in Beta
5.2, not bulk migration actions. Open one of those objects in its definition
tab to review and apply its generated `DROP` + `CREATE` script safely.

Row-count comparison answers whether table sizes differ. LakeDB does not read,
compare or synchronize individual row values, so this is not a row-by-row data
synchronization tool.

Before a significant migration, create and test an independent backup, rehearse in a non-production environment, verify permissions/charset/collation/server versions, and validate the final data before enabling traffic.
