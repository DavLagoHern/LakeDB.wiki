# Using Codex

Codex is available in the LakeDB 1.1.0 direct downloads. Install the Codex CLI,
open **Preferences → Integrations**, and sign in with ChatGPT. Then open a Codex
tab from a database connection.

- Ask about the database, a query, its plan or a database error. Codex can
  inspect tables, columns and indexes and run bounded read-only queries on
  that connection. The selected namespace is the default. Database permissions
  determine which other namespaces are accessible.
- Review suggested SQL in the chat. LakeDB uses the query planner for supported
  read-only proposals. The planner checks structure and may miss errors that
  depend on stored values. If execution fails, ask Codex to revise the SQL
  using the database diagnostic.
- Run a proposed read to see the result in the grid. A bounded result can be
  included in the next message. Proposed writes open in the SQL editor and
  require your action, connection permissions and configured confirmations.
- The selected model and reasoning level are saved in preferences. For saved
  connections, conversation history and generated SQL are stored locally.

Messages and the database context used by Codex can be sent to OpenAI,
including metadata and relevant row previews or results. Database credentials
remain in LakeDB. Enable the integration only for data you are permitted to
send. [LakeDB privacy](Privacy)
