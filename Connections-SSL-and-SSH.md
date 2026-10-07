# Connections, SSL and SSH

![Connection settings](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/new-connection.png)

## Organization and credentials

Save unlimited connections, assign colors and organise them in folders. Each open connection keeps an independent workspace. Saved passwords are encrypted in LakeDB's main process and are never exposed directly to its web-based renderer. Duplicating a connection does not copy its password.

Select the `+` beside the connection tabs to open the compact connection picker. Recent connections and folders are available there without leaving the workspace; use **New connection** when you need the complete editor. Long connection and folder lists scroll independently.

## Organise connections in folders

LakeDB does not create folders from connection names during normal use. Select **New folder**, enter the name you want and choose the saved connections that belong there. The assignments are saved immediately and remain after restarting LakeDB.

If you have connections but no folders, **Auto-generate groups** is also available. It suggests a group from each connection name, applies the suggestions only when you explicitly confirm the action and persists the result. Once a folder exists, this shortcut disappears so your manual organisation remains in control.

Connections without an assigned folder are always available under the virtual **Unclassified** group on Home. This group is only a view: opening it does not write a folder name or modify the saved connections.

## Expired MySQL passwords

From Beta 7.0, MySQL errors `1862` and `1820` open a new-password and
confirmation dialog while connecting, testing or reconnecting. Cancel keeps
the connection form and leaves the password unchanged. Server complexity and
password-history errors remain visible for another attempt.

After the server accepts the password, LakeDB resumes the original operation
and securely updates a matching saved password. Passwords used without local
storage remain transient. Password-change SQL is excluded from LakeDB query
history and diagnostic logs. MySQL 8.4 is the validated reset baseline.

## TLS/SSL

TLS and SSH apply to PostgreSQL, MySQL and MariaDB server connections. SQLite connections
open a local file and do not show network or credential fields.

- **Disabled:** connect without TLS.
- **Preferred/Required:** negotiate TLS or refuse non-TLS connections.
- **PostgreSQL verify modes:** validate the certificate authority and,
  optionally, the configured server hostname.

You can provide a PEM certificate authority and control server certificate verification. Use required TLS with verification enabled for sensitive environments.

## SSH tunnel

Choose one of three connection routes:

- **Direct connection** contacts the database host and port without SSH.
- **Integrated SSH tunnel** opens a temporary local port and supports SSH password authentication, a private key with an optional passphrase, or the operating system's OpenSSH configuration and agent. SSH credentials are encrypted separately from the database password. An optional SHA-256 server fingerprint can pin the expected SSH host key.
- **External local tunnel** connects LakeDB to a host and forwarded port already managed on the computer, for example a tunnel started with `ssh -N -L 3307:localhost:3306 -p 65002 user@server`.

When using an integrated tunnel, the database host and port are the address as
seen from the SSH server. On many shared hosting services this is
`localhost:3306` for MySQL/MariaDB or `localhost:5432` for PostgreSQL.

## Automatic reconnection

LakeDB can reopen a session after selected network errors. It never automatically re-runs a failed query or write, preventing accidental duplicate operations.

Beta 7.3 also detects connection loss while loading databases, objects or table
data. The recovery screen's **Retry** button replaces the failed session while
preserving SQL documents and workspace tabs. Production connections require
manual recovery. Server transactions lost with the previous session cannot be
restored by reconnecting; review the outcome before executing a write again.

## Importing connections

The import assistant supports DBeaver, SQLyog, LakeDB JSON/CSV and SQL files containing MySQL or JDBC URLs. Every format opens a review table before anything is saved. Select the rows you want, edit connection names or users, apply one password to the selection or enter passwords individually, and choose how duplicates should be handled.

For SQLyog INI files, LakeDB tries the supported modern and legacy password formats. If a password cannot be recovered safely, LakeDB marks it as unsupported and leaves it empty instead of storing undecodable ciphertext. Enter a shared or per-connection password in the review table before importing when required.

The review is the final step before saving: deselected rows are not imported, and **Cancel** leaves the saved connection list unchanged.
