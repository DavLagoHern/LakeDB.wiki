# Compatibility

This is the conservative support baseline for LakeDB Beta 7.2 and the intended 1.0 foundation. Package architectures and engine capability boundaries are unchanged by this update.

## Desktop systems

| Platform                               | Architecture  | Status                   |
| -------------------------------------- | ------------- | ------------------------ |
| macOS 12 Monterey or later             | Apple Silicon | Supported package target |
| Windows 10 22H2 and Windows 11         | x64           | Supported package target |
| Ubuntu 22.04/24.04 and Debian 12       | x64           | Supported package target |
| Other current glibc-based Linux        | x64           | AppImage, best effort    |
| macOS Intel, Windows ARM and Linux ARM | —             | No official package      |

Node.js, Electron, Docker and database client libraries are bundled or unnecessary for end users.

## Database servers

| Server                                             | Status                                                |
| -------------------------------------------------- | ----------------------------------------------------- |
| MySQL 8.4 LTS                                      | Supported baseline                                    |
| MariaDB 10.11, 11.4 and 11.8 LTS                   | Supported baseline                                    |
| MySQL 8.0 and MariaDB 10.6                         | Best effort; upstream community maintenance has ended |
| Newer innovation, rolling or LTS lines             | Best effort until added to the baseline               |
| Managed services and MySQL-compatible forks        | Best effort                                           |
| SQLite 3 local database files                      | Supported in Beta 5.1                                 |
| PostgreSQL 18                                      | Validated Beta 6 baseline                              |
| PostgreSQL 14–17 and managed PostgreSQL services  | Best effort pending broader beta validation            |
| SQL Server and Oracle Database                    | Unsupported as connection targets                     |
| Amazon Redshift                                   | Initial Beta 9 integration; live AWS validation pending |

Feature availability still depends on server permissions, SQL modes, character sets, collations and storage engines. Integrated SSH requires the operating system's `ssh` command, and table editing requires a primary key or complete non-nullable unique index.

PostgreSQL supports direct and SSH connections, TLS and authentication modes,
transactions, cancellation, schema and `search_path` browsing, typed safe
editing, exports, table design, plans, supported database tools, roles, QuerIA
and AI correction. Partial and expression indexes can be inspected but are not
visually editable; cross-engine PostgreSQL/MySQL conversion is not available.

SQLite supports tables, views, triggers, SQL execution and cancellation,
explicit transactions, safe row editing, `EXPLAIN QUERY PLAN`, local
diagnostics and reviewable AI help. Database dump/restore, schema comparison,
table copy, server monitoring, SSH and TLS are not SQLite capabilities in
the current beta. LakeDB's live internal SQLite database is protected; inspect a copy
or backup instead.

See the canonical [compatibility policy](https://github.com/DavLagoHern/LakeDB/blob/main/docs/COMPATIBILITY.md) for connection requirements and feature boundaries.
