---
name: selectr-query
description: Answer questions about the data in a PostgreSQL or MySQL database saved in Selectr by reading its schema and running capped, read-only SQL through the Selectr app. Use when asked to troubleshoot, investigate or explain data in a local database, check a hypothesis about it, or find out why something looks wrong. Not for generating schemas (use selectr-schema) and not for changing data.
---

# Selectr query

Troubleshoots the data in one database saved in Selectr: print its schema once, then run read-only SQL as many times as the question needs. Every access goes through the `run` CLI next to this file, which reaches the database only through the running Selectr app: it never holds a connection URL or a password.

## When to use

- Questions about the data in a database saved in Selectr: troubleshooting, checking a hypothesis, explaining why something looks wrong.

Not for: generating or updating a Selectr schema (that is `selectr-schema`), changing data (every statement runs read-only and one at a time), databases other than PostgreSQL and MySQL 8.0+, or Windows (the bridge to Selectr is Unix-only: the CLI exits 2 with `The Selectr bridge isn't available on Windows.`).

## Conventions

- **`run`** means `<skill>/run`, where `<skill>` is the directory holding this file. `run --help` lists the commands (only the top-level `--help` prints usage). It needs Node.js 24. Inside the Selectr repo it first rebuilds its bundle when the sources are newer (this needs `npm install` at the repo root), with build output on stderr.
- **`--environment <name>`** is the environment's exact name as saved in Selectr. `--selectr-dir <path>` points at another app data folder and is for tests only.
- **Exit codes:** `0` ok; `1` the query was refused as too costly, or the database rejected the SQL (the message is on stderr); `2` usage error or a bridge failure (Selectr not running or the switch off, access not approved, unknown environment, not a read statement, timeout).

## Setup

Ask the human to:

1. open Selectr, with the environment saved in its connection panel;
2. switch on **Allow Selectr skills to connect** in that panel (it is off by default);
3. tell you the environment's **exact name** as saved in Selectr (case and spaces count: `Tegra` is not `tegra `). Ask for it; never list environments or guess one;
4. approve the prompt Selectr shows when a command first opens that environment (for the first command, and again after the app restarts, the switch goes off, or the environment is saved or deleted in Selectr).

Approval is per skill: if the human approved `selectr-schema` for this environment, Selectr still asks for `selectr-query`.

Before the **first** command of the conversation, tell the human that Selectr will ask for approval, and run that command with a **10-minute command timeout**: the CLI waits up to 5 minutes for the human to answer.

If a command fails to reach the database, tell the human what to do, then run it again:

| Message | What to tell the human |
|---|---|
| `Selectr isn't running, or "Allow Selectr skills to connect" is off.` | Open Selectr and turn on "Allow Selectr skills to connect" in the connection panel. |
| `Selectr refused the bridge token ...` | Run the command again; if it keeps failing, switch the option off and on in Selectr. |
| `No saved Selectr environment is named "<name>" ...` | Check the exact name in Selectr (case and spaces matter). Do not list or guess names. |
| `<n> saved Selectr environments are named "<name>"; rename one.` | Rename one of them in Selectr, then run again. |
| `Access to "<name>" was not approved in Selectr.` | Run the command again and approve the prompt in Selectr (it times out after 5 minutes). Do not retry in a loop. |
| `Lost the connection to Selectr.` | Selectr quit, or the option was switched off, or its database connection dropped. Reopen Selectr, check the option, and re-run. |
| `This skill speaks bridge protocol <a> but Selectr speaks <b>` or a message asking for a newer Selectr | Update the skill or Selectr, whichever the message names. |
| `The Selectr bridge isn't available on Windows.` | The skill cannot run on Windows. |

## Workflow

1. **Read the schema once** per conversation and environment:

   ```bash
   run schema --environment "<name>"
   ```

   It prints the environment's tables, columns and relations, then the SQL rules for the engine (identifier quoting, literals, dialect). Read them and join exactly as the relations say. With a Selectr schema set for the environment it prints that schema with its overlay; without one (or when the file is missing, unusable or for the other engine, with a warning on stderr) it builds the schema from the database catalogue, says so right under the heading, and its relations other than foreign keys are guesses from column names. `--timeout-ms` sets the statement timeout for that catalogue read (default 15000; the app caps it at 120000).

2. **Query**, with the SQL on stdin (no quoting problems, and the statement never shows in the process list):

   ```bash
   run query --environment "<name>" <<'SQL'
   SELECT id, status, created_at
   FROM orders
   WHERE customer_id = 42
   ORDER BY created_at DESC
   LIMIT 20
   SQL
   ```

   One read statement per run. A trailing `;` is fine, and so is a trailing `-- comment` when no `;` follows the statement; don't put a comment after the `;`. Empty stdin is exit 2.

   | Option | Default | Meaning |
   |---|---|---|
   | `--max-rows <n>` | 200 (at most 10,000) | Rows returned; when more exist the footer says `<n> rows shown; more exist (raise --max-rows or narrow the query)`. |
   | `--max-cost <n>` | 100,000 on PostgreSQL, 50,000 on MySQL | Refuse the query when the planner's estimated cost is above this. |
   | `--no-cost-limit` | off | Skip the cost check (not together with `--max-cost`). |
   | `--timeout-ms <n>` | 30000 (the app caps it at 120000) | Statement timeout. |
   | `--json` | off | Print `{ columns, rows, truncated }` as JSON, cells uncut. |

   The default output is an aligned text table, one line per row, `NULL` for null, newlines and tabs shown as `\n` and `\t`, each cell cut at 500 characters with `…[+N chars]`. Use `--json` when an exact value matters. Repeated column names (`a.id, b.id`) are kept as separate columns.

3. **Repeat**, using what each answer shows:

   - Always write a `LIMIT`: the cost check reads the statement as written, and `--max-rows` is only a backstop.
   - Start narrow: filter by the ids in the question. Look at a few rows before aggregating.
   - Prefer `COUNT(*)` and `GROUP BY` to pulling rows to count them yourself.
   - On exit 1 with `The planner estimates cost <n>; the limit is <m>.`, narrow the query (a filter on an indexed column, a smaller `LIMIT`) first. Ask the human before rerunning with `--max-cost` or `--no-cost-limit`.
   - On exit 1 with a database error, read the message, fix the SQL and run it again. A table that `schema` lists but the database no longer has shows up here as an SQL error: the tables are not checked live.

## Values

The rows hold real data. Use the values freely in the conversation to answer the question. Do not write them into files, commits, tickets or messages outside the conversation unless the human asks you to.

## Never

- Read `bridge.json` or `selectr.db`, or look for credentials, hosts or users.
- Run `psql`, `mysql` or any other database client, or connect to the database any way but `run`.
- Try writes (`INSERT`, `UPDATE`, `DELETE`, DDL, `CALL`, a write inside a `WITH`); Selectr refuses them and they are not what the human asked for.
- Print credentials, connection URLs or the bridge token.

## Scope

Selectr reads PostgreSQL's `public` schema, or the MySQL environment's own database. Tables in other schemas or databases are not listed by `schema`; do not rely on them.
