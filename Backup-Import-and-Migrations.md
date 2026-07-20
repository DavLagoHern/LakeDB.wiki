# Backup, Import and Migrations

![Database tools](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/database-tools.png)

## Connection and configuration backups

Export connections as JSON or CSV. Passwords are excluded unless you explicitly request an unencrypted export and pass the reinforced confirmation. Configuration backups include non-secret connections, preferences and session state; local encryption keys and passwords are never included.

## SQL tools

LakeDB can export schema structure and data, restore a SQL file, compare schemas, and copy a table's structure or data between connections. Production restore and copy operations require typing `PRODUCTION`.

Schema comparison currently reports missing, extra or different tables using structure and row counts; it is not yet a full row-by-row synchronization tool.

Before a significant migration, create and test an independent backup, rehearse in a non-production environment, verify permissions/charset/collation/server versions, and validate the final data before enabling traffic.
