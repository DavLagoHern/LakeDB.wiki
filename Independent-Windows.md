# Independent windows

In Beta 8.0, **File → New window** or **Cmd/Ctrl+Shift+N** opens another workspace
inside the same LakeDB application. On macOS, the Dock and Window menu group
the windows under one application icon.

Saved connections, encrypted credentials, preferences, history, favorites and
the QuerIA account are shared. Save a connection once and open it in any window.
Each window owns its live database sessions, transactions, SQL tabs, results and
workspace layout. Connecting, disconnecting or closing one window does not
disconnect the others. Temporary unsaved connections belong only to their window.

Editing or deleting a saved profile changes the common catalogue and invalidates
other windows' sessions for that profile, so they do not continue with stale
connection or security settings. Other saved profiles are unaffected.

Quit and reopen LakeDB to restore the windows you left open. Closing a window
while another remains open excludes it from startup restoration; its saved
workspace remains available through **Recent windows**. Closing the final window
retains that last workspace. By default, workspaces reopen on Home and connections
are disconnected. Production reconnection remains manual.

Each window has its own renderer process; Main manages separate database runtimes
for those windows. Additional windows do not multiply your QuerIA plan or allowance.
The GitHub and Mac App Store editions keep separate application containers.
