**Status: resolved in 0.7.6.** Update to 0.7.6 or later. The installed app now includes the package information the assistant connection needs, and Kestrel starts whatever happens to it: if the MCP server cannot start, Kestrel still opens, turns the switch off and Settings says why. The steps below are only for someone who is still on 0.7.4 or 0.7.5 and cannot update first.


*Original status: workaround for 0.7.4 on Windows.*

## What happens
If you turn on **Connect an AI assistant (MCP)** in Settings in the installed 0.7.4 app, Kestrel fails to start on every later launch. The error screen says "Kestrel's local server did not answer in time" and "Trying again usually fixes it". Trying again does not help, because the switch is saved as on. Your data is not lost.

## How to turn the switch off
1. Quit Kestrel fully, including from the tray. In Task Manager, end any leftover Kestrel process.
2. Back up the folder `%LOCALAPPDATA%\Kestrel\data`, or at least `kestrel.db` and any `kestrel.db-wal` and `kestrel.db-shm` files beside it.
3. In PowerShell, check the setting. It should print a row with `true`:

```
python -c "import sqlite3,os; p=os.path.join(os.environ['LOCALAPPDATA'],'Kestrel','data','kestrel.db'); c=sqlite3.connect(p); print(c.execute('select key,value from setting where key=?',('mcp.enabled',)).fetchall())"
```

4. If it shows `true`, turn it off:

```
python -c "import sqlite3,os; p=os.path.join(os.environ['LOCALAPPDATA'],'Kestrel','data','kestrel.db'); c=sqlite3.connect(p); c.execute('update setting set value=? where key=?',('false','mcp.enabled')); c.commit(); print(c.execute('select key,value from setting where key=?',('mcp.enabled',)).fetchall())"
```

5. Start Kestrel. Leave the MCP switch off until you have updated to 0.7.6 or later.

If you do not have Python, open `kestrel.db` in DB Browser for SQLite, open the `setting` table, and set the `value` of the row with key `mcp.enabled` to `false`. Editing `settings.yml` does not work, because the database setting overrides it.

If step 3 shows no row, or anything other than `true`, stop and ask for help before changing anything.

## What not to do
Do not install `fastmcp` with pip, and do not copy its metadata folders into the app. The installed app ignores system Python packages, and a hand-copied folder may only move the failure to the next package.

## Other systems
macOS and Linux builds probably have the same fault (not yet confirmed). The database is at `~/Library/Application Support/Kestrel/data/kestrel.db` on macOS and `~/.local/share/kestrel/data/kestrel.db` on Linux.

## Tracking
Issues [kestrelapp#130 MCP cannot start in the packaged app](https://github.com/distantsoil/Kestrelapp/issues/130)  and [kestrelapp#132 startup failure](https://github.com/distantsoil/Kestrelapp/issues/132).
