# SQLite Files

LakeDB Beta 5.1 opens local SQLite database files as first-class connections
beside MySQL and MariaDB.

## Create a connection

Select **New connection**, choose **SQLite** and select an absolute `.db`,
`.sqlite` or `.sqlite3` file. SQLite needs no host, port, SSH route, TLS
certificate, username or password. The busy timeout controls how long LakeDB
waits when another connection temporarily holds a lock.

Use **Read only** for investigation whenever changes are unnecessary. Select
**Test** before saving, or **Connect** to save and open the workspace.

## Available in Beta 5.1

- tables, views and triggers in the `main` or attached namespace;
- cancellable query execution and explicit transactions;
- table browsing and editing when rows have a stable identity;
- structure, indexes, relationships and DDL inspection;
- `EXPLAIN QUERY PLAN` review;
- SQLite-aware local diagnostics, QuerIA context and explicit AI correction.

The complete SQL remains visible and no generated or corrected statement runs
automatically.

## Capability limits

SQLite does not currently support LakeDB database dumps or restores, schema
comparison, table copy, server sessions, replication, SSH or TLS. LakeDB hides
or disables those controls for SQLite instead of treating a local file as a
MySQL server.

## Inspecting LakeDB's own schema safely

LakeDB refuses to open its live internal settings database, its `-wal` and
`-shm` files, pre-upgrade snapshots and path aliases. This prevents a user
connection from changing the same file LakeDB is using for connections,
preferences, history and session state.

To inspect that schema, close write activity and create a separate SQLite
backup or copy first. Never point a user connection at the live file. The Beta
5.1 media capture uses a sanitized backup from a fresh `LakeDB Local.app`
profile, not the maintainer's real settings database.

## Reporting a SQLite problem

Include the LakeDB version, operating system, SQLite file extension, whether
the connection was read-only, the exact SQL and a minimal schema when safe.
Remove paths, user data and sensitive values before attaching screenshots or
database files.
