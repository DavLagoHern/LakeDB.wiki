# SQL Editor

## Explorer refresh after SQL changes

In Beta 7.3, successful `CREATE TABLE`, `ALTER` and `DROP` operations refresh
the affected database, including qualified targets and successful `USE`
statements. Changes completed before a later script error still appear.
Operations that change the database list or whose scope is uncertain retain a
broader refresh.

Choose **Refresh** in a database's context menu to reload its previously visited
object categories without rebuilding the rest of the tree. The toolbar refresh
reloads the connection's database list and objects. The link button beside it
controls whether search text is shared across connection workspaces; both
buttons have explanatory tooltips on hover and keyboard focus.

## Multiple connections, independent tabs

Open as many connection workspaces as your workflow needs. Each connection owns an independent set of SQL and table tabs, its selected database and its active tab. Moving between servers restores that connection's exact context, which makes parallel local, staging and production work much safer and faster.

Tabs preserve unsaved SQL, cursor and scroll position. They return after a normal restart and from the most recent safe session after an unexpected shutdown; query results and credentials are intentionally excluded.

![Multiple database connections with independent tab sets](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/multitab.png)

LakeDB uses Monaco Editor and supports multiple independent SQL tabs per connection. Query tabs stay above the editor while query results and open tables share a separate lower tab bar. Drag the divider to resize both areas continuously.

Changing SQL tabs keeps the current table visible below. The lower pane changes to query results only when you run SQL or select **Query results** explicitly.

When tabs no longer fit, use the compact previous/next controls or the all-tabs menu instead of a permanent horizontal scrollbar. The `+` button remains attached to the last visible tab, and LakeDB always keeps at least one SQL tab open.

## Schema-aware completion

- Type at least two letters of a common SQL keyword to see prioritized,
  dialect-aware suggestions, then press `Tab` to replace the prefix. Required
  pairs such as `ORDER BY`, `GROUP BY`, `INNER JOIN` and `LEFT JOIN` are
  inserted together.
- Type `database.` to list matching tables and views; continue typing to filter and press Enter to accept.
- Accepted tables receive a short unique alias automatically.
- Type `alias.` to list columns with their data type, nullability, primary-key state and index membership.
- Immediately after `WHERE`, index suggestions can insert every column in a composite index as a ready-to-edit predicate.
- Value placeholders are quoted and selected so they can be replaced immediately.

The object explorer complements completion: click a table once to open it below, or double-click deliberately to insert its quoted name at the current SQL cursor.

## Object definition tabs

Open a view, procedure, function, trigger or event from the object explorer to
inspect it in a dedicated definition tab. LakeDB wraps the server definition in
a reviewable script with the appropriate `DROP` statement, `CREATE` statement
and delimiters, so executing the document replaces the object cleanly instead
of running an incomplete query fragment.

The same object is opened only once per connection. Selecting it again focuses
the existing tab, including its current edits and cursor position. Definition
writes use the same confirmation policy as other write or DDL operations, with
the additional safeguards configured for production connections.

The explorer search can be shared across open connections with its discreet
checkbox. Turn sharing off when each connection should keep an independent
search term.

## Formatting

The **Format** button applies the selected style. Its settings menu keeps the
existing **Compact** and **Expanded** modes and adds **Custom: My Style** after
you save a personal profile. Use the pencil action beside the custom style to
adjust it.

The style learner has separate tabs for `SELECT`, `INSERT`, `UPDATE` and
`DELETE`. Paste or type one representative formatted statement in each tab;
the rules detected for that statement type update immediately. LakeDB can
infer tabs or spaces, indentation width, keyword case, comma placement, clause
breaks, list layout, `JOIN`/`ON`, `WHERE` predicates, `GROUP BY`, `ORDER BY`,
`INSERT ... VALUES`, `INSERT ... SELECT`, `UPDATE ... SET` and common
`DELETE` layouts. Saving creates **Custom: My Style**.

Learning and formatting are local, fast and deterministic. Examples are not
sent to QuerIA or any external service. Very unusual vendor syntax, deeply
nested procedural SQL and conflicting examples can still require a simpler,
more representative example.

## Execution

- Run selected text, the statement under the cursor, or the entire script.
- Cancel an active query through the engine's cancellation mechanism;
  MySQL/MariaDB use `KILL QUERY`, PostgreSQL uses native cancellation and SQLite
  interrupts the tab worker.
- Multi-statement scripts are split and run sequentially without enabling the driver's unsafe `multipleStatements` option.
- Use **Explain** for the current statement or selection. LakeDB highlights full scans, filesorts, temporary-table steps, estimated rows and indexed steps.
- Use **Explain → Analyze with real execution** only for a single read-only `SELECT`. LakeDB validates this in both the interface and Main process because the server executes the query during analysis.
- Switch autocommit per SQL tab and commit or roll back the tab-owned session from the compact transaction controls.

Successful execution opens **Results** automatically. A failed execution opens
**Errors**, even when the lower panel was previously showing DDL, History or
Messages.

### Objects refresh after SQL changes

From Beta 7.2, successful metadata-changing statements such as `CREATE`,
`ALTER`, `DROP` and `RENAME` automatically refresh the object explorer. The
refresh reflects completed statements even if a later statement in the same
script fails. Commit and rollback refresh metadata as well, so transactional
DDL can be reflected after the transaction ends.

Manual refresh, including the default **F5** shortcut, bypasses cached catalog
entries. Ordinary read-only SELECT execution does not trigger this additional
metadata refresh. Refreshing the explorer reads catalog information; it does
not scan table contents.

## Results

Every result set gets its own tab. Copy cells or rows and generate `INSERT`/`UPDATE` snippets. A `SELECT` that returns zero rows still shows an empty grid with its column headers. Interactive results remain deliberately limited and are kept temporarily in memory rather than persisted in the session.

## Complete query exports

Use **Export** from the SQL toolbar, results panel or a table view to export the complete read-only query independently from the limited grid. LakeDB opens a review dialog containing the exact current editor selection, document or generated table query. You can edit that SQL, choose the format and destination, and set a per-export ceiling up to 50 million rows before starting.

Available formats and options:

- **CSV:** comma, semicolon, tab, pipe or a custom one-character separator; optional headers and UTF-8 BOM; LF or CRLF endings; custom NULL text; automatic or permanent quoting; and spreadsheet-formula protection.
- **JSON:** compact or pretty arrays, optional omission of NULL properties, parsing of JSON text values, and binary values represented as metadata, Base64 or hexadecimal.
- **JSON Lines:** one compact JSON object per physical line, ideal for streaming and data pipelines.
- **Excel-compatible:** a self-contained `.xls` table for convenient opening in spreadsheet software, limited by the worksheet capacity to 1,048,575 data rows.
- **SQL:** batched `INSERT`, `INSERT IGNORE` or `REPLACE` statements against an explicit destination table, with optional `SET NAMES utf8mb4` and transaction wrapping.

Any format can be written directly through **GZIP**. LakeDB remembers non-sensitive format preferences, but never remembers the reviewed query, destination path or SQL destination table.

Complete exports allow optional `SET` or `USE` statements followed by one read-only `SELECT`. Rows stream directly to disk with bounded memory, live row/size/time progress and cancellation. The separate export limit is configurable in Preferences up to 50 million rows; exceeding it fails visibly instead of silently truncating the file.

## Quick Open, snippets, files and history

Press `Cmd/Ctrl+P` to search open connections, tabs, loaded database objects,
favorites, saved snippets and operational commands without leaving the editor.
Persistent snippets are managed separately from favorites and can be inserted
at the current cursor.

Open, save and save-as `.sql` files. LakeDB restores unsaved documents, cursor position and scroll state. Production connections are restored disconnected. History stores result, duration and row count according to your retention preferences; potentially sensitive statements can be excluded. Favorites support names, descriptions, connections, databases and tags.
