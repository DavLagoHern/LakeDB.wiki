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

LakeDB can export schema structure and data, restore a SQL file, compare schemas, and plan selected-table migrations between connections. Production restore and migration operations retain their confirmation safeguards.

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

For MySQL and MariaDB, **Database Tools → Compare model** checks table
structures and selected views, procedures, functions, triggers and events
without counting or scanning table rows. Choose **Tables** when you want to
select one or several tables and analyze row counts, content checksums,
structure or partitions. A checksum detects whether content differs; it does
not enumerate individual row changes. The first 100 rows can be previewed on
each side separately.

From Beta 7.2, **Tables** starts with **Model** selected and exact row counts
and checksums off. The available checks have different costs:

| Check | Work performed | What a match establishes |
| --- | --- | --- |
| Model | Catalog and definition reads | Compared structures are equivalent |
| Row counts | Exact counts; may scan table indexes | Both tables have the same number of rows |
| Content checksum | Reads all rows of the selected tables | The content fingerprints match |
| Partitions | Reads supported partition metadata | Compared partition definitions match |

Counts and checksums are deliberate actions and can be expensive on large
production tables. Matching counts or structure alone does not establish data
equality. Checksums are probabilistic fingerprints and separate source/target
reads do not form a shared snapshot. Summaries name only the checks actually
selected.

Foreign keys pointing within each compared schema are matched relative to that
schema, avoiding false differences when local source and target names differ.
References to external schemas keep their actual destination and can still
produce a genuine difference.

The target database initially follows the source database name; choose another
target manually when needed. Searchable connection and database selectors make
the direction visible. The eye on an object shows its current target definition
on the left and proposed target definition on the right.

The **Migrate** view excludes equal objects. Select tables and object
definitions, then choose Structure and optional Data for each eligible table.
The Data column has a select-all control for visible eligible tables. Supported
MySQL/MariaDB changes to an existing table generate `ALTER TABLE`; missing
tables generate `CREATE TABLE`. Partition changes require a separate migration.
Foreign-key restrictions may prevent a structural change on the server.

For eligible data actions, **Merge** reads every source row and inserts or
updates the target while retaining rows that exist only in the target.
**Replace data**, previously labeled Truncate, deletes target rows before
copying and may require dependent tables. It uses DELETE rather than the SQL
`TRUNCATE TABLE` command. Neither mode limits its work to individually changed
rows. Selecting only Structure avoids data copying; the optional Data action
is unchecked by default in the model workflow.

Preparing selected object definitions limits concurrent catalog and definition
reads. This bounds preparation work but does not make subsequent migration
execution inexpensive or guarantee that server DDL avoids locks.

Use **Run selected** to review and explicitly execute the plan, or **Export SQL**
to choose statement types and save a script for manual review and execution.
Generated INSERT and optional replacement DELETE actions follow the selected
plan; they are not a row-by-row diff. MySQL DDL commits immediately, so an
earlier structural change is not rolled back if a later operation fails.

Before a significant migration, create and test an independent backup, rehearse in a non-production environment, verify permissions/charset/collation/server versions, and validate the final data before enabling traffic.
