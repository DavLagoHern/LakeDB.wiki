# Connections, SSL and SSH

![Connection settings](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/new-connection.png)

## Organization and credentials

Save unlimited connections, assign colors and group them in folders. Each open connection keeps an independent workspace. Saved passwords are encrypted in LakeDB's main process and are never exposed directly to its web-based renderer. Duplicating a connection does not copy its password.

## TLS/SSL

- **Disabled:** connect without TLS.
- **Preferred:** use TLS when the server provides it.
- **Required:** refuse non-TLS connections.

You can provide a PEM certificate authority and control server certificate verification. Use required TLS with verification enabled for sensitive environments.

## SSH tunnel

Enable **Use integrated SSH tunnel** and enter the SSH host, port, username, optional private-key path and keepalive interval. LakeDB uses the operating system's `ssh` binary and a temporary local port. Keys protected by a passphrase must already be available through `ssh-agent`.

## Automatic reconnection

LakeDB can reopen a session after selected network errors. It never automatically re-runs a failed query or write, preventing accidental duplicate operations.

## Importing connections

The import assistant supports DBeaver, SQLyog, LakeDB JSON/CSV and SQL files containing MySQL or JDBC URLs. Review detected connections and choose how duplicates should be handled before importing.
