# Using QuerIA

QuerIA is LakeDB's optional natural-language query workflow. It prepares SQL
against PostgreSQL, MySQL, MariaDB or SQLite metadata and always shows the statement before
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

## Reusable business context

Open **LakeDB IA → Context** to create named instructions that explain business
terminology, database roles, table-selection priorities and known
relationships.

- Each context has a short name and up to 20,000 characters of instructions.
- One context can be the default for new connections.
- The QuerIA toolbar can keep that default, select another saved context or
  explicitly use no context.
- An override is remembered independently for each connection.

Both Normal and Agentic generation use the selected context when choosing
catalog objects and preparing SQL. Context can guide interpretation, but it
cannot override LakeDB's safety rules or authorize schema objects that were not
inspected.

## Prepare a statement

1. Connect and select the active database.
2. Open a **QuerIA** tab.
3. Write a request in the question box.
4. Select **Normal** or **Agentic**.
5. Keep the default business context, choose another one or select no context.
6. Choose **Generate with AI**.
7. Review the SQL, explanation, assumptions, tables and plan signals.
8. Choose **Copy SQL** or the numbered **Run query** action on that SQL card.

Each card keeps the request, SQL and actions together. Running a statement
activates the normal Query results tab. Preparing SQL does not execute it.

Choose **Refine** on a card to use that query's question and SQL as context for
the next request. The composer names the query being refined, and the original
stays available. Choose **New question** to start an independent request.
Rows and query results are not included in refinement context.

When inspected metadata leaves a real ambiguity about tables, relationships
or business meaning, QuerIA may ask one specific question. Reply and choose
**Continue** to resume the original request. Routine missing filter values can
still use visible placeholders; credentials, rows and query results are not
requested as clarification answers.

## Enterprise access

Signing in connects to the assigned organization without a second confirmation.
If administrator approval is required, access remains **Pending approval** with
a **Check access** button. Check without closing Preferences or repeating the
request; once approved, LakeDB connects directly. You can choose **Use public
service** to leave Enterprise yourself.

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

- queries and inspection: engine-supported `SELECT`, `SHOW`, `DESCRIBE` and `EXPLAIN` forms;
- data changes: `INSERT`, `UPDATE`, `DELETE` and supported engine-specific forms;
- schema changes: `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`.

Multiple statements may be prepared when requested; review every statement
before running the card. LakeDB rejects privilege changes, server administration,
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

After activation, LakeDB sends the question, the selected business context and
minimum useful schema metadata for temporary processing. Credentials, rows and
query results are never sent. Questions, generated SQL, business context,
schema metadata and table names are not retained.

QuerIA includes a free beta allowance. When the service is unavailable or the
allowance is exhausted, QuerIA shows a clear state and the complete SQL client
continues to work.

## Request Beta Tester

Open **Settings → Account**, add an alias and email, briefly describe what you
want to test and submit the request. No password or email code is required.
Use **Help → Report an issue** for reproducible problems.
