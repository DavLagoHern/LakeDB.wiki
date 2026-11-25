# Privacy

LakeDB is local-first. It has no telemetry, advertising, analytics SDK or cloud
synchronization.

## Local application data

Connections, encrypted saved credentials, folders, preferences, recoverable
workspace sessions, history, favorites and diagnostics live in the operating
system's local application-data directory. Query results are temporary and are
not restored with the workspace.

## Network activity

LakeDB connects directly to database and SSH hosts you configure. It requests
public GitHub release metadata for update checks and downloads only requested
official release packages.

QuerIA is optional and starts disabled. Before activation, LakeDB makes no
request to LakeDB Service. Choosing **Do not activate yet** keeps it offline;
activation remains available later in Settings.

After activation, using QuerIA sends the natural-language question, the
selected business context (when enabled) and the minimum useful schema metadata
over HTTPS for temporary processing. Reusable context profiles and their
connection assignments remain stored locally.

## QuerIA data boundary

Never sent:

- database credentials;
- table rows;
- query results.

Not retained:

- natural-language questions;
- selected business context;
- generated SQL;
- schema metadata;
- table names or query results.

Retained:

- anonymous account identifier;
- optional email or alias;
- plan and aggregate usage;
- success or failure;
- aggregate operational usage and latency.

## Codex in the direct downloads

Codex uses a separate ChatGPT sign-in. If you enable it, your messages and the
database context it uses can be sent to OpenAI, including schema metadata and
bounded results from reads. LakeDB keeps database credentials and the saved
conversation history locally. [Using Codex](Using-Codex)

Prepared SQL is shown for review and executes from the user's computer only
after an explicit action.

## Diagnostics and deletion

Diagnostics remain local until copied or shared. Review hostnames, database
names, paths, SQL fragments and server errors before posting anything publicly.

Uninstalling the application may leave the local profile in place to protect
data during updates. Remove it separately only after keeping any required
backup.

The canonical policy is
[PRIVACY.md](https://github.com/DavLagoHern/LakeDB/blob/main/PRIVACY.md).
