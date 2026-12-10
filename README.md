## RuSQL

Custom RDBMS + AI MCP Project

<br/>

<img src="assets/icon.png" width="200"/>

You can use it by downloading the file from GitHub Releases.

<br/>

## Core features

| Category | Content |
|------|------|
| DB Engine | B+Tree (with underflow rebalancing), WAL + Undo Log (checksummed, atomic rewrite), Buffer Pool (LRU O(1) hit), **real row-level MVCC** (version chains via `_xmin`/`_xmax`, per-isolation-level visibility, GC-horizon VACUUM — not just logical delete), cost-based optimizer with **MCV** (most-common-value) + histogram cardinality estimation, `JoinAlgo::ReverseIndexNL` (drives a join off whichever side is actually smaller), **table partitioning** (`PARTITION BY RANGE/LIST/HASH`), recursive CTE **semi-naive evaluation**, incremental secondary/hash/composite/PK index maintenance (O(1) per INSERT/UPDATE/DELETE/MERGE, no full-table rebuild), FK/UNIQUE existence checks via existing indexes (not a linear scan; a one-row INSERT into a table with UNIQUE keys skips its duplicate scan when a per-table cache of the live keys proves the key absent: 2.0 → 0.7 ms at 20,000 rows; an INSERT into a child table is logged like any INSERT: 12.6 → 0.7 ms; an UPDATE of an unindexed UNIQUE column looks all new values up in one pass: 1.3 s → 26 ms for 2,000 rows; foreign-key actions (CASCADE / SET NULL / SET DEFAULT) are part of the transaction — a ROLLBACK gives the child rows back — and an UPDATE or DELETE with a foreign key on either side is logged like any other: 22.7 → 0.7 ms; a foreign key of a table to itself works row by row as InnoDB's does — RESTRICT, CASCADE down to 14 levels, SET NULL, `ON UPDATE` acting as RESTRICT — and was checked against MySQL 8.4.9; statements that only read — `WITH`, derived tables, `PREPARE` / `EXECUTE`, `ANALYZE`, a read-only `CALL` — no longer empty the redo log: a `WITH` SELECT between writes 13.3 → 0.23 ms; foreign key actions go down the whole chain of tables (`a ← b ← c`: CASCADE to the grandchildren, a RESTRICT anywhere below refuses the statement before anything has changed, ON UPDATE through a chain), and a SELECT that finds no rows still names its columns, over the MySQL protocol too — also for `USING` / `NATURAL` joins and a `CALL`; a column can be in several foreign keys, each checked and acting on its own; `REPLACE` is refused whole when a RESTRICT lies anywhere down the chain of tables; a FLOAT is shown with six digits when `MIN` / `MAX` / `COALESCE` give it and is copied into other columns as the number it holds; with a DOUBLE, an integer column or a DECIMAL beside it in `COALESCE` / `GREATEST` the value is the float widened (0.1 is 0.10000000149011612), as is the value of such a function in arithmetic, comparisons and over a window; a foreign key without a name is `<table>_ibfk_<n>` in the order written and keeps it when another key goes or the table is renamed, a rule left out reads `NO ACTION` in `information_schema`, and the MySQL protocol answers errors with MySQL's own numbers (1062, 1451, 1452, 1054 ...)), table files hold committed work only (a change that was rolled back cannot come back after a crash) and the per-table cache of live UNIQUE keys follows UPDATE / DELETE / COMMIT (mixed INSERT / UPDATE / DELETE on a UNIQUE table 451 → 207 ms), DELETE PK fast-path (`row_pk_pos` O(1) swap_remove), UPDATE/DELETE that find their rows through the planner's index paths (PK point/range, secondary B+Tree, hash, index intersection, an indexable leaf of an AND — candidates are verified against the real rows and any doubt falls back to the scan; one secondary-index bucket write per statement; 20,000 rows: 11–18 ms → ~1 ms for a single/few-row statement, 1,237 ms → 16 ms for a 400-row UPDATE) and no table clone (`pk = literal` O(1) via the position cache), `MERGE` and the multi-table `UPDATE` / `DELETE` that hash the rows of their ON equality (`target.col = source.col`: 300 target rows against 300,000 source rows 109 s → 0.85 s; every pair the hash lets through is still checked against the whole ON), `ALTER TABLE … ADD FOREIGN KEY` / `ADD CHECK` that look at the rows the table holds already (refused over an orphan or a row that breaks the check, as MySQL 1452 / 3819 do), scans, aggregates, `GROUP BY`, `DISTINCT` and `ORDER BY … LIMIT` that work on pointers to the table's rows instead of copies (50,000 rows: `COUNT(*)` 4.8x, `GROUP BY` 5.5x, `DISTINCT` 3.3x, filtered scan ~4x, top-10 11x faster), joins that apply single-table `WHERE` parts before joining and hash `LEFT` / `RIGHT` / `FULL OUTER JOIN`s and multi-condition `ON`s on their equality (selective join 8x; a 50,000 x 2,000-row `LEFT JOIN` went from over 40 s to 39 ms; chained joins that read an earlier joined table no longer return wrong rows), uncorrelated scalar / `EXISTS` / `IN` subqueries that run once per statement (5,000 rows: 3.7 s -> 3 ms) and an index start for `WHERE <indexed equality> AND …` (a correlated `EXISTS` 2.5 s -> 55 ms), table rows read from their JSON text directly (server start 1.33 -> 1.03 s for 200,000 rows), a read statement that keeps looking up one unindexed column building a temporary hash index for itself (a correlated `EXISTS` over an unindexed foreign key, 3,000 x 3,000 rows: 3.6 s -> 46 ms), a whole-table `UPDATE` of 100,000 rows in 2.2 s instead of 4.0 s, multi-row INSERT with O(n) in-statement duplicate checks and one index update per statement (100,000-row bulk INSERT 2.36 s → 1.04 s), UPDATE rejects duplicate PRIMARY KEY/UNIQUE values and is all-or-nothing, parallel query execution (SeqScan · GROUP BY · ORDER BY), query result cache (LRU 512), stored procedures·triggers·UDF persistence, procedure parameters / `DECLARE` variables / `@variables` usable as values inside `WHERE`, `SET`, `VALUES`, select lists and function arguments (`CALL` with expression arguments and `OUT`/`INOUT` write-back, `SELECT … INTO`), and row-by-row triggers that read `NEW.x` / `OLD.x`, can `SET NEW.x` in `BEFORE INSERT` and `BEFORE UPDATE` (also several assignments in one `SET`), and take the whole statement back when their body fails, aggregates of no value that are NULL as in MySQL (`SUM`/`AVG`/`GROUP_CONCAT` of nothing), strings read by the number they start with in arithmetic and `SUM`/`AVG` (`'12abc' * 2` = 24; `+` never joins strings), exact integer arithmetic beyond 2^53 and exact decimal sums (0.1 ten times is 1), and one 4-place `AVG` that the select list, `HAVING` and expressions all use, and comparisons that follow the TYPES of their operands as MySQL's do (two strings compare as strings — `'10' < '9'`, `'007' <> '7'` —, a number against anything compares as numbers; every VARCHAR key is found through every index, quoted strings are never column names, integers beyond 2^53 stay distinct), and aggregates over expressions (`SUM(price * qty)`, `AVG(a + b)`, `COUNT(DISTINCT a + b)`, in `HAVING`, as window functions, through table aliases and variables), and scalar subqueries that fail the statement when they return more than one row or column (MySQL 1242 / 1241) or when something inside them fails (never "no rows"), `HAVING` that compares to a subquery, and `HAVING` without `GROUP BY` applied to the one aggregate row), and expressions that start with a function, an aggregate, `CASE`, `IF` or `CAST` and go on (`ROUND(x) * 100`, `SUM(CASE WHEN … END) * 100.0 / COUNT(*)`, `COALESCE(a, 0) + COALESCE(b, 0)`), `CASE` whose results are expressions (a quoted string is a string, never the column of that name), conditions as values (`v BETWEEN a AND a + 10`, `a AND b`, `v IS TRUE`: 1, 0 or NULL) and values as conditions (`WHERE flag`), and `INSERT … VALUES` / `UPDATE … SET` / `SET @x` that take any of them, `ORDER BY` / `GROUP BY` by a column, a name the select list gives, a position or any expression (`ORDER BY total DESC`, `ORDER BY 2`, `ORDER BY COUNT(*) DESC`, `GROUP BY id % 2`; also after `UNION`), numbers that group and `DISTINCT` by value (`0` = `0.00`), and correlated subqueries that read the outer row wherever the outer column is (either side of a comparison, inside a function or expression, in the subquery's select list, `HAVING` or `ON`, through the outer table's alias or with no table name, two or three levels deep, `UNION` subqueries, `LATERAL`), and a view that always shows the current rows of the tables it reads, and `MERGE … WHEN MATCHED AND <condition> THEN UPDATE | DELETE` that applies the condition (the first clause written whose condition holds, subqueries allowed), and keywords MySQL does not reserve as names (a column called `date`, `year`, `count`, `level`, `user`, `text`, `begin`, `end` without quotes; one statement splitter for the server, CLI and client that tells `begin`/`end` columns and `CASE … END` from a procedure body), and MySQL's default grouping rule (a select item of an aggregating query is an aggregate, a grouped column or expression, or depends on the grouped primary key; `SELECT COUNT(*), 1` keeps its constant), and scalar subqueries as values inside expressions (`(SELECT MAX(k) FROM b) + 1`, `x IN (a, b + 1)`, `s LIKE CONCAT(p, '%')`, `UPDATE … SET v = (SELECT …)`, `INSERT … VALUES (…, (SELECT …))`, `CASE WHEN EXISTS (…)`, `JOIN … ON x IN (SELECT …)`, procedure `WHILE (SELECT …)`), MySQL's name rules (an unqualified column two joined tables have is an error, 1052, instead of the first table's; a qualifier that names no table is an unknown column inside a subquery too; `HAVING` / `ORDER BY` of an aggregating query may name only what is grouped), correlated subqueries in `UPDATE a x … WHERE EXISTS (… x.id)` / `DELETE FROM a x …` that read the row by its alias, `x IN / NOT IN (empty subquery)` for a NULL `x`, `SET @x = (SELECT …)` as a scalar subquery (1242 / 1241), and `CREATE OR REPLACE VIEW`, `SELECT 1 UNION SELECT 2`, `a DIV b`, `1e3`, and answers checked against a real MySQL 8.4 (about 140 scalar functions written to MySQL's rules — an unknown function is error 1305 instead of its own name as text —, exact `DECIMAL` arithmetic where a quotient keeps 9 digits inside an expression and shows the dividend's scale plus 4 (`10 / 3 * 3` = 10, `ROUND(8 / 59.27, 2)` = 0.13), `FLOAT`/`DOUBLE` columns in floating point (`ROUND(2.5)` = 2 for a DOUBLE, 3 for a DECIMAL), `STDDEV`/`VARIANCE` as DOUBLE, composite `UNIQUE (a, b)` keys that are really enforced by INSERT / UPDATE / REPLACE / ON DUPLICATE KEY and survive a restart together with the partitions of a partitioned table, `DROP TABLE` refused for a table a foreign key refers to, `UPDATE … ORDER BY … LIMIT`, `START TRANSACTION`), a **slow query log** (`SET GLOBAL slow_query_log` / `long_query_time`, `Slow_queries`, `information_schema.slow_log`, `<data dir>/slow_query.log`), `innodb_trx` naming the session of every open transaction (`TRX_MYSQL_THREAD_ID`, `TRX_STARTED`), `GROUP BY ... WITH ROLLUP`, `REPEATABLE READ` / `SERIALIZABLE` transactions that see a row they wrote once even after another session changed it (the snapshot is taken by the transaction's first read, as MySQL's is; `FOR UPDATE` / `FOR SHARE`, the source of an `INSERT ... SELECT` and the subqueries of every statement that is not a plain SELECT (`UPDATE`, `DELETE`, `INSERT ... VALUES ((SELECT ...))`, `SET @x = (SELECT ...)`) read the latest commit, an `INSERT ... SELECT` locks the rows it read for sharing, and a locking read that had to wait reads again; checked step by step against a real MySQL with two sessions), DDL that commits the open transaction as MySQL's does, `READ ONLY` transactions (1792), `@@transaction_isolation` that says the level the session really runs at however it was set, `COMMIT … AND CHAIN`, `WITH [CASCADED | LOCAL] CHECK OPTION` and writes through views with renamed columns, `TRUNCATE` refused for a table a foreign key refers to (1701), `OPTIMIZE TABLE` / `CHECK TABLE` that read the rows (also in the table menu of the app), JSON documents that are written, compared and searched as MySQL does (members ordered, `last` / ranges / `*` / `**` in paths, `JSON_MERGE_PATCH` / `JSON_SEARCH` / `JSON_OVERLAPS` / `MEMBER OF` / `JSON_ARRAYAGG`, the error numbers 3140 – 3165), prepared statements through the binary protocol (a Go, JDBC or PHP driver reads their rows, dates and parameters), and a server that says it is 8.4.9 (the Compat scoreboard compares 49 corpora with a real MySQL 8.4.9: 0 differences) |
| Concurrency | **Row-level concurrent writes** on the same table (not just table-level), **real blocking-wait locks with deadlock detection** (`@lock_wait_timeout`, not instant-fail), **Gap Lock** (InnoDB-style phantom-read prevention for range scans/inserts), **SSI predicate lock** (non-blocking, PostgreSQL-SIREAD-style — a plain unlocked SELECT under SERIALIZABLE catches phantom rows, including aggregate queries, composite/no-PK tables, and JOINed tables; the pivot/dangerous-structure case is caught by the existing read-set self-check alone, empirically verified with no separate conflict graph needed), session-isolated WAL/Undo (global `txn_id` tagging so concurrent sessions never clobber each other's crash-recovery trail), `information_schema` SELECTs on their own tables run on a private scratch database so the session-list poll never waits behind a long statement and never races with other sessions |
| SQL Support | DDL / DML / JOIN (incl. **LATERAL**) / subqueries / CTE (incl. recursive; a `WITH … SELECT` can also be the source of `INSERT` / `REPLACE` / `CREATE TABLE` / `CREATE VIEW`, and `INSERT … SELECT … ON DUPLICATE KEY UPDATE` works) / UNION / constraints / transactions / stored procedures / triggers (`NEW.x` / `OLD.x` are read in a `CALL` argument, an `IF`, a `WHILE` and a `SELECT … INTO`; `SET NEW.x` also inside an `IF` of a BEFORE INSERT trigger) / UDF / table partitioning / `FILTER (WHERE ...)` / `JSON_AGG` / `ARRAY_AGG` / `MEDIAN` / `BIT_AND` / `BIT_OR` / `REPLACE INTO` / column aliases with or without `AS` (`COUNT(*) c`) / `INSERT … SET` / `UNSIGNED` integer ranges / `= ANY` / `<> ALL` / `SOME` subqueries / row constructors `(a, b) IN (SELECT x, y …)` / `COUNT(DISTINCT a, b)` / names without regard to case (database, table, column, alias, index, view, procedure, trigger, function, `@variable`; headers keep the spelling typed) / `db.table` names in every statement / `||` is logical OR unless `sql_mode` has `PIPES_AS_CONCAT` / row comparison as a value `SELECT (1, 2) = (1, 2)` / unordered reads in primary-key order / `CREATE TABLE … LIKE` / `CREATE TABLE … AS SELECT` / `RENAME TABLE` / `DROP TABLE a, b` / `ALTER TABLE` with several actions (all or nothing; `FIRST`/`AFTER`, `CHANGE`, `ADD INDEX`) / `information_schema` read as ordinary tables / `LAST_INSERT_ID()` / `ROW_COUNT()` / `FOUND_ROWS()` / DECIMAL results with MySQL's places (`10.50 * 2` = `21.00`, `SUM` / `AVG` / `ROUND` / `MOD`) / values keep the spaces at either end through every path that reads a result again (derived tables, CTE, `UNION`, `INSERT … SELECT`, `CREATE TABLE … AS SELECT`, `IN (subquery)`; the box output writes them `\s`) / CTE columns typed like the columns and numbers they show (`ORDER BY` / `MAX` over a CTE are numeric) / fractional seconds (`DATETIME(3)`, `TIMESTAMP(6)`, `TIME(2)`, `NOW(3)`, rounded as MySQL does) and the many written forms of a date, a time and a year / compound `INTERVAL` units (`'1:30' HOUR_MINUTE`), `GET_FORMAT`, `MAKETIME` / column types and index options a real schema uses (`DEC`, `DOUBLE PRECISION`, `UNSIGNED DECIMAL`, `USING BTREE`, `COMMENT`, `CHECK … NOT ENFORCED`) / `ALTER TABLE … AUTO_INCREMENT = n` / `SET autocommit = 0` / `LOCK TABLES` / `UNLOCK TABLES` / stored functions and procedures whose parameters, `DECLARE`d variables and `RETURNS` hold values of their declared type (`DECIMAL(8,2)`: 1.005 is 1.01; `INT`: 7 / 2 is 4), a procedure called with the wrong number of arguments is an error, and a failed `CALL` leaves the caller's variables alone / a division by zero is an error where a value is written (`INSERT`, `UPDATE`, a function) and NULL where it is shown / prepared statements with `?` marks / `ALTER TABLE … MODIFY` converts the values (or refuses and changes nothing) and the indexes follow `ADD` / `DROP` / `MODIFY COLUMN` / a text that is not a number is refused where a value is written (`INSERT … SELECT s + 1` with `s` = `'abc'` is error 1292) and `:=` assigns in `SET` / `UPDATE` / `INSERT … SET` / MySQL's default collation `utf8mb4_0900_ai_ci` (case- and accent-insensitive, UCA order) for every comparison, sort, group, index and constraint; every statement, clause, type and function the engine accepts is listed one line each in `docs/mds/SQL.md`; set operations (`UNION` / `INTERSECT` / `EXCEPT`) are read left to right with `INTERSECT` first and the `ORDER BY` / `LIMIT` at the end for the whole result, also after a select without `FROM` (`SELECT 5 UNION SELECT 3 ORDER BY 1`); `IN (subquery)` and `CHECK` compare a text with a number as MySQL does (a number on either side makes it numbers, two texts compare as texts); `CREATE DATABASE` does not move the session (`USE` does), and `CREATE TABLE ... AS SELECT` reports the rows it copied; a view over a join takes `UPDATE` (as a multi-table `UPDATE` of one base table, each row once) and `INSERT` (with a column list), with MySQL's errors (1393 / 1394 / 1348 / 1288 / 1471 / 1395 / 1221); `FROM DUAL`, the `a MOD b` operator, and a bracketed `UNION` operand that keeps its own `ORDER BY` / `LIMIT`; `ALTER ... ADD COLUMN ... NOT NULL` fills the rows with the zero of the type; the error numbers of ONLY_FULL_GROUP_BY (1055), window functions (3587 - 3589, 3593) and the other checks that told 1064 before are MySQL's; hexadecimal and bit literals (`0x4142`, `X'41'`, `0b101`, `b'101'`) are the bytes they spell (`0x41 + 0` is 65) and `_utf8mb4'x'` / `_binary 'x'` / `N'x'` are read; `COMMENT` of a column and a table is kept (`SHOW CREATE TABLE`, `information_schema`, `BACKUP`, after a restart); `SELECT *` lists the columns of a `LATERAL` subquery; `SHA2` of 224 / 384 / 512 bits; `MEDIUMINT`, `TINYTEXT` / `MEDIUMTEXT` / `LONGTEXT`, `TINYBLOB` / `MEDIUMBLOB` / `LONGBLOB` and `CHAR(n)` keep their own range, size and trailing-space rule; a string names a column (`AS 'Total'`), the optimizer words `SQL_NO_CACHE` / `HIGH_PRIORITY` / `STRAIGHT_JOIN` are read and left alone, `LOCK TABLES ... READ LOCAL`, `SET sql_mode = ''` turns `ONLY_FULL_GROUP_BY` off, `SHOW DATABASES | SCHEMAS LIKE` / `WHERE`, a `CHECK` condition written as MySQL writes it (and kept as typed, so `CHECK (qty * 2 > 0)` or `LENGTH(name) > 2` work), the OK packet and `ROW_COUNT()` of a `CALL` (the rows of its last statement that sets a count), a derived table / CTE / view over a `UNION` knows its columns (an unknown one is 1054, a number joined with a string makes a string column) and the two queries of a set operation must give the same number of columns (1222), `FROM (WITH ...)`, `NOT REGEXP` / `REGEXP_LIKE()` in a `CHECK`, the `UPDATE_TIME` of a table (its last commit that wrote rows), `SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = ...` in procedures and triggers, loop labels that close with `END LOOP lbl`, `INSERT INTO t () VALUES ()`, index hints (`FORCE INDEX (i)`) that are read and ignored, an `AVG` used in an expression or a comparison goes on with the 9-digit quotient MySQL holds (`AVG(v) * 3` over 1, 2, 2 is `5.0000`, `AVG(v) = 1.6667` is false), the OK packet of an `ALTER TABLE` that MySQL would copy the table for (a column type changed in a way storage cannot do in place, `ADD CHECK`, `ADD FOREIGN KEY`) says the rows copied, and 0 for the others, `ROW_COUNT()` too, `ALTER TABLE … DROP COLUMN` takes the column out of the UNIQUE keys, indexes and composite PRIMARY KEY that read it (1062 if the shorter key would repeat, 1828 / 1829 when a foreign key needs the column, 1090 for the last one), and **a real `mysqldump` of RuSQL loads into MySQL** (routines and triggers keep the text they were written as: `SHOW CREATE PROCEDURE / FUNCTION / TRIGGER / DATABASE`, `SHOW TRIGGERS`, `information_schema.routines / parameters / triggers / check_constraints`, the UNIQUE keys in `key_column_usage`); `mysqlshow` and `mysqlcheck` work too |
| MCP | AI MCP (Claude Desktop, stdio JSON-RPC, AI MCP tools — execute_sql · confirm_dangerous_sql · run_script · list_databases · list_tables · get_table_schema · explain_query · trace_query · suggest_indexes · get_table_stats · get_fk_graph · get_indexes · sample_data · health_report · list_locks · slow_queries · kill_session · import_csv · export_csv · diff_schema · list_connections · add_connection · update_connection · delete_connection · write_to_editor · new_editor_tab · close_editor_tab · switch_editor_tab · list_editor_tabs · get_editor_tab_content · execute_in_editor · list_app_instances · launch_app · login · start_server · stop_server · get_server_status, SELECT results as structured JSON array, real UI control of the query editor via a file-based command queue (`code/data/ui_commands.json`) + Tauri event bridge — not just SQL execution, dangerous-SQL guard refuses DROP/TRUNCATE/WHERE-less UPDATE·DELETE unless explicitly confirmed, multi-window targeting via an `instance` parameter + `code/data/app_instances.json` heartbeat registry, alwaysAllow auto-configured (no permission popups), no API key required, auto-connect from UI) |
| DBMS | TCP server (native + MySQL wire protocol, result columns typed as a real server sends them: `INT` / `DECIMAL` / `DATE` …), multiple simultaneous client connections, real-time session / transaction / lock monitoring (`information_schema.processlist`·`innodb_trx`·`innodb_locks`·`innodb_lock_waits`), **`KILL [QUERY | CONNECTION] n`** (stops a running SELECT -- in the middle of a sort, a GROUP BY, a window function, a join, a UNION or a scan on the pool's threads --, the SELECT of an INSERT … SELECT, a SELECT or a loop inside a `CALL`, an UPDATE / DELETE / MERGE while it looks for its rows, the query of an `EXPLAIN ANALYZE`, an `EXECUTE` or a `CREATE TABLE … AS SELECT`, the build of a `CREATE INDEX`, or a row-lock wait, or ends a session and rolls its transaction back), **real `SHOW [GLOBAL | SESSION] STATUS`** counters (`Com_*`, `Questions`, `Connections`, `Threads_*`, buffer pool, redo log, row-lock waits; read without taking the database lock), connection-pool support (`COM_CHANGE_USER`/`COM_RESET_CONNECTION`), per-session independent Executor + `shared_ptr<RwLock<SharedDatabase>>` shared state |
| Language | C++, Python, Rust |

<br/>

## Execute

Build once with CMake (see `docs/mds/instructions.md` for the full command reference):
```bash
cmake -S code -B code/build
cmake --build code/build --config Release
```

```bash
# REPL mode
code/build/backend/cli/Release/engine_cli.exe

# Server mode (custom protocol 7878 + MySQL protocol 3306, both listening)
code/build/backend/server/Release/engine_server.exe

# Change or disable MySQL wire protocol port only
code/build/backend/server/Release/engine_server.exe --mysql-port 13306
code/build/backend/server/Release/engine_server.exe --no-mysql

# Specify buffer pool size (default: 64 pages)
code/build/backend/server/Release/engine_server.exe --buffer-pool-size 256
code/build/backend/cli/Release/engine_cli.exe --buffer-pool-size 128

# Custom client CLI (after starting the server)
code/build/backend/client/Release/engine_client.exe -u root -p root -h 127.0.0.1 -P 7878

# Connect directly with MySQL client (mysql CLI, DBeaver, JDBC, etc.)
mysql -h 127.0.0.1 -P 3306 -u root --skip-auto-rehash

# UI mode
cd code/frontend && npm run tauri dev

# Installer for another PC (NSIS): needs the Release engine built first; it carries engine_server.exe, the three Visual C++ runtime DLLs it imports, the MCP script and a Python with the mcp package
# (python.org's embeddable Python, put together by scripts/stage-python.mjs on the first build: it needs the internet and a Python with pip on this PC once)
cmake --build code/build --config Release --target engine_server
cd code/frontend && npm run tauri build   # -> src-tauri/target/release/bundle/nsis/RuSQL_<version>_x64-setup.exe
```

An installed app starts the engine of its own install folder (`engine/`) and keeps its data and connection list in `%APPDATA%\RuSQL\data`; run from inside the source tree (`tauri dev`, `target/release/rusql-ui.exe`) it uses `code/build/` and `code/data` as before. Check an install folder (or a folder made by extracting the setup file) on any PC: `py -3 code/test/frontend/cdp/test_installed_layout.py <folder>`.

**macOS (Apple Silicon and Intel, macOS 13.3 or newer).** The same source builds on macOS (and on Linux): the release page carries one `.dmg` per CPU, `RuSQL_<version>_aarch64.dmg` for Apple Silicon (M1 and later) and `RuSQL_<version>_x64.dmg` for Intel Macs (Apple menu → About This Mac shows which one you have). Open the `.dmg` and drag RuSQL into **Applications**; the engine, a Python with the `mcp` package and the MCP server are inside `RuSQL.app`, nothing else is installed. The app is signed ad hoc, not with an Apple Developer ID, so macOS stops the first start ("cannot be opened because the developer cannot be verified"): press **Open Anyway** under the message about RuSQL in System Settings → Privacy & Security (or run `xattr -dr com.apple.quarantine /Applications/RuSQL.app` once). Start it from Applications, not from the `.dmg` or the Downloads folder: an app started from there runs from a temporary copy, and the MCP buttons refuse to write that path. Data and the connection list are in `~/Library/Application Support/RuSQL/data`. The MCP Agent buttons work as on Windows: `RuSQL.mcpb` is written to `~/Library/Application Support/RuSQL/` and Finder shows it, the config-file button writes `~/Library/Application Support/Claude/claude_desktop_config.json`, and Claude Desktop is quit with ⌘Q. Three things differ because the macOS web view differs: Save / CSV / JSON write the file into the Downloads folder (Finder shows it), confirmations use the system dialog, and the tab shortcuts stay on Ctrl (⌘W would close the window). Build from source on a Mac (Xcode command line tools, CMake, Node.js, Rust):

```bash
cmake -S code -B code/build -DCMAKE_BUILD_TYPE=Release
cmake --build code/build --parallel
ctest --test-dir code/build/backend --output-on-failure      # the whole engine suite
cd code/frontend && npm ci && npm run tauri build            # -> src-tauri/target/release/bundle/dmg/RuSQL_<version>_<arch>.dmg
```

`.github/workflows/macos.yml` does this on GitHub's macOS (Apple Silicon and Intel) and Linux machines and then runs `code/test/mac/smoke_bundle.py` against the installed app (engine, MySQL handshake, bundled Python, the 37 MCP tools). Nobody has clicked through the macOS app by hand yet: the checks above and the screenshots are all that was run on those machines, so the dialogs, the editor, the keyboard shortcuts and the Claude Desktop connection on a Mac are still untested. The first `npm run tauri build` on a Mac downloads a relocatable Python (python-build-standalone, checked against a pinned SHA-256) and installs `mcp` into it.

The MCP server needs no Python on the PC: the install folder has its own (`python/`, with the `mcp` package). The Server Manager's **MCP Agent** panel connects it to Claude Desktop in two ways (use one of them; both together register RuSQL twice):

- **Add to Claude Desktop (extension)** builds `%APPDATA%\RuSQL\RuSQL.mcpb` (a Claude Desktop extension: manifest + server file + icon, naming that Python) and opens an Explorer window with that file selected; double-click it, drop it onto the Claude Desktop window, or pick it in Claude Desktop's Settings → Extensions, and press **Install** in Claude Desktop's own install window. It does not go through `claude_desktop_config.json`, which a freshly installed Microsoft Store Claude Desktop does not always read ([claude-code #26073](https://github.com/anthropics/claude-code/issues/26073)). Press the button again after updating RuSQL. It also removes the RuSQL entry the other button wrote into `claude_desktop_config.json` (nothing else in that file), so RuSQL is not registered twice.
- **Auto-connect Claude Desktop (config file)** writes the same server into `claude_desktop_config.json` (the normal path and the Store package's path; without the bundled Python it looks for a Python on the PATH that really has `mcp`); quit Claude Desktop from its tray icon (right-click → Quit) and start it again afterwards. If the RuSQL extension is already installed, the answer warns that RuSQL would be registered twice.

The 16 tools that only read (`list_databases`, `list_tables`, `get_table_schema`, `get_indexes`, `sample_data`, `explain_query`, `list_locks`, `health_report`, `get_fk_graph`, `slow_queries`, `diff_schema`, `list_connections`, `list_editor_tabs`, `get_editor_tab_content`, `list_app_instances`, `get_server_status`) carry the MCP `readOnlyHint`; Claude Desktop can group them as read-only so they can be allowed at once. The extension route has no `alwaysAllow` list, so Claude asks before the first use of each other tool: choose **Always allow** once while rehearsing.

Check an install folder: `py -3 code/test/frontend/cdp/test_mcpb.py <folder>` (builds the extension, unpacks it the way Claude Desktop does and lists the AI MCP tools) and `py -3 code/test/frontend/cdp/test_mcp_autoconnect.py <folder>` (the config-file route); add `--no-system-python` to hide every Python of the PATH from the app.

<br/>

## Test query

`code/test/test_full.sql` — the golden feature/parity verification script (also diffed line-by-line against the original Rust CLI's output during the C++ port).
`code/test/test_full-ver2.sql` — a second, independent stress-test script (fresh retail-domain schema, intentionally mixed authoring styles, all supported data types/syntax, higher-difficulty queries).

```bash
# Run from the repo root
code/build/backend/cli/Release/engine_cli.exe < code/test/test_full.sql
code/build/backend/cli/Release/engine_cli.exe < code/test/test_full-ver2.sql
```

```sql
-- Init
DROP USER IF EXISTS 'testuser'@'%';
DROP DATABASE IF EXISTS company;
CREATE DATABASE company;
USE company;

-- DDL: Tables
CREATE TABLE department (
    id            INT            AUTO INCREMENT,
    code          VARCHAR(10)    NOT NULL,
    name          VARCHAR(100)   NOT NULL,
    budget        DECIMAL(15,2)  DEFAULT 0.00 CHECK (budget >= 0),
    annual_target BIGINT         DEFAULT 0,
    headcount     SMALLINT       DEFAULT 0 CHECK (headcount >= 0),
    floor_num     TINYINT        DEFAULT 1,
    is_active     BOOLEAN        DEFAULT true,
    established   DATE,
    open_time     TIME,
    fiscal_year   YEAR,
    description   TEXT,
    metadata      JSON,
    dept_type     ENUM('engineering','sales','marketing','finance','hr','ops','legal'),
    perks         SET('gym','cafe','parking','library','childcare'),
    contact_email VARCHAR(100),
    location      VARCHAR(100),
    created_at    TIMESTAMP,
    CONSTRAINT pk_dept     PRIMARY KEY (id),
    UNIQUE KEY uq_dept_code (code),
    UNIQUE KEY uq_dept_name (name)
);

CREATE TABLE employee (
    id               INT            AUTO INCREMENT,
    employee_code    BIGINT         NOT NULL,
    first_name       VARCHAR(50)    NOT NULL,
    last_name        VARCHAR(50)    NOT NULL,
    email            VARCHAR(100)   NOT NULL,
    birth_date       DATE,
    hire_date        DATE           NOT NULL,
    termination_date DATETIME,
    salary           DECIMAL(12,2)  CHECK (salary > 0),
    performance      DOUBLE         DEFAULT 0.0 CHECK (performance BETWEEN 0.0 AND 10.0),
    department_id    INT,
    manager_id       INT,
    job_title        VARCHAR(100),
    emp_type         ENUM('full_time','part_time','contract','intern') DEFAULT 'full_time',
    skills           SET('python','java','rust','sql','ml','devops','design'),
    experience_years TINYINT        DEFAULT 0,
    is_manager       BOOLEAN        DEFAULT false,
    annual_leave     SMALLINT       DEFAULT 20,
    personal_data    JSON,
    bio              TEXT,
    CONSTRAINT pk_employee  PRIMARY KEY (id),
    UNIQUE KEY uq_emp_code  (employee_code),
    UNIQUE KEY uq_emp_email (email),
    CONSTRAINT fk_emp_dept  FOREIGN KEY (department_id) REFERENCES department(id) ON DELETE SET NULL ON UPDATE CASCADE
);

CREATE TABLE project (
    id            INT            AUTO INCREMENT,
    code          VARCHAR(20)    NOT NULL,
    name          VARCHAR(200)   NOT NULL,
    description   TEXT,
    budget        DECIMAL(15,2)  DEFAULT 0.00 CHECK (budget >= 0),
    team_size     SMALLINT       DEFAULT 1,
    priority      TINYINT        DEFAULT 3 CHECK (priority BETWEEN 1 AND 5),
    start_date    DATE,
    end_date      DATE,
    deadline      DATETIME,
    updated_at    TIMESTAMP,
    revenue       FLOAT          DEFAULT 0.0,
    completion    DOUBLE         DEFAULT 0.0 CHECK (completion BETWEEN 0.0 AND 100.0),
    department_id INT            NOT NULL,
    lead_id       INT,
    status        ENUM('planning','active','on_hold','completed','cancelled') DEFAULT 'planning',
    tech_stack    SET('frontend','backend','database','mobile','cloud','ai','security'),
    is_public     BOOLEAN        DEFAULT false,
    contract_data JSON,
    CONSTRAINT pk_project   PRIMARY KEY (id),
    UNIQUE KEY uq_proj_code (code),
    CONSTRAINT fk_proj_dept FOREIGN KEY (department_id) REFERENCES department(id) ON DELETE RESTRICT ON UPDATE CASCADE,
    CONSTRAINT fk_proj_lead FOREIGN KEY (lead_id)       REFERENCES employee(id)  ON DELETE CASCADE  ON UPDATE CASCADE
);

-- DDL: Index
CREATE INDEX idx_dept_type    ON department (dept_type);
CREATE INDEX idx_dept_active  ON department (is_active);
CREATE INDEX idx_emp_dept     ON employee (department_id);
CREATE INDEX idx_emp_type     ON employee (emp_type);
CREATE INDEX idx_emp_dept_sal ON employee (department_id, salary);
CREATE INDEX idx_proj_dept    ON project (department_id);
CREATE INDEX idx_proj_status  ON project (status);
CREATE INDEX idx_proj_dates   ON project (start_date, end_date);

-- DDL: Index (Hash)
CREATE INDEX idx_emp_email  ON employee   (email) USING HASH;
CREATE INDEX idx_dept_code  ON department (code)  USING HASH;

-- DDL: Views
CREATE VIEW v_active_dept  AS SELECT id, code, name, budget, dept_type, headcount FROM department WHERE is_active = true;
CREATE VIEW v_dept_finance AS SELECT id, name, budget, annual_target, fiscal_year FROM department;
CREATE VIEW v_active_emp   AS SELECT id, first_name, last_name, email, department_id, job_title FROM employee WHERE termination_date IS NULL;
CREATE VIEW v_manager      AS SELECT id, first_name, last_name, department_id, salary, performance FROM employee WHERE is_manager = true;
CREATE VIEW v_senior_emp   AS SELECT id, first_name, last_name, experience_years, salary, skills FROM employee WHERE experience_years >= 7;
CREATE VIEW v_active_proj  AS SELECT id, code, name, status, priority, department_id FROM project WHERE status = 'active';
CREATE VIEW v_high_priority AS SELECT id, name, priority, budget, department_id FROM project WHERE priority <= 2;

-- DDL: Verify
SHOW TABLES;
DESCRIBE employee;
SHOW INDEX FROM project;
SHOW CREATE TABLE employee;
SHOW CREATE VIEW v_active_emp;
CREATE DATABASE IF NOT EXISTS company;
CREATE TABLE IF NOT EXISTS department (dummy INT);

-- INSERT: department
INSERT INTO department (code, name, budget, annual_target, headcount, floor_num, is_active, established, open_time, fiscal_year, description, metadata, dept_type, perks, contact_email, location, created_at) VALUES
    ('ENG','Engineering',     5000000.00,10000000,20,3,true, '2010-01-15','09:00:00',2024,'Core product development','{"building":"A","room":3}','engineering','gym,cafe,parking',  'eng@co.com','Building A 3F','2010-01-15 09:00:00'),
    ('MKT','Marketing',       1500000.00, 3000000, 8,2,true, '2012-06-01','08:30:00',2024,'Brand and growth',       '{"building":"B","room":2}','marketing',  'cafe,parking',       'mkt@co.com','Building B 2F','2012-06-01 08:30:00'),
    ('FIN','Finance',         1200000.00, 2000000, 5,4,true, '2011-03-10','09:00:00',2024,'Financial planning',     '{"building":"A","room":4}','finance',    'cafe,library',       'fin@co.com','Building A 4F','2011-03-10 09:00:00'),
    ('HRS','Human Resources',  600000.00,  800000, 4,1,true, '2013-09-01','08:00:00',2024,'Talent management',      '{"building":"C","room":1}','hr',         'gym,cafe,childcare', 'hr@co.com', 'Building C 1F','2013-09-01 08:00:00'),
    ('OPS','Operations',      2000000.00, 4000000,12,2,false,'2014-11-15','07:00:00',2023,'Cloud infrastructure',   '{"building":"D","room":2}','ops',        'parking',            'ops@co.com','Building D 2F','2014-11-15 07:00:00');

-- INSERT: employee
INSERT INTO employee (employee_code,first_name,last_name,email,birth_date,hire_date,salary,performance,department_id,manager_id,job_title,emp_type,skills,experience_years,is_manager,annual_leave,personal_data,bio) VALUES
    (1001,'Alice', 'Johnson', 'alice.j@co.com',  '1990-05-15','2018-03-01',120000.00,9.5,1,NULL,'Sr Engineer',  'full_time','python,rust,sql,devops', 8,true, 25,'{"emergency":"Bob"}',    'Systems programmer'),
    (1002,'Bob',   'Smith',   'bob.s@co.com',    '1988-11-20','2016-07-15', 95000.00,8.0,1,   1,'Backend Eng',  'full_time','java,sql,devops',        10,false,20,'{"emergency":"Alice"}', 'API specialist'),
    (1003,'Carol', 'Williams','carol.w@co.com',  '1993-02-28','2020-01-10', 85000.00,7.5,2,NULL,'Mkt Manager',  'full_time','design,python',           5,true, 20,'{"emergency":"Dave"}',  'Brand expert'),
    (1004,'Dave',  'Brown',   'dave.b@co.com',   '1995-08-10','2021-06-01', 75000.00,8.5,2,   3,'Content Spec', 'full_time','design',                  4,false,20,'{"emergency":"Carol"}','Strategist'),
    (1005,'Eve',   'Davis',   'eve.d@co.com',    '1985-12-01','2012-04-20',140000.00,9.8,3,NULL,'Finance Dir',  'full_time','sql,ml',                 14,true, 30,'{"emergency":"Frank"}','Risk expert'),
    (1006,'Frank', 'Miller',  'frank.m@co.com',  '1992-07-25','2019-09-15', 78000.00,7.0,3,   5,'Analyst',      'full_time','sql,python',              6,false,20,'{"emergency":"Eve"}',   'Quant analyst'),
    (1007,'Grace', 'Wilson',  'grace.w@co.com',  '1997-04-12','2022-02-01', 65000.00,8.2,4,NULL,'HR Spec',      'full_time','design',                  3,false,20,'{"emergency":"Henry"}', 'Talent acq'),
    (1008,'Henry', 'Moore',   'henry.m@co.com',  '1991-09-30','2017-11-01', 90000.00,8.8,1,   1,'DevOps Eng',   'full_time','rust,devops,sql',         8,false,22,'{"emergency":"Grace"}', 'Infra specialist'),
    (1009,'Iris',  'Taylor',  'iris.t@co.com',   '1999-01-05','2023-08-15', 55000.00,7.8,1,   1,'Jr Developer', 'part_time','python,sql',              2,false,15,'{"emergency":"Jack"}',  'Full-stack dev'),
    (1010,'Jack',  'Anderson','jack.a@co.com',   '1994-06-18','2020-05-10', 70000.00,6.5,NULL,NULL,'Consultant','contract', 'sql,ml',                  7,false,10,'{"emergency":"Iris"}',  'Data consultant'),
    (1011,'Karen', 'Lee',     'karen.l@co.com',  '1989-03-22','2015-08-01',110000.00,9.2,1,NULL,'Lead Eng',     'full_time','python,rust,devops',      11,true, 25,'{"emergency":"Liam"}',  'Platform lead'),
    (1012,'Liam',  'Chen',    'liam.c@co.com',   '1996-11-14','2021-03-15', 80000.00,7.9,2,   3,'Mkt Analyst',  'full_time','python,design',            4,false,20,'{"emergency":"Karen"}','Data marketer');

-- INSERT: project
INSERT INTO project (code,name,description,budget,team_size,priority,start_date,end_date,deadline,revenue,completion,department_id,lead_id,status,tech_stack,is_public,contract_data) VALUES
    ('PRJ-001','Core Platform Rewrite','Legacy to Rust',      2000000.00,8,1,'2024-01-01','2024-12-31','2025-01-01 00:00:00',8000000.0, 45.0,1,1, 'active',   'backend,database,cloud',   false,'{"client":"internal","type":"capex"}'),
    ('PRJ-002','AI Engine',            'ML recommendations',  1500000.00,5,2,'2024-03-01','2024-09-30','2024-10-01 00:00:00',5000000.0, 70.0,1,11,'active',   'backend,ai,database',       false,'{"client":"internal","type":"opex"}'),
    ('PRJ-003','Brand Refresh',        'Identity overhaul',    500000.00,4,2,'2024-02-15','2024-06-30','2024-07-01 00:00:00',      0.0,100.0,2,3, 'completed','frontend,ai',               true, '{"client":"external","type":"marketing"}'),
    ('PRJ-004','Finance Dashboard',    'Real-time reporting',  800000.00,6,3,'2024-04-01',NULL,        '2024-11-01 00:00:00',2000000.0, 30.0,3,5, 'active',   'frontend,backend,database', false,'{"client":"internal","type":"capex"}'),
    ('PRJ-006','Mobile App MVP',       'iOS and Android',     1200000.00,7,1,'2023-09-01','2024-05-31','2024-06-01 00:00:00',3000000.0,100.0,1,8, 'completed','mobile,backend,cloud',      true, '{"client":"external","type":"revenue"}');

-- SELECT
SELECT id, first_name, last_name, salary FROM employee WHERE salary >= 80000 AND emp_type = 'full_time' ORDER BY salary DESC;
SELECT first_name, last_name FROM employee ORDER BY hire_date LIMIT 1, 3;
SELECT DISTINCT emp_type FROM employee ORDER BY emp_type;
SELECT first_name FROM employee WHERE department_id IN (1,2) AND salary BETWEEN 70000 AND 130000;
SELECT first_name, last_name FROM employee WHERE first_name LIKE 'A%' OR department_id IS NULL;
SELECT first_name FROM employee WHERE first_name REGEXP '^[AEI]';
SELECT first_name FROM employee WHERE first_name NOT REGEXP '^[AEI]' ORDER BY first_name LIMIT 5;
SELECT first_name, REGEXP_LIKE(first_name,'^A') AS starts_a, REGEXP_REPLACE(email,'@co.com','') AS username FROM employee LIMIT 3;
SELECT name, budget FROM department WHERE NOT (budget < 1000000);
SELECT id, metadata->>'$.building' AS building, metadata->>'$.room' AS room FROM department ORDER BY id;
SELECT id, personal_data->>'$.emergency' AS emergency FROM employee LIMIT 4;
SELECT id, JSON_EXTRACT(contract_data,'$.type') AS contract_type, JSON_VALUE(contract_data,'$.client') AS client FROM project ORDER BY id LIMIT 4;

-- Aggregate
SELECT COUNT(*), SUM(salary), AVG(salary), MAX(salary), MIN(salary) FROM employee;
SELECT department_id, COUNT(*) AS headcount, AVG(salary) AS avg_salary FROM employee GROUP BY department_id HAVING headcount >= 2 ORDER BY avg_salary DESC;
SELECT emp_type, GROUP_CONCAT(first_name SEPARATOR ', ') AS names FROM employee GROUP BY emp_type ORDER BY emp_type;
SELECT COUNT(DISTINCT department_id), SUM(DISTINCT budget), STDDEV(budget), VARIANCE(budget) FROM project;
SELECT emp_type, COUNT(*) AS n, SUM(salary) AS total FROM employee GROUP BY emp_type ORDER BY total DESC;

-- Parser Compatibility
SELECT id, first_name, emp_type FROM employee WHERE emp_type <> 'contract' AND department_id <> 3 ORDER BY id LIMIT 4;
SELECT first_name || ' ' || last_name AS full_name FROM employee ORDER BY id LIMIT 4;
SELECT first_name, salary, salary % 10000 AS mod_val FROM employee ORDER BY id LIMIT 4;
SELECT id, first_name, salary FROM employee ORDER BY salary DESC LIMIT 3, 3;
SELECT first_name, is_manager FROM employee WHERE is_manager = TRUE ORDER BY id;
SELECT first_name, is_manager FROM employee WHERE is_manager = FALSE AND department_id IS NOT NULL ORDER BY id LIMIT 4;
SELECT `first_name`, `last_name`, `salary` FROM `employee` WHERE `department_id` = 1 ORDER BY `salary` DESC;

-- Join
SELECT e.first_name, e.last_name, d.name AS dept_name, e.salary FROM employee e JOIN department d ON e.department_id = d.id ORDER BY e.salary DESC;
SELECT e.first_name, d.name AS dept, p.name AS project, p.status FROM employee e JOIN project p ON e.id = p.lead_id JOIN department d ON e.department_id = d.id ORDER BY e.first_name;
SELECT e.first_name, d.name AS dept_name FROM employee e LEFT JOIN department d ON e.department_id = d.id ORDER BY e.id;
SELECT d.name AS dept_name, p.name AS proj_name FROM department d RIGHT JOIN project p ON d.id = p.department_id ORDER BY p.id;
SELECT d.name, p.name AS project FROM department d FULL OUTER JOIN project p ON d.id = p.department_id ORDER BY d.name LIMIT 8;
SELECT d.name AS dept, e.first_name FROM department d CROSS JOIN employee e ORDER BY d.name, e.id LIMIT 6;

-- Subquery
SELECT first_name, salary FROM employee WHERE salary > (SELECT AVG(salary) FROM employee);
SELECT first_name, last_name FROM employee WHERE id IN (SELECT lead_id FROM project WHERE budget > 1000000);
SELECT first_name FROM employee WHERE EXISTS (SELECT 1 FROM project p WHERE p.lead_id = employee.id AND p.status = 'active');
SELECT status, avg_completion FROM (SELECT status, AVG(completion) AS avg_completion FROM project GROUP BY status) AS sub WHERE avg_completion > 30;
SELECT first_name, (SELECT MAX(salary) FROM employee) AS max_salary FROM employee ORDER BY salary DESC LIMIT 3;
SELECT name FROM project WHERE department_id NOT IN (SELECT id FROM department WHERE is_active = false);

-- Set Operations
SELECT first_name AS label, 'employee' AS entity FROM employee WHERE department_id = 1
UNION
SELECT name, 'project' AS entity FROM project WHERE department_id = 1
ORDER BY label;

SELECT lead_id AS person_id FROM project WHERE status = 'active'
UNION ALL
SELECT lead_id FROM project WHERE completion >= 50
ORDER BY person_id;

SELECT lead_id FROM project WHERE budget >= 1000000
INTERSECT
SELECT lead_id FROM project WHERE status = 'active';

SELECT id FROM employee
EXCEPT
SELECT lead_id FROM project WHERE lead_id IS NOT NULL;

-- CTE
WITH high_performer AS (
    SELECT id, first_name, last_name, salary, department_id FROM employee WHERE performance >= 9.0
)
SELECT hp.first_name, hp.salary, d.name AS department
FROM high_performer hp JOIN department d ON hp.department_id = d.id ORDER BY hp.salary DESC;

WITH dept_stats AS (
    SELECT department_id, COUNT(*) AS headcount, SUM(salary) AS total_salary FROM employee GROUP BY department_id
),
proj_count AS (
    SELECT department_id, COUNT(*) AS num_projects FROM project GROUP BY department_id
)
SELECT d.name, ds.headcount, ds.total_salary, pc.num_projects
FROM department d
LEFT JOIN dept_stats ds ON d.id = ds.department_id
LEFT JOIN proj_count pc ON d.id = pc.department_id
ORDER BY d.id;

WITH RECURSIVE mgmt_tree AS (
    SELECT id, first_name, last_name, manager_id, 0 AS depth
    FROM employee WHERE manager_id IS NULL
    UNION ALL
    SELECT e.id, e.first_name, e.last_name, e.manager_id, t.depth + 1
    FROM employee e JOIN mgmt_tree t ON e.manager_id = t.id
)
SELECT id, first_name, last_name, depth FROM mgmt_tree ORDER BY depth, id;

-- Window Functions
-- Short frames and named windows
SELECT id, salary,
    SUM(salary) OVER (ORDER BY id ROWS UNBOUNDED PRECEDING) AS running_total,
    AVG(salary) OVER w                                      AS dept_avg,
    RANK()      OVER (w ORDER BY salary DESC)               AS dept_rank
FROM employee WINDOW w AS (PARTITION BY department_id) ORDER BY id;

-- RANGE frames reach the rows whose ORDER BY value is within n of the current row's (INTERVAL n DAY for dates)
SELECT id, salary,
    COUNT(*) OVER (ORDER BY salary RANGE BETWEEN 500 PRECEDING AND 500 FOLLOWING) AS similar_pay
FROM employee ORDER BY id;

SELECT first_name, salary,
    ROW_NUMBER()   OVER (ORDER BY salary DESC)                                 AS overall_rank,
    RANK()         OVER (PARTITION BY department_id ORDER BY salary DESC)      AS dept_rank,
    DENSE_RANK()   OVER (PARTITION BY department_id ORDER BY salary DESC)      AS dept_dense,
    LAG(salary,1)  OVER (PARTITION BY department_id ORDER BY salary)           AS prev_salary,
    LEAD(salary,1) OVER (PARTITION BY department_id ORDER BY salary)           AS next_salary,
    FIRST_VALUE(salary) OVER (PARTITION BY department_id ORDER BY salary DESC) AS top_in_dept
FROM employee WHERE department_id IS NOT NULL ORDER BY department_id, salary DESC;

SELECT id, salary,
    SUM(salary)    OVER (ORDER BY id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)     AS running_total,
    AVG(salary)    OVER (ORDER BY id ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING)             AS moving_avg,
    NTH_VALUE(salary,2) OVER (ORDER BY id ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS second_val,
    NTILE(3)       OVER (ORDER BY salary)  AS bucket,
    PERCENT_RANK() OVER (ORDER BY salary)  AS pct_rank,
    CUME_DIST()    OVER (ORDER BY salary)  AS cume_d
FROM employee ORDER BY id;

-- Windows over groups and aggregates, and inside expressions (rows that tie in ORDER BY are peers)
SELECT department_id, SUM(salary) AS payroll,
    RANK() OVER (ORDER BY SUM(salary) DESC)  AS payroll_rank,
    SUM(salary) / SUM(SUM(salary)) OVER ()   AS share_of_total
FROM employee GROUP BY department_id ORDER BY payroll_rank;

SELECT department_id,
    SUM(budget)     OVER (PARTITION BY department_id) AS dept_budget_total,
    COUNT(*)        OVER (PARTITION BY department_id) AS dept_proj_count,
    MAX(completion) OVER (PARTITION BY department_id) AS max_completion
FROM project ORDER BY department_id;

-- Scalar Functions
SELECT UPPER(first_name), LOWER(last_name), LENGTH(email), CONCAT(first_name,' ',last_name) AS full_name FROM employee LIMIT 3;
SELECT SUBSTR(email,1,5) AS prefix, REPLACE(email,'@co.com','') AS username, LPAD(id,5,'0') AS padded FROM employee LIMIT 3;
SELECT LEFT(first_name,3) AS pfx, REVERSE(last_name) AS rev, REPEAT('-',3) AS sep, INSTR(email,'@') AS at_pos, ASCII('A') AS ascii_a, HEX(255) AS hex_val, FORMAT(salary,0) AS fmt_sal FROM employee LIMIT 3;
SELECT ROUND(3.14159,2), ABS(-9.99), CEIL(2.1), FLOOR(2.9), MOD(17,5), SQRT(144), POW(2,10), LOG2(1024), LOG10(1000), PI(), SIGN(-1), TRUNCATE(9.876,1), RAND() >= 0 AS rand_ok;
SELECT YEAR(hire_date), MONTH(hire_date), DAY(hire_date), DAYOFWEEK(hire_date), DATEDIFF('2026-05-01',hire_date) AS days_employed, DATE_FORMAT(hire_date,'%Y-%m') AS hire_month, DATE_ADD(hire_date, INTERVAL 1 YEAR) AS anniversary, TIMESTAMPDIFF(YEAR,hire_date,'2026-05-01') AS years_employed FROM employee LIMIT 3;
SELECT COALESCE(department_id,-1) AS dept_or_default, IFNULL(department_id,-1) AS dept_ifnull, NULLIF(emp_type,'contract') AS nullif_contract, GREATEST(1,5,3), LEAST(1,5,3), CAST(experience_years AS INT) AS exp_int, IF(salary>100000,'Senior','Standard') AS emp_level, CASE WHEN salary >= 120000 THEN 'Senior' WHEN salary >= 80000 THEN 'Mid' ELSE 'Junior' END AS grade, MD5(email), LENGTH(UUID()) > 0 AS uuid_ok FROM employee LIMIT 3;
SELECT CONCAT_WS(' ', first_name, last_name) AS full_name, CONCAT_WS(', ', job_title, emp_type) AS role FROM employee LIMIT 4;
SELECT CAST(salary AS SIGNED) AS sal_int, CAST(performance AS DECIMAL) AS perf_dec, CAST(hire_date AS DATE) AS hire_d, CAST(hire_date AS DATETIME) AS hire_dt FROM employee LIMIT 3;
SELECT CONVERT(salary, CHAR) AS sal_str, CONVERT(experience_years, UNSIGNED) AS exp_uint, CAST('2024-06-01' AS DATE) AS parsed_date FROM employee LIMIT 3;

-- Insert Variants
INSERT IGNORE INTO department (code, name, budget, dept_type) VALUES ('ENG', 'Engineering Dup', 0, 'engineering');

INSERT INTO employee (employee_code,first_name,last_name,email,hire_date,salary,department_id)
    VALUES (1001,'Alice','Johnson','alice.j@co.com','2018-03-01',130000,1)
    ON DUPLICATE KEY UPDATE salary=130000;
SELECT id, first_name, salary FROM employee WHERE employee_code=1001;
UPDATE employee SET salary=120000 WHERE employee_code=1001;

CREATE TABLE project_backup (id INT PRIMARY KEY, code VARCHAR(20), name VARCHAR(200), budget DECIMAL(15,2));
INSERT INTO project_backup SELECT id, code, name, budget FROM project WHERE status='completed';
SELECT * FROM project_backup ORDER BY id;
TRUNCATE TABLE project_backup;
DROP TABLE project_backup;

-- Returning
INSERT INTO department (code,name,budget,dept_type) VALUES ('TMP','Temporary',0,'hr') RETURNING id, code, name;
DELETE FROM department WHERE code='TMP' RETURNING id, name;
UPDATE employee SET salary=salary+1000 WHERE id=1 RETURNING id, first_name, salary;
UPDATE employee SET salary=salary-1000 WHERE id=1;

-- Multi-table DML
UPDATE employee e, department d SET e.salary=e.salary+500, d.headcount=d.headcount+1
    WHERE e.department_id=d.id AND d.code='ENG';
UPDATE employee SET salary=salary-500 WHERE department_id=1;
DELETE project FROM project
    JOIN department ON project.department_id=department.id
    WHERE project.status='cancelled';

-- Alter Table
ALTER TABLE employee ADD COLUMN profile_url VARCHAR(200);
UPDATE employee SET profile_url=CONCAT('linkedin.com/',LOWER(first_name)) WHERE id<=3;
ALTER TABLE employee RENAME COLUMN profile_url TO linkedin_url;
SELECT id, first_name, linkedin_url FROM employee WHERE linkedin_url IS NOT NULL ORDER BY id;
ALTER TABLE employee DROP COLUMN linkedin_url;
ALTER TABLE employee MODIFY COLUMN job_title VARCHAR(150) DEFAULT 'Staff';
ALTER TABLE project ADD CONSTRAINT uq_proj_name UNIQUE (name);
ALTER TABLE project DROP CONSTRAINT uq_proj_name;
ALTER TABLE project ADD CONSTRAINT chk_team_size CHECK (team_size >= 1);
ALTER TABLE project DROP CONSTRAINT chk_team_size;

-- ENUM / SET
INSERT INTO employee (employee_code,first_name,last_name,email,hire_date,salary,department_id,emp_type)
    VALUES (9999,'Bad','Type','bad@co.com','2024-01-01',50000,1,'freelance');
INSERT INTO department (code,name,budget,dept_type,perks)
    VALUES ('BAD','Bad Dept',0,'engineering','sauna');
SELECT code, dept_type, perks FROM department ORDER BY id LIMIT 3;

-- FK
DELETE FROM department WHERE code='ENG';

INSERT INTO department (code,name,budget,dept_type) VALUES ('DEL','ToDelete',1000.00,'hr');
INSERT INTO employee (employee_code,first_name,last_name,email,hire_date,salary,department_id)
    SELECT 8888,'Delete','Test','delete.test@co.com','2024-01-01',60000,id FROM department WHERE code='DEL';
SELECT id, first_name, department_id FROM employee WHERE employee_code=8888;
DELETE FROM department WHERE code='DEL';
SELECT id, first_name, department_id FROM employee WHERE employee_code=8888;
DELETE FROM employee WHERE employee_code=8888;

INSERT INTO employee (employee_code,first_name,last_name,email,hire_date,salary,department_id)
    VALUES (7777,'Cascade','Test','cascade.test@co.com','2024-01-01',60000,1);
INSERT INTO project (code,name,budget,department_id,lead_id,status)
    SELECT 'TMP-CAS','Cascade Test',0,1,id,'planning' FROM employee WHERE employee_code=7777;
SELECT COUNT(*) AS proj_before FROM project WHERE code='TMP-CAS';
DELETE FROM employee WHERE employee_code=7777;
SELECT COUNT(*) AS proj_after FROM project WHERE code='TMP-CAS';

-- Merge
INSERT INTO department (code,name,budget,dept_type) VALUES ('TMP','Temp Dept',0.00,'hr');
CREATE TABLE dept_upd (code VARCHAR(10) PRIMARY KEY, name VARCHAR(100), budget DECIMAL(15,2), dept_type ENUM('engineering','sales','marketing','finance','hr','ops','legal'));
INSERT INTO dept_upd VALUES
    ('ENG','Engineering Pro',6000000.00,'engineering'),
    ('TMP','Temp Closed',    0.00,'hr'),
    ('NEW','New Division',   500000.00,'sales');
MERGE INTO department USING dept_upd ON department.code=dept_upd.code
    WHEN MATCHED AND dept_upd.budget=0.00 THEN DELETE
    WHEN MATCHED THEN UPDATE SET budget=dept_upd.budget
    WHEN NOT MATCHED THEN INSERT (code,name,budget) VALUES (dept_upd.code,dept_upd.name,dept_upd.budget);
SELECT code, name, budget FROM department ORDER BY id;
DROP TABLE dept_upd;

-- Stored Procedures
CREATE PROCEDURE classify_salary(IN p_salary INT) BEGIN DECLARE grade VARCHAR(20) DEFAULT 'standard'; IF p_salary >= 120000 THEN SET grade = 'senior'; ELSEIF p_salary >= 80000 THEN SET grade = 'mid'; END IF; SELECT grade AS salary_grade; END;
CALL classify_salary(130000);
CALL classify_salary(85000);
CALL classify_salary(50000);
DROP PROCEDURE classify_salary;

CREATE PROCEDURE sum_to_n(IN n INT) BEGIN DECLARE i INT DEFAULT 1; DECLARE total INT DEFAULT 0; WHILE i <= n DO SET total = total + i; SET i = i + 1; END WHILE; SELECT total AS result; END;
CALL sum_to_n(10);
DROP PROCEDURE sum_to_n;

CREATE PROCEDURE odd_sum(IN n INT) BEGIN DECLARE i INT DEFAULT 0; DECLARE total INT DEFAULT 0; calc: LOOP SET i = i + 1; IF i > n THEN LEAVE calc; END IF; IF MOD(i,2) = 0 THEN ITERATE calc; END IF; SET total = total + i; END LOOP; SELECT total AS odd_sum; END;
CALL odd_sum(10);
DROP PROCEDURE odd_sum;

CREATE PROCEDURE countdown(IN start_val INT) BEGIN DECLARE counter INT; SET counter = start_val; REPEAT SET counter = counter - 1; UNTIL counter <= 0 END REPEAT; SELECT counter AS final; END;
CALL countdown(5);
DROP PROCEDURE countdown;

CREATE PROCEDURE double_val(IN x INT) BEGIN DECLARE result INT; SET result = x * 2; SELECT result AS doubled; END;
CALL double_val(21);
DROP PROCEDURE double_val;

-- Prepared Statement
PREPARE find_emp FROM 'SELECT id, first_name, salary FROM employee WHERE id = ?';
SET @eid = 3;
EXECUTE find_emp USING @eid;
SET @eid = 5;
EXECUTE find_emp USING @eid;
DEALLOCATE PREPARE find_emp;
SET @cutoff = 9.0;
SELECT first_name, performance FROM employee WHERE performance >= 9.0 ORDER BY performance DESC;

-- Triggers
CREATE TRIGGER trg_after_insert_emp AFTER INSERT ON employee FOR EACH ROW
    UPDATE department SET headcount = headcount + 1 WHERE id = 1;
INSERT INTO employee (employee_code,first_name,last_name,email,hire_date,salary,department_id)
    VALUES (6666,'Trigger','Test','trigger.test@co.com','2024-01-01',60000,2);
SELECT headcount FROM department WHERE id=1;
DELETE FROM employee WHERE employee_code=6666;
DROP TRIGGER IF EXISTS trg_after_insert_emp;

CREATE TRIGGER trg_before_update_proj BEFORE UPDATE ON project FOR EACH ROW
    UPDATE department SET is_active=true WHERE id=1;
UPDATE project SET budget=budget+1 WHERE code='PRJ-004';
SELECT is_active FROM department WHERE id=1;
UPDATE project SET budget=budget-1 WHERE code='PRJ-004';
DROP TRIGGER IF EXISTS trg_before_update_proj;

CREATE TRIGGER trg_after_delete_proj AFTER DELETE ON project FOR EACH ROW
    UPDATE department SET headcount=headcount-1 WHERE id=1;
DELETE FROM project WHERE code='PRJ-003';
SELECT headcount FROM department WHERE id=1;
DROP TRIGGER IF EXISTS trg_after_delete_proj;
INSERT INTO project (code,name,budget,department_id,lead_id,status,tech_stack)
    VALUES ('PRJ-003','Brand Refresh',500000.00,2,3,'completed','frontend,ai');

-- Transactions
BEGIN;
INSERT INTO employee (employee_code,first_name,last_name,email,hire_date,salary,department_id)
    VALUES (5555,'Txn','Test','txn.test@co.com','2024-01-01',70000,1);
SAVEPOINT sp_insert;
UPDATE employee SET salary=999999 WHERE employee_code=5555;
SELECT salary FROM employee WHERE employee_code=5555;
ROLLBACK TO SAVEPOINT sp_insert;
SELECT salary FROM employee WHERE employee_code=5555;
COMMIT;
SELECT employee_code, first_name, salary FROM employee WHERE employee_code=5555;
DELETE FROM employee WHERE employee_code=5555;

BEGIN;
UPDATE department SET budget=0 WHERE code='ENG';
ROLLBACK;
SELECT budget FROM department WHERE code='ENG';

BEGIN;
SAVEPOINT sp_check;
RELEASE SAVEPOINT sp_check;
COMMIT;

-- Isolation Level
SET ISOLATION LEVEL SERIALIZABLE;
SHOW ISOLATION LEVEL;
SET ISOLATION LEVEL REPEATABLE READ;
SHOW ISOLATION LEVEL;
SET ISOLATION LEVEL READ COMMITTED;
SHOW ISOLATION LEVEL;
SET ISOLATION LEVEL READ UNCOMMITTED;
SET ISOLATION LEVEL READ COMMITTED;

-- Locking
BEGIN;
SELECT id, first_name, salary FROM employee WHERE id=1 FOR UPDATE;
SHOW LOCKS;
COMMIT;

BEGIN;
SELECT id, name FROM department WHERE id=1 FOR SHARE;
SELECT id, name FROM department WHERE id=2 FOR SHARE;
SHOW LOCKS;
COMMIT;

-- EXPLAIN
EXPLAIN SELECT * FROM employee WHERE id=1;
EXPLAIN SELECT * FROM employee WHERE department_id=1;
EXPLAIN SELECT * FROM employee WHERE email = 'alice.j@co.com';
SELECT id, first_name, email FROM employee WHERE email = 'alice.j@co.com';
EXPLAIN SELECT id, name FROM department WHERE code = 'ENG';
SELECT id, name FROM department WHERE code = 'ENG';
EXPLAIN SELECT e.first_name, d.name, p.name FROM employee e
    JOIN department d ON e.department_id=d.id
    JOIN project p ON d.id=p.department_id;

-- Histogram
ANALYZE TABLE department;
ANALYZE TABLE employee;
ANALYZE TABLE project;
CREATE INDEX idx_emp_salary ON employee (salary);
EXPLAIN SELECT * FROM employee WHERE salary > 100000;
EXPLAIN SELECT * FROM employee WHERE salary < 80000;
EXPLAIN SELECT * FROM employee WHERE salary >= 80000;
EXPLAIN SELECT * FROM employee WHERE id > 8;
EXPLAIN SELECT * FROM employee WHERE id BETWEEN 3 AND 9;
EXPLAIN SELECT * FROM employee WHERE department_id > 2;
EXPLAIN ANALYZE SELECT * FROM employee WHERE department_id=1 AND salary >= 80000;
-- TRACE runs the statement and lists the steps of its path (parse, locks, scan, sort, group, redo log) with rows and time
TRACE SELECT department_id, COUNT(*) FROM employee GROUP BY department_id ORDER BY department_id;
-- SUGGEST INDEX reads a SELECT / UPDATE / DELETE and says which index would let it stop scanning, why, and how many rows it would read (nothing is created; a table under 100 rows gets no suggestion)
SUGGEST INDEX SELECT * FROM employee WHERE department_id=1 AND salary >= 80000 ORDER BY hire_date;
-- it reads CTEs, subqueries (IN / EXISTS / scalar, correlated too), UNION branches and the branches of an OR, each on its own, and says which part (the `block` column) a suggestion is for
SUGGEST INDEX SELECT * FROM employee WHERE department_id IN (SELECT id FROM department WHERE name = 'Dev');
-- EXPLAIN of an UPDATE / DELETE shows the plan of the rows it looks for and runs nothing (EXPLAIN ANALYZE would run it)
EXPLAIN UPDATE employee SET salary = salary + 100 WHERE department_id = 1;
EXPLAIN DELETE FROM employee WHERE hire_date < '2015-01-01';
-- the most connections the server lets in at once (default 151): a connection past it is refused with error 1040 on both ports
SET GLOBAL max_connections = 200;
-- a SELECT that runs too long is stopped with error 3024 (hint, or SET max_execution_time = ms)
SELECT /*+ MAX_EXECUTION_TIME(1000) */ COUNT(*) FROM employee a, employee b, employee c;

-- Views
SELECT * FROM v_active_dept ORDER BY id;
SELECT * FROM v_manager ORDER BY salary DESC;
SELECT * FROM v_active_proj ORDER BY priority;
UPDATE v_active_emp SET job_title='Principal Engineer' WHERE id=1;
SELECT id, first_name, job_title FROM employee WHERE id=1;
UPDATE employee SET job_title='Sr Engineer' WHERE id=1;

-- UDF
CREATE FUNCTION monthly_salary(annual_salary) RETURNS DECIMAL RETURN annual_salary / 12;
SELECT first_name, salary, monthly_salary(salary) AS monthly FROM employee ORDER BY salary DESC LIMIT 4;
DROP FUNCTION monthly_salary;

CREATE FUNCTION perf_label(score) RETURNS TEXT RETURN CONCAT('score=', score);
SELECT first_name, performance, perf_label(performance) AS label FROM employee ORDER BY performance DESC LIMIT 5;
DROP FUNCTION perf_label;

-- Information Schema
SELECT table_name, table_rows FROM information_schema.tables WHERE table_schema='company' ORDER BY table_name;
SELECT column_name, data_type, is_nullable FROM information_schema.columns WHERE table_name='employee' ORDER BY ordinal_position LIMIT 8;
SELECT constraint_name, table_name, constraint_type FROM information_schema.table_constraints WHERE table_schema='company' ORDER BY table_name, constraint_name LIMIT 10;

-- Fetch First
SELECT id, first_name, salary FROM employee ORDER BY salary DESC FETCH FIRST 3 ROWS ONLY;
SELECT id, first_name, salary FROM employee ORDER BY salary ASC FETCH NEXT 3 ROWS ONLY;

-- Join Using
CREATE TABLE tmp_dept (dept_id INT PRIMARY KEY, dept_name VARCHAR(50) NOT NULL);
CREATE TABLE tmp_emp  (emp_name VARCHAR(50) NOT NULL, dept_id INT NOT NULL);
INSERT INTO tmp_dept VALUES (1,'Engineering'),(2,'Marketing'),(3,'Finance');
INSERT INTO tmp_emp  VALUES ('Alice',1),('Bob',2),('Carol',3),('Dave',1);
SELECT dept_id, dept_name, emp_name FROM tmp_dept JOIN tmp_emp USING (dept_id) ORDER BY dept_id, emp_name;
SELECT dept_name, emp_name FROM tmp_dept NATURAL JOIN tmp_emp ORDER BY dept_name;
DROP TABLE tmp_emp;
DROP TABLE tmp_dept;

-- DCL (privileges are enforced: an account other than root may only do what its grants and active roles allow)
CREATE USER 'testuser'@'%' IDENTIFIED BY 'secure_pass_123';
GRANT SELECT, INSERT, UPDATE ON company.employee TO 'testuser'@'%' WITH GRANT OPTION;
GRANT SELECT ON company.department TO 'testuser'@'%';
SHOW GRANTS FOR 'testuser'@'%';
REVOKE UPDATE ON company.employee FROM 'testuser'@'%';
SHOW GRANTS FOR 'testuser'@'%';

-- Roles
CREATE ROLE analyst;
CREATE ROLE developer;
CREATE ROLE administrator;
SHOW ROLES;
GRANT ROLE analyst TO 'testuser'@'%';
GRANT ROLE developer TO 'testuser'@'%' WITH ADMIN OPTION;
REVOKE ROLE analyst FROM 'testuser'@'%';
DROP ROLE analyst;
DROP ROLE IF EXISTS developer;
DROP ROLE IF EXISTS administrator;
SHOW ROLES;

-- Synonyms
CREATE SYNONYM emp_list FOR employee;
CREATE OR REPLACE SYNONYM emp_list FOR employee;
SHOW SYNONYMS;
SELECT id, first_name, last_name FROM emp_list ORDER BY id LIMIT 3;
CREATE SYNONYM proj_list FOR project;
SELECT code, name, status FROM proj_list ORDER BY id LIMIT 3;
DROP SYNONYM emp_list;
DROP SYNONYM IF EXISTS proj_list;
SHOW SYNONYMS;

-- Monitoring
CHECKPOINT;
VACUUM;
VACUUM employee;
SHOW BUFFER POOL;
SHOW WAL;
SHOW LOCKS;
SHOW PROCESSLIST;
SHOW DATABASES;

-- Type Aliases
CREATE TABLE tmp_types (
    a INTEGER NOT NULL,
    b CHAR(20),
    c NUMERIC(8,2),
    d BOOL DEFAULT FALSE,
    e DECIMAL DEFAULT 0
);
INSERT INTO tmp_types VALUES (1,'hello',3.14,TRUE,99.99);
INSERT INTO tmp_types VALUES (2,'world',2.71,FALSE,0);
SELECT a, b, c, d, e FROM tmp_types ORDER BY a;
DROP TABLE tmp_types;

-- Backup / Restore
BACKUP DATABASE company INTO 'company_backup.sql';
RESTORE FROM 'company_backup.sql';

-- Cleanup
DROP USER IF EXISTS 'testuser'@'%';
DROP VIEW IF EXISTS v_active_dept;
DROP VIEW IF EXISTS v_dept_finance;
DROP VIEW IF EXISTS v_active_emp;
DROP VIEW IF EXISTS v_manager;
DROP VIEW IF EXISTS v_senior_emp;
DROP VIEW IF EXISTS v_active_proj;
DROP VIEW IF EXISTS v_high_priority;
DROP INDEX IF EXISTS idx_dept_type;
DROP INDEX IF EXISTS idx_dept_active;
DROP INDEX IF EXISTS idx_emp_dept;
DROP INDEX IF EXISTS idx_emp_type;
DROP INDEX IF EXISTS idx_emp_dept_sal;
DROP INDEX IF EXISTS idx_proj_dept;
DROP INDEX IF EXISTS idx_proj_status;
DROP INDEX IF EXISTS idx_proj_dates;
DROP INDEX IF EXISTS idx_emp_salary;
DROP INDEX IF EXISTS idx_emp_email;
DROP INDEX IF EXISTS idx_dept_code;
DROP TABLE IF EXISTS project;
DROP TABLE IF EXISTS employee;
DROP TABLE IF EXISTS department;
DROP DATABASE company;
SHOW DATABASES;
```

<br/>

## Technology Stack

| Item | Content |
|------|------|
| Language | C++, Python, Rust |
| Version | v2.3.0 |
| Index | B+Tree (single / composite / clustered) |
| Optimizer | Cost-based planner (AccessPath: SeqScan / PkPoint / PkBetween / PkRange / SecondaryPoint / SecondaryRange / **SecondaryBetween** / CompositeIndex / **CompositeIndexPrefix** / **SecondaryLikePrefix** / **IndexIntersection** · join cost estimation (NL vs Hash vs SortMerge vs IndexNL vs **ReverseIndexNL**, HASH_FACTOR=3) · System-R DP join order optimization (N≤8), Greedy fallback, cumulative cardinality carried into the 2nd+ join's algorithm choice) — the chosen AccessPath/JoinAlgo is what actually executes, not just what EXPLAIN displays · aggregates, GROUP BY, DISTINCT, ORDER BY … LIMIT and window functions over one table start from the index too (the verified candidate search UPDATE/DELETE use; a result over 1/32 of the table is scanned) · ReverseIndexNL is charged for the rows a probe of a non-unique index returns (ANALYZE distinct count, else a 16-key sample) · Hash Index equality O(1) preferred · Index Intersection (AND conditions with 2+ indexed columns → PK HashSet intersection) · uncorrelated IN/NOT IN subquery materialization (HashSet caching, O(1) lookup) · **MCV** (most-common-values, exact count for skewed equality lookups) + histogram selectivity estimation (ANALYZE TABLE, size-tiered auto-ANALYZE) · `total_rows` auto-updated on INSERT/DELETE |
| Join | Cost-based dispatch to NestedLoop / Hash / SortMerge / IndexNL / **ReverseIndexNL** per join, matching the planner's chosen `JoinAlgo` (`code/backend/core/src/engine/join.cpp`); ReverseIndexNL drives the join off whichever side of the *first* join is actually smaller, probing an index (PK/secondary/hash) on the other side instead of always scanning the FROM-clause's first table; Cross/Natural/FullOuter always force NestedLoop regardless of cost, by design; `hash_join`'s Inner/Left probe phase runs in parallel across the ThreadPool; **LATERAL JOIN** (INNER/LEFT/CROSS) re-evaluates its subquery per outer row |
| Index | B+Tree (single/composite/clustered, underflow-rebalanced on delete) · **Hash Index** (`USING HASH`, equality O(1), single column, buckets keyed by numeric value so `7` = `7.00`) · **Index Intersection** (multi-index AND → PK HashSet intersection) · index names may be reused across different tables/databases without collision |
| Transaction | **Redo-log durability** (`rusql.redo`: a COMMIT or autocommit statement appends one small, checksummed batch of row-version ops + one group-committed fsync instead of rewriting the table file; idempotent, order-independent replay that counts identical row copies so none is lost; table files are rewritten only at checkpoints, due once the log outgrows max(4 MB, ~128 B per row of the changed tables); reads, a `CALL` whose body writes only with INSERT / UPDATE / DELETE, a write to a table that has triggers or through a view, `MERGE`, a multi-table UPDATE / DELETE, and `VACUUM` / `OPTIMIZE TABLE` leave the log in place) + WAL (binary redo log) + Undo Log (in-memory + disk persistence) + **real row-level MVCC** — both tagged with a globally unique `txn_id` (shared atomic counter across sessions), so COMMIT/ROLLBACK/ABORT only remove that transaction's own records instead of clearing the whole shared file, and crash recovery groups replay by `txn_id`; WAL/Undo records are FNV-1a checksummed (corruption is detected and stops recovery cleanly instead of propagating garbage); the start-up recovery is timed and counted (`information_schema.recovery`, a line in the server log, the app's recovery card) |
| Isolation Level | READ UNCOMMITTED ~ SERIALIZABLE (4 levels), each genuinely different (not just labeled) — RU is a true dirty read, RC re-snapshots per statement, RR/Serializable freeze a snapshot at the transaction's first read, as MySQL's InnoDB does (`START TRANSACTION WITH CONSISTENT SNAPSHOT` takes it at once); a statement that is not a plain SELECT reads the tables of its subqueries as the latest commit (a locking read, as InnoDB does) |
| Concurrency | **Row-level concurrent writes** — two sessions can INSERT/UPDATE/DELETE different rows of the *same* table at the same time, not just different tables. **Real blocking-wait locks** (`SELECT FOR UPDATE`/`FOR SHARE`, shared·exclusive, `SET @lock_wait_timeout`, MySQL-compatible ERROR 1205) that genuinely wait and wake on release, plus full deadlock detection (cycle check on every acquire). **Gap Lock** (InnoDB-style — REPEATABLE READ/SERIALIZABLE range reads/writes block a concurrent INSERT into the same PK range, preventing phantoms). **SSI predicate lock** (non-blocking, PostgreSQL-SIREAD-style — an unlocked plain SELECT under SERIALIZABLE fails its own COMMIT if a phantom lands in its scanned range, now including aggregate queries, composite/no-PK tables, and JOINed tables). WHERE filter / GROUP BY bucketing+aggregation / ORDER BY sort / plain-aggregate collection genuinely run in parallel across a process-wide `ThreadPool` (adaptive threshold `10000/thread_count`, `RUSTDB_PARALLEL` env var / `SET @rusql_parallel = 1/0` session variable to toggle) |
| Cache | Buffer Pool (LRU O(1) hit, tick-based, 64 pages × 16KB) · Query Result Cache (LRU 512, O(k) table invalidation via `table_to_keys` reverse index) |
| Storage | Binary .rdb + LZ4 compression; global files separated into `data/_system/` subfolder (_users.json·_grants.json·_roles.json·_synonyms.json, etc.); per-connection independent directories (`data/local/`, `data/data_N/`) — UI·CLI·server share `code/data/`; indexes are in-memory and rebuilt from the table rows at every startup (no index files) |
| Multi-DB | CREATE / DROP / USE / SHOW DATABASES, auto table qualification, isolation |
| User Management | CREATE / ALTER / RENAME / DROP USER, SET PASSWORD, GRANT / REVOKE (global, database, table and column level, WITH GRANT OPTION), SHOW GRANTS (MySQL's wording), roles that hold roles (SET ROLE, SET DEFAULT ROLE, CURRENT_ROLE()), SYNONYM, persistence. **Privileges are enforced (R78)**: every statement of an account other than `root` is checked before it runs — reads, writes, DDL, user management, GRANT, CALL, SHOW, USE — and refused with MySQL's own error numbers (1142 / 1143 / 1044 / 1045 / 1227 / 1370 / 1396 / 1410 / 3523 / 3530 / 4027); `SHOW TABLES`, `SHOW DATABASES`, `SHOW PROCESSLIST` and `information_schema` show only what the account may see. 300 statements of `corpus/privileges.sql` run on RuSQL and MySQL 8.4.9: 0 differences; a login that names a database is refused without access to it (1044, an unknown name 1049), a column privilege shows that column alone in `DESCRIBE` / `SHOW COLUMNS` / `information_schema.columns`, and `DROP INDEX name` without `ON` needs `INDEX` on the table that has the index |
| UI | Tauri + React + Monaco Editor (home screen: quick action buttons (New Connection, Open Terminal, Visit GitHub and View Topology, which replaces the whole window with an animated cylinder picture of every saved connection, database and table)·RDBMS intro·connection card grid·connection search·favorites (★) and recent connections·bottom status bar·activity bar, multi-tab, tab right-click menu, tab pinning, split editor, MySQL-style editor toolbar, panel toggle buttons, Canvas-based auto column width, connection sidebar drag-resize, schema-aware autocomplete, ERD relationship editor (foreign keys with a DDL preview; drag a column onto another to connect them), EXPLAIN plan diagram (boxes and arrows, the slowest step marked) and EXPLAIN ANALYZE step bars (a waterfall of the time of each step), index advice under the plan (`SUGGEST INDEX`: which index would let the statement stop scanning, why, how many rows it would read; a SELECT can be tried — the index is built under a temporary name, the plan is timed before and after, and the index is dropped again), result export as JSON and a result chart (bar / line / pie), Compare Schema (two databases: what differs and the migration SQL), statement Journey (TRACE replayed step by step), B+Tree page (a short animation that plays by itself: keys go in, a full node splits, the tree grows a level, then a lookup walks down), MVCC page (a short story that plays by itself: an UPDATE adds a version, each session sees a different one, VACUUM removes the old one; the engine's real versions are in `information_schema.row_versions`), the MySQL compatibility page (a ring gauge, counting numbers, growing bars), Server Manager — benchmark result UI·real-time session / transaction / lock panel (KILL buttons, the transaction that blocks the others, slow and idle-in-transaction sessions marked, slow query log switch and list)·crash-recovery card (how long the start took and what the recovery replayed)·**Metrics panel** (trend charts of statements per second, sessions, row-lock waits, redo log size and buffer pool, drawn from `SHOW GLOBAL STATUS` once a second)·AI MCP auto-connect, MySQL Compat page — corpus-by-corpus match rate against a real MySQL; its activity-bar icon has been hidden since 2026-11-02, the page and the scoreboard that feeds it are kept) |
| TCP Server | Native protocol (127.0.0.1:7878, `mysql_native_password`-style challenge-response auth — plaintext password never sent over the wire) + MySQL wire protocol (127.0.0.1:3306 by default, same challenge-response auth, fully compatible with DBeaver·mysql CLI·mysql-connector-python) — `--mysql-port` / `--mysql-bind` / `--no-mysql` / `--buffer-pool-size` options; connection-pool driver support (`COM_CHANGE_USER` / `COM_RESET_CONNECTION`, e.g. HikariCP); a real `mysqldump` file loads through the `mysql` client (executable `/*!40101 … */` comments, `SET` lists and server variables, `FOREIGN_KEY_CHECKS`, table/column options, `DEFINER=` attributes), and a real `mysqldump` of RuSQL loads into MySQL (`--all-databases`, `--single-transaction`, `--routines --triggers` …; `SHOW CREATE PROCEDURE / FUNCTION / TRIGGER / DATABASE`, `SHOW TRIGGERS` and `SHOW PROCEDURE / FUNCTION STATUS` work on both protocols; a routine or a view keeps who made it and when (a view also its `ALGORITHM` and `SQL SECURITY`; a table's `CREATE_TIME` moves when `ALTER` / `CREATE | DROP INDEX` / `OPTIMIZE` make it again), and only an account that may run, change or make a routine sees it; the empty system schema `mysql` is listed to MySQL clients only) |
| AI Integration | **AI MCP** (Python / FastMCP, stdio JSON-RPC) — Claude Desktop queries and drives RuSQL directly via the **AI MCP tools** (and 2 resources, 3 prompts): SQL execution (`execute_sql`, refuses DROP/TRUNCATE/WHERE-less UPDATE·DELETE unless confirmed via `confirm_dangerous_sql`; `run_script` runs several statements in one transaction and previews what they would do before `commit=True` saves them) · introspection (`list_databases` · `list_tables` · `get_table_schema` · `explain_query` · `trace_query` (the stages a statement goes through with their time; a write runs inside a transaction that is rolled back) · `suggest_indexes` (asks the engine's own `SUGGEST INDEX` — the answer the desktop client shows under a plan — which reads a statement, the columns, the indexes and the distinct-value counts and proposes `CREATE INDEX` statements with the reason and the rows it would read; it also reads subqueries, CTEs and `OR` (a `UNION` rewrite where one index is not enough); it creates nothing, unless `verify=true`, which builds each proposal under a temporary name, measures `EXPLAIN ANALYZE` before and after and drops it again; an UPDATE or DELETE is tried by `EXPLAIN` estimate and never run) · `get_indexes` · `get_table_stats` (rows, distinct values, NULLs, quartiles, indexes of a table) · `get_fk_graph` (foreign keys as edges with their rules, and the JOIN chain between two tables) · `sample_data`) · server monitoring (`health_report`: one-call summary with findings; `list_locks`: open transactions, row locks, who blocks whom, deadlocks) · slow queries and sessions (`slow_queries`: the engine's slow query log grouped by statement, with how to turn it on; `kill_session`: describes a session and refuses until `confirmed=True`) · data in and out (`import_csv`: a UTF-8 CSV file of this computer into a table, a preview first, one transaction; `export_csv`; `diff_schema`: how two databases differ) · saved-connections management (`list_connections` · `add_connection` · `update_connection` · `delete_connection`, shared with the UI via `code/data/connections.json`) · real query-editor UI control (`write_to_editor` · `new_editor_tab` · `close_editor_tab` · `switch_editor_tab` · `list_editor_tabs` · `get_editor_tab_content` · `execute_in_editor`, via a `code/data/ui_commands.json` command queue + Tauri event bridge) · app/session control (`list_app_instances` · `launch_app` · `login` · `start_server` · `stop_server` · `get_server_status`, with multi-window targeting via an `instance` parameter and a `code/data/app_instances.json` heartbeat registry), SELECT results as structured JSON array, `alwaysAllow` auto-configured for non-destructive tools only (no permission popups; destructive/re-confirmable tools still prompt), no API key required, auto-connect Claude Desktop from UI (supports both standard install and Windows Store version). **Natural language → SQL is Claude's job through these tools — RuSQL deliberately ships no private NL→SQL model** (a small fine-tuned model would duplicate MCP and be less capable than Claude; decided 2026-10-01, see `docs/mds/AI.md`) |

<br/>

## Project structure
```
code/
├── CMakeLists.txt   thin shell, just add_subdirectory(backend)
├── build/           CMake build output (generated, not checked in)
├── backend/         C++ engine (CMake)
│   ├── core/        DB engine library (engine_core)
│   ├── server/      TCP server (engine_server) — native protocol + MySQL wire protocol
│   ├── cli/         terminal REPL (engine_cli, direct stdin execution)
│   ├── client/      TCP client CLI (engine_client, -u/-p/-h/-P options)
│   ├── third_party/ vendored deps (nlohmann json, lz4, catch2, sha1, picosha2)
│   └── tests/       Catch2 unit tests (engine_tests)
├── frontend/        Tauri + React UI — connects to engine_server over TCP (does not embed the engine)
├── mcp/             MCP server (Python / FastMCP) — Claude Desktop stdio integration, AI MCP tools (incl. real query-editor UI control, dangerous-SQL guard, multi-window targeting, app launch/login/server control)
└── test/
    ├── test_full.sql              full feature verification SQL (DDL/DML/transactions/histograms, etc.)
    ├── test_full-ver2.sql         second stress-test SQL (fresh retail schema, mixed authoring styles)
    ├── crash/
    │   ├── fuzz_crash.py          kill -9 consistency fuzzer (random autocommit/explicit DML vs an acknowledged-state oracle)
    │   ├── fuzz_crash_fk.py       the same for a parent and a child table with a foreign key (RESTRICT / CASCADE / SET NULL)
    │   ├── fuzz_crash_selfref.py  the same for a table whose foreign key points at itself (row-by-row RESTRICT / CASCADE / SET NULL)
    │   ├── fuzz_crash_chain.py    the same for a chain of three tables a <- b <- c (the cascade goes down the chain, a RESTRICT below refuses the statement whole)
    │   ├── fuzz_crash_multifk.py  the same for a column that is in two foreign keys (a value has to be in both parents; each key acts on its own; REPLACE)
    │   ├── fuzz_kill.py           the SQL statement KILL (QUERY / <id>) shot at random sessions while four clients write, with exact oracles (a stopped statement changes nothing, a killed session leaves no
    │   │                          transaction and no lock, no dead session stays listed, index = table); odd seeds also kill -9 the server
    │   └── fuzz_concurrent.py     same with 4 concurrent clients (explicit transactions must be all-or-nothing)
    ├── demo/
    │   ├── seed.py                builds the demo database (5,000 customers + 100,000 orders in ~1 s) for a live walkthrough
    │   └── DEMO.md                one-page walkthrough: big-data queries, index plan change, crash recovery (measured numbers + pitfalls)
    ├── mcp/
    │   ├── test_suggest_indexes.py   suggest_indexes against a fake engine: the engine's SUGGEST INDEX answer, the plan, the trial of the suggestions (an UPDATE / DELETE is planned, never run)
    │   ├── test_monitoring_tools.py  list_locks, health_report, get_table_stats, get_fk_graph, trace_query
    │   ├── test_r70_tools.py         slow_queries, kill_session, import_csv / export_csv, diff_schema, the resources and the prompts
    │   └── live_check.py             the same tools and max_connections against a real engine_server (starts it on free ports, ends it again)
    ├── frontend/
    │   ├── test_libs.mjs             the DOM-free libs of the app (plan diagram, index advice, schema diff, chart, sessions, ecosystem layout) and that the AI MCP panel lists exactly the tools of mcp_server.py
    │   └── cdp/                      screen tests: starts the app and goes through 14 screen scenarios (home, SQL editor, plan diagram, ERD, Server Manager, Compare Schema, Ecosystem, ...) over the DevTools Protocol (py -3 code/test/frontend/cdp/test_screens.py); stress_ecosystem.py draws dozens of fake connections and thousands of tables and measures it
    ├── diff/
    │   ├── diff_builds.py         runs one random SELECT corpus on two engine_server builds and compares the output (for changes that must not alter a result)
    │   ├── verify_orderby_distinct.py  checks ORDER BY / DISTINCT of one build on that corpus (tables sharing column names, columns spelled `t.id`) against the same statements without them
    │   ├── verify_aggregates.py   recomputes every group of aggregates over `table.column` arguments (all join types, shared column names, HAVING) from the un-aggregated rows
    │   ├── verify_agg_expressions.py  the same for aggregates inside select-list expressions / functions / CASE (`MAX(x) - MIN(x)`, `ROUND(AVG(x), 1)`)
    │   ├── verify_null_expressions.py arithmetic / comparisons / scalar functions over NULLs and joins: SELECT, WHERE and UPDATE checked against values computed from the plain columns
    │   ├── verify_writes.py      INSERT / REPLACE / ON DUPLICATE KEY UPDATE / UPDATE / DELETE / multi-table / MERGE against a model: constraints, types, foreign keys, a failed statement changes nothing
    │   └── verify_joins.py       joins against a model: self-joins and aliases (AS), every join type, comma / NATURAL / USING, derived tables, `*` and `t.*`, NULL padding
    └── perf/
        ├── bench.py               RuSQL performance measurement (single-row·Bulk INSERT/DELETE TPS, B+Tree index TPS, transaction TPS — AutoCommit vs BEGIN/COMMIT, parallel query)
        ├── bench_mysql.py         the same 4 workloads on MySQL (reference run; result_mysql.json)
        ├── bench_query.py         scans / aggregates / GROUP BY / DISTINCT / ORDER BY / joins on 50,000 rows, median ms (compares two builds; result_query.json)
        ├── graph.py               presentation benchmark result visualization (light mode, result.json → PNG)
        ├── speedup_chart.py       speed-up ratios of the performance rounds (before ÷ after on the same machine/state, log scale → speedup_chart.png)
        ├── requirements.txt       Python dependency packages
        └── README.txt             execution guide
```

Build/run command reference: `docs/mds/instructions.md` (repo root, sibling of `code/`). One-page project summary for presentations (Korean): `docs/mds/SUMMARY.md`. Every supported SQL statement, one line each (Korean): `docs/mds/SQL.md`.

Archived material kept for the record (experiments in `archive/AI/`, first-semester documents `archive/docs/`, an old chart script `archive/code/test/perf/chart.py`): `archive/` — see `archive/README.md`. The first-semester Rust original is on the `legacy` git branch.

<br/>

## Architecture
```
┌──────────────────────────────────────────┐
│            engine_core (C++)             │
│                                          │
│  Lexer → Parser → AST                    │
│              ↓                           │
│        Query Planner (cost-based)         │
│   AccessPath / JoinAlgo / Cost Est.      │
│              ↓                           │
│          Executor                        │
│  ┌───────────────────────────────┐       │
│  │ DDL: CREATE/DROP/ALTER/TRUNC  │       │
│  │ DML: INSERT/SELECT/UPDATE/DEL │       │
│  │ INSERT ... SELECT             │       │
│  │ NestedLoop/Hash/SortMerge Join│       │
│  │ Table aliases                 │       │
│  │ WHERE / SUBQUERY / EXISTS     │       │
│  │ IN (literal/subquery) / NOT IN│       │
│  │ NOT conditions / arithmetic   │       │
│  │ FROM subquery                 │       │
│  │ UNION / UNION ALL             │       │
│  │ CTE (WITH ... AS)             │       │
│  │ ORDER BY / GROUP BY / HAVING  │       │
│  │ LIMIT / OFFSET                │       │
│  │ CASE WHEN / DISTINCT          │       │
│  │ Scalar / Date / NULL functions│       │
│  │ Aggregate (COUNT/SUM/AVG/...) │       │
│  │ INDEX (single/composite/clust)│       │
│  │ EXPLAIN (cost-based plan)     │       │
│  │ VIEW / Constraints (PK/FK/CK) │       │
│  │ FK SET DEFAULT / NO ACTION    │       │
│  │ CREATE/DROP USER              │       │
│  │ GRANT / REVOKE / SHOW GRANTS  │       │
│  │ CREATE/DROP ROLE, GRANT ROLE  │       │
│  │ CREATE/DROP/SHOW SYNONYM      │       │
│  │ FETCH FIRST n ROWS ONLY       │       │
│  │ JOIN ... USING (col, ...)     │       │
│  │ LATERAL JOIN (INNER/LEFT/CROSS│       │
│  │ TABLE PARTITIONING (RANGE/    │       │
│  │   LIST/HASH), ADD/DROP PART.  │       │
│  │ BEGIN / COMMIT / ROLLBACK     │       │
│  │ SAVEPOINT / ROLLBACK TO sp    │       │
│  │ 4-level isolation (genuinely  │       │
│  │   distinct, not just labeled) │       │
│  │ Real row-level MVCC (version  │       │
│  │   chains, GC-horizon VACUUM)  │       │
│  │ Row-level Locking (FOR UPDATE)│       │
│  │   — real blocking wait +      │       │
│  │   deadlock detection          │       │
│  │ Gap Lock (phantom prevention) │       │
│  │ SSI predicate lock (non-      │       │
│  │   blocking, SIREAD-style)     │       │
│  │ Checkpoint / WAL Recovery     │       │
│  └───────────────────────────────┘       │
│          ↓                               │
│  B+Tree index (single/composite/clustered,│
│    underflow-rebalanced on delete)        │
│  Incremental secondary/hash/composite/PK  │
│    index maintenance (O(1)/row, no full-  │
│    table rebuild — INSERT/UPDATE/DELETE/  │
│    MERGE/ON DUPLICATE KEY UPDATE all)     │
│  WAL binary redo log + Checkpoint         │
│  Undo Log disk persistence (_undo.log)    │
│  WAL/Undo record checksums (FNV-1a)       │
│  Buffer Pool (LRU 64p 16KB, SELECT        │
│    bypasses via direct s.tables read)     │
│  Real MVCC (_xmin/_xmax version chains,   │
│    not just logical-delete stamps)        │
│  Binary .rdb + LZ4 compressed storage     │
│  Index metadata persistence (indexes.json)│
│  Indexes rebuilt from rows at startup     │
│  View persistence (views.json)            │
│  User/permission persistence (_users.json)│
│  Role persistence (_roles/_role_grants)   │
│  Synonym persistence (_synonyms.json)     │
│                                          │
└──────────────────────────────────────────┘
        ↓              ↓
  engine_cli      engine_server
  (terminal REPL) (Native :7878 + MySQL :3306)
                      ↓
               engine_client
               (TCP client CLI, -u/-p/-h/-P)
        ↓
  frontend/        mcp/
  (Tauri + React,  (MCP server, Python,
   TCP client of    connects to
   engine_server)   engine_server)
```

<br/>

## License

RuSQL is released under the [MIT License](LICENSE). The third-party libraries vendored in `code/backend/third_party/` keep their own licenses (see [NOTICE.md](code/backend/third_party/NOTICE.md)).

<br/>

## Link
[B+ Tree Structure](https://chanho0912.tistory.com/109)

[B+ Tree Study](https://velog.io/@emplam27/%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0-%EA%B7%B8%EB%A6%BC%EC%9C%BC%EB%A1%9C-%EC%95%8C%EC%95%84%EB%B3%B4%EB%8A%94-B-Plus-Tree)

[Transaction Study](https://leeeeeyeon-dev.tistory.com/121)
