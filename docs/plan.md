# Plan for the first version of SQL browser

Nothing below is implemented yet. The plan targets plugin API 1, so it uses only
what the [plugin SDK](https://github.com/denote-io/denote-plugin-sdk) offers
today: commands without arguments, a plain-text sidebar view, note events that
carry a path without content, reads and writes of existing notes while a command
runs, HTTPS requests to declared hosts, and declared executables.

"Current note" means the note opened or edited last, tracked as in
[denote-templates](https://github.com/denote-io/denote-templates/blob/main/src/currentNote.ts).
Command titles read `SQL browser: <action>`, and results go to the sidebar view.
Whatever turns out to be impossible is dropped and listed in the README with the
host capability it needs. Tests use invented data.

## Specification

Two sources:
- a SQLite file with `/usr/bin/sqlite3`: `["-readonly", "-json", <file>, <sql>]`;
- the sql-not-so-lite daemon through its REST API on `http://localhost:9147`
  with `/usr/bin/curl` (plugin network is HTTPS only). Read
  [its docs](https://github.com/synctune-open/sql-not-so-lite/tree/main/docs) for the endpoints (health, list
  databases, discovered databases, schema, query) and the admin token header.

Commands: list the sql-not-so-lite databases (sidebar plus one dynamic "use
<name>" command each, at most 30); use the SQLite file from the settings;
show the schema (tables, columns, types, indexes, row counts) plus one
dynamic "preview <table>" command per table (at most 30, first 20 rows); run
the SQL blocks of the current note (each fenced `sql` block; result as a
Markdown table between `<!-- sql-browser:begin -->` and
`<!-- sql-browser:end -->` right after the block, at most `maxRows` rows then
"N more rows", errors as a blockquote); copy the last result as CSV.

Read-only unless `allowWrites` is true: sqlite3 `-readonly`, and for the
daemon only statements starting with SELECT, WITH, PRAGMA, or EXPLAIN.
SQL becomes one argument: strip `--` and `/* */` comments outside string
literals, collapse whitespace, at most 8 KiB.
Settings: `databaseFile` (vault-relative or absolute), `daemonUrl` (default
`http://localhost:9147`), `daemonToken` (sensitive), `maxRows` (number,
default 50), `allowWrites` (boolean, default false).
Permissions: commands, sidebar, note-events, workspace-write, clipboard-write,
process (macos and linux: `/usr/bin/sqlite3`, `/usr/bin/curl`).
Not yet possible: a grid with sorting and editing, Windows, queries over 30
seconds, other engines.
