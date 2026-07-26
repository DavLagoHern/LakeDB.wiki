# Using QuerIA

QuerIA is LakeDB's optional natural-language query workflow. It prepares SQL
against the active MySQL or MariaDB schema and always shows the statement
before execution.

## Activate it

On first launch of Beta 3.0, LakeDB shows the QuerIA privacy notice and beta
terms before making any LakeDB Service request.

- Choose **Activate and try QuerIA** to enable it.
- Choose **Do not activate yet** to keep it disabled.
- To activate later, open **Preferences → QuerIA**, choose **Review and
  activate QuerIA**, review the documents and confirm.

If you do not activate QuerIA, LakeDB does not contact LakeDB Service.

## Prepare a statement

1. Connect to a database and select the active schema.
2. Open a **QuerIA** tab.
3. Write one natural-language request on a line.
4. Keep the cursor on that line and use the normal Run action or keyboard
   shortcut.
5. Review the prepared SQL shown immediately below the request.
6. Choose **Copy SQL** or **Run query**.

Running a prepared statement activates the normal Query results tab. QuerIA
stays open, and a new blank line is ready for another request.

## Supported statement families

Beta 3.0 prepares exactly one reviewable statement:

- queries and inspection: `SELECT`, `SHOW`, `DESCRIBE`, `EXPLAIN`;
- data changes: `INSERT`, `UPDATE`, `DELETE`, `REPLACE`;
- schema changes: `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`.

LakeDB rejects multiple statements, privilege changes, server administration,
file writes, bulk loading, indirect execution and other unsafe provider output.
Normal LakeDB read-only and destructive-operation protections still apply.

## Better requests

Include the result, scope and known values:

```text
Show the 10 users who placed the most bets today,
including bet count and total stake.
```

```text
Prepare an insert for a new user with email ada@example.com.
```

```text
Create a user_segments table with an auto-increment primary key,
a unique name, a description and created/updated timestamps.
```

Use exact table or column names when you know them. QuerIA can suggest names
while you type, but it will ask for clarification when a safe statement cannot
be prepared from the supplied schema and values.

## Review writes and DDL

Prepared SQL can be incomplete or wrong. Before running an `INSERT`, `UPDATE`,
`DELETE` or schema change:

- verify the active connection and database;
- read every value and predicate;
- check that an `UPDATE` or `DELETE` has the intended indexed filter;
- use a read-only or least-privilege account when possible;
- keep a verified backup before structural changes.

QuerIA never removes the normal LakeDB confirmations.

## What leaves the device

After activation and only when QuerIA is used, LakeDB sends the question and
the minimum useful schema metadata to LakeDB Service over HTTPS. Credentials,
table rows and query results are never sent.

Questions, generated SQL, schema metadata and table names are not retained.
Aggregate usage and operational success/failure data are retained as described
in [Privacy](Privacy).

## Availability

QuerIA includes a free beta allowance. Additional plans may be introduced
later. If the optional service is unavailable, QuerIA controls and tabs are
hidden without deleting their local document state. The complete SQL client
continues to work.

## Roadmap

Beta 3.0 focuses on one reviewed statement. For 1.0, ideas include deeper
understanding of tables, fields, relationships, indexes, procedures and other
SQL objects, together with measured quality and stable privacy boundaries. See
[Roadmap to 1.0](Roadmap-to-1.0).
