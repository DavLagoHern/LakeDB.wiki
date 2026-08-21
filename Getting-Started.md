# Getting Started

![Create a connection](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/new-connection.png)

## 1. Create a connection

Select **New connection**, choose PostgreSQL, MySQL, MariaDB or SQLite and enter the fields
shown for that engine. Server connections use a host, port and username;
SQLite uses an absolute local `.db`, `.sqlite` or `.sqlite3` file path and
needs no password. Select **Test** before saving, or **Connect** to save and
open the workspace.

## 2. Mark the environment

Choose Local, Development, Staging or Production. Environment colors make servers easier to identify and production enables stronger safeguards. Enable **Read only** whenever you only need to inspect data.

## 3. Explore the database

LakeDB loads the namespaces and object categories supported by the active
engine. PostgreSQL includes databases, schemas, tables, views, materialized
views, functions, procedures, sequences and types; MySQL/MariaDB include
databases, tables, views, procedures, functions, triggers and events; SQLite
includes attached namespaces, tables, views and triggers. Click a table once to open its data in the lower workspace. While
writing SQL, double-click a table deliberately to insert its quoted name at
the current cursor.

## 4. Run SQL

Create a SQL tab and choose a database. LakeDB runs the selection when text is selected; otherwise it resolves the statement under the cursor. Use **Run all** for a multi-statement script.

Type `database.` to complete tables and views, then use the assigned alias followed by `.` to complete columns. Suggestions identify primary keys and indexed columns, and composite-index templates are available directly after `WHERE`.

## 5. Reuse your work

History can be filtered by connection, database, result and duration. Save useful queries as favorites and add tags so they are easy to find later.
