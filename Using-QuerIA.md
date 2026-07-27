# Using QuerIA

QuerIA is LakeDB's optional natural-language query workflow. It prepares SQL
against MySQL or MariaDB metadata and always shows the statement before
execution.

## Activate it

On first launch, LakeDB shows the QuerIA privacy notice and beta terms before
making any LakeDB Service request.

- Choose **Activate and try QuerIA** to enable it.
- Choose **Do not activate yet** to keep it disabled.
- To activate later, open **Settings → Account** and review the QuerIA notice.

## Normal and Agentic generation

Choose the mode in the QuerIA toolbar:

- **Normal** prepares direct requests quickly when the relevant table is clear.
- **Agentic** can search a broader catalog, inspect relevant structures and
  indexes, relate tables across databases and review a generated `SELECT` with
  `EXPLAIN`.

Agentic mode is useful when the user mentions where one value lives but the
complete answer requires a second table. It is still bounded: LakeDB limits the
databases, catalog objects and detailed structures the agent can inspect.

## Prepare a statement

1. Connect and select the active database.
2. Open a **QuerIA** tab.
3. Write one request on a line.
4. Select **Normal** or **Agentic**.
5. Choose **Generate with AI**.
6. Review the SQL, explanation, assumptions, tables and plan signals.
7. Choose **Copy SQL** or **Run query**.

Running a statement activates the normal Query results tab. QuerIA stays open
and a new blank line is ready.

Table labels beside a generated result are interactive. Selecting one opens
that table in the lower workspace without moving away from QuerIA.

## Agentic review

Before it returns a `SELECT`, Agentic mode:

1. discovers candidate objects across accessible databases;
2. loads the most relevant columns, keys, foreign keys and indexes;
3. asks the agent to prepare or revise one statement;
4. verifies that every used table was inspected;
5. runs `EXPLAIN` against the database named by the SQL;
6. returns the statement and plan summary for human review.

If a literal value is unknown, QuerIA can leave an editable placeholder instead
of stopping the workflow with repeated questions.

## Supported statements

- queries and inspection: `SELECT`, `SHOW`, `DESCRIBE`, `EXPLAIN`;
- data changes: `INSERT`, `UPDATE`, `DELETE`, `REPLACE`;
- schema changes: `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`.

LakeDB rejects multiple statements, privilege changes, server administration,
file writes, bulk loading, indirect execution and other unsafe output. Normal
read-only and destructive-operation protections still apply.

## Review checklist

- Verify the active connection and every qualified database name.
- Confirm the selected tables and join columns.
- Read the index and access-plan summary.
- Replace every placeholder with the intended value.
- Check write predicates and keep a verified backup before structural changes.

QuerIA never removes LakeDB's normal confirmations.

## Privacy and availability

After activation, LakeDB sends the question and minimum useful schema metadata
for temporary processing. Credentials, rows and query results are never sent.
Questions, generated SQL, schema metadata and table names are not retained.

QuerIA includes a free beta allowance. When the service is unavailable or the
allowance is exhausted, QuerIA shows a clear state and the complete SQL client
continues to work.

## Request Beta Tester

Open **Settings → Account**, add an alias and email, briefly describe what you
want to test and submit the request. No password or email code is required.
Use **Help → Report an issue** for reproducible problems.
