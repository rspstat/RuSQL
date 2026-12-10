<div align="center">

<img src="assets/icon-no-text.png" alt="RuSQL logo" width="120">

# RuSQL

**A relational database engine built from scratch in C++,<br>with a desktop client and AI integration through MCP.**

[![Release](https://img.shields.io/github/v/release/rspstat/RuSQL?style=flat-square&color=0891b2)](https://github.com/rspstat/RuSQL/releases/latest)
[![License](https://img.shields.io/github/license/rspstat/RuSQL?style=flat-square&color=2563eb)](LICENSE)
![C++](https://img.shields.io/badge/C%2B%2B-4f46e5?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-7c3aed?style=flat-square)

[Download](#download) &nbsp;&middot;&nbsp;
[Quick Start](#quick-start) &nbsp;&middot;&nbsp;
[Features](#features) &nbsp;&middot;&nbsp;
[AI Integration](#ai-integration-mcp) &nbsp;&middot;&nbsp;
[Architecture](#architecture) &nbsp;&middot;&nbsp;
[Build](#build-from-source)

</div>

---

## Overview

RuSQL is a complete database system: its own parser, cost-based optimizer, storage engine and transaction manager. It speaks the MySQL wire protocol, so existing tools and drivers can connect to it, and it ships with a desktop app that shows what the engine is doing inside, from query plans to B+Tree splits and MVCC row versions.

| | |
|:--|:--|
| **MySQL comparison** | 7,740 statements across 80 test corpora run against MySQL 8.4.9 with 0 differences (snapshot of 2026-11-21) |
| **Engine tests** | 1,065 test cases, more than 1.5 million assertions |
| **Connectivity** | Native TCP protocol and MySQL wire protocol |
| **AI integration** | 37 MCP tools for Claude Desktop, no API key required |

## Download

Installers are available on the [**Releases page**](https://github.com/rspstat/RuSQL/releases/latest). Each one includes the engine, the desktop app, the MCP server and its Python runtime.

| Platform | File |
|:--|:--|
| Windows (x64) | `RuSQL_<version>_x64-setup.exe` |
| macOS 13.3 or newer, Apple Silicon | `RuSQL_<version>_aarch64.dmg` |
| macOS 13.3 or newer, Intel | `RuSQL_<version>_x64.dmg` |

**Windows.** Run the setup file. The installer is not code-signed, so SmartScreen may show a warning: choose **More info**, then **Run anyway**.

**macOS.** Open the `.dmg`, drag RuSQL into **Applications** and start it from there. The app is signed ad hoc, not with an Apple Developer ID, so macOS blocks the first launch.

<details>
<summary>Allowing the first launch on macOS</summary>

<br>

Open **System Settings > Privacy & Security** and press **Open Anyway** under the message about RuSQL, or run this once:

```bash
xattr -dr com.apple.quarantine /Applications/RuSQL.app
```

Do not run the app from the `.dmg` or the Downloads folder. macOS would run a temporary copy, and the MCP setup buttons will not work from there.

</details>

## Quick Start

**1. Log in.** Start RuSQL, open the **RuSQL Local** connection and sign in with `root` / `root`.

**2. Run a query.**

```sql
CREATE DATABASE shop;
USE shop;

CREATE TABLE orders (
    id       INT PRIMARY KEY AUTO_INCREMENT,
    customer VARCHAR(50)   NOT NULL,
    total    DECIMAL(10,2) NOT NULL
);

INSERT INTO orders (customer, total) VALUES
    ('Alice', 120.00),
    ('Bob',    80.50),
    ('Alice',  42.00);

SELECT customer,
       SUM(total)                             AS spent,
       RANK() OVER (ORDER BY SUM(total) DESC) AS ranking
FROM orders
GROUP BY customer
ORDER BY ranking;

EXPLAIN ANALYZE SELECT * FROM orders WHERE id = 1;
```

**3. Connect your own tools (optional).** Start the server from the app's **Server Manager**, then connect with the `mysql` client, DBeaver or a MySQL driver. The app opens the MySQL port on `13306` by default.

```bash
mysql -h 127.0.0.1 -P 13306 -u root -p --ssl-mode=DISABLED
```

## Features

### Query engine

- **Cost-based optimizer** with histogram and most-common-value statistics, index intersection, and dynamic-programming join ordering for up to 8 tables
- **Five join algorithms**: nested loop, hash, sort-merge, index nested loop and reverse index nested loop
- **Indexes**: B+Tree (single, composite, clustered) and hash indexes
- **Parallel execution** for scans, grouping and sorting, plus a query result cache
- **Inspection tools**: `EXPLAIN ANALYZE`, `TRACE`, `SUGGEST INDEX` and a slow query log

### Transactions and concurrency

- **Row-level MVCC** with version chains and `VACUUM`
- **Four isolation levels**, from `READ UNCOMMITTED` to `SERIALIZABLE`, each with distinct behavior
- **Row locks** that wait and detect deadlocks, gap locks, and predicate locks against phantom reads
- **Durability** through a checksummed redo log with group commit, write-ahead and undo logs, and crash recovery

### SQL

- Joins (including `LATERAL`), correlated subqueries, recursive CTEs, window functions and set operations
- `MERGE`, `INSERT ... ON DUPLICATE KEY UPDATE`, `RETURNING` and multi-table `UPDATE` / `DELETE`
- Views, stored procedures, triggers, user-defined functions and table partitioning
- JSON documents, composite keys, foreign key actions and `CHECK` constraints
- Users, roles and privileges enforced down to the column level

The full list of supported statements, types and functions is in [docs/mds/SQL.md](docs/mds/SQL.md) (Korean).

### Server

- MySQL wire protocol with prepared statements and connection pool support
- `mysqldump` works in both directions: MySQL dumps load into RuSQL, and RuSQL dumps load into MySQL
- Live view of sessions, transactions and locks through `information_schema`, `SHOW STATUS` and `KILL`

### Desktop app

Built with Tauri, React and the Monaco editor.

| Area | What it does |
|:--|:--|
| **SQL editor** | Multiple tabs, split view, schema-aware autocomplete, JSON / CSV export and result charts |
| **Query analysis** | Plan diagrams, step timing, index advice and a step-by-step replay of a statement |
| **Schema design** | ERD relationship editor and schema comparison with migration SQL |
| **Server Manager** | Sessions, locks, slow queries, crash recovery report and live metrics |
| **Visual explainers** | Animated views of B+Tree splits and MVCC row versions |

## AI Integration (MCP)

RuSQL includes an MCP server that lets Claude Desktop query and operate the database. Open the **MCP Agent** panel in Server Manager and use **one** of these:

- **Add to Claude Desktop (extension)**: creates `RuSQL.mcpb`. Open it with Claude Desktop and press **Install**.
- **Auto-connect Claude Desktop (config file)**: writes the server into `claude_desktop_config.json`. Quit and restart Claude Desktop afterwards.

Then ask in plain language, for example:

```text
How is the server doing right now?
Which index would speed up this query?
Which session is blocking the others?
```

Statements such as `DROP`, `TRUNCATE`, or `UPDATE` / `DELETE` without `WHERE` are refused until you confirm them.

<details>
<summary>All 37 tools</summary>

<br>

| Group | Tools |
|:--|:--|
| Execute | `execute_sql` `confirm_dangerous_sql` `run_script` |
| Explore | `list_databases` `list_tables` `get_table_schema` `get_indexes` `get_table_stats` `get_fk_graph` `sample_data` |
| Analyze | `explain_query` `trace_query` `suggest_indexes` |
| Monitor | `health_report` `list_locks` `slow_queries` `kill_session` |
| Data | `import_csv` `export_csv` `diff_schema` |
| Connections | `list_connections` `add_connection` `update_connection` `delete_connection` |
| Editor | `write_to_editor` `new_editor_tab` `close_editor_tab` `switch_editor_tab` `list_editor_tabs` `get_editor_tab_content` `execute_in_editor` |
| App and server | `list_app_instances` `launch_app` `login` `start_server` `stop_server` `get_server_status` |

</details>

## Architecture

```mermaid
flowchart TB
    Claude["Claude Desktop"] -->|stdio| MCP["MCP server<br>Python"]
    App["Desktop app<br>Tauri + React"] -->|native protocol| Server
    MCP -->|native protocol| Server
    Client["engine_client"] -->|native protocol| Server
    Tools["MySQL tools and drivers"] -->|MySQL protocol| Server

    Server["engine_server"] --> Parser
    REPL["engine_cli"] --> Parser

    subgraph Core["engine_core (C++)"]
        direction TB
        Parser["Lexer and parser"] --> Planner["Cost-based planner"]
        Planner --> Executor["Executor"]
        Executor --> Txn["Transactions<br>MVCC, locks, redo log"]
        Executor --> Storage["Storage<br>indexes, buffer pool, LZ4 files"]
    end

    classDef default fill:transparent
    style Core fill:transparent
```

```text
code/
├── backend/
│   ├── core/       database engine library
│   ├── server/     TCP server (native and MySQL protocols)
│   ├── cli/        terminal REPL
│   ├── client/     TCP client
│   └── tests/      Catch2 test suite
├── frontend/       Tauri + React desktop app
├── mcp/            MCP server (Python, FastMCP)
└── test/           SQL scripts, crash fuzzers, comparison and benchmark tools
```

## Build from Source

**Requirements:** CMake 3.20+ and a C++ compiler (Visual Studio 2022 on Windows, Xcode command line tools on macOS). The desktop app also needs Node.js and Rust.

```bash
git clone https://github.com/rspstat/RuSQL.git
cd RuSQL
```

**Windows**

```bash
cmake -S code -B code/build
cmake --build code/build --config Release

code/build/backend/cli/Release/engine_cli.exe         # REPL
code/build/backend/server/Release/engine_server.exe   # server: native 7878, MySQL 3306
```

**macOS and Linux (engine)**

```bash
cmake -S code -B code/build -DCMAKE_BUILD_TYPE=Release
cmake --build code/build --parallel

code/build/backend/cli/engine_cli
code/build/backend/server/engine_server
```

**Desktop app**

```bash
cd code/frontend
npm install
npm run tauri dev      # run in development mode
npm run tauri build    # create an installer (build the Release engine first)
```

<details>
<summary>Server options and client</summary>

<br>

| Option | Description |
|:--|:--|
| `--port <n>` | Native protocol port (default 7878) |
| `--mysql-port <n>` | MySQL protocol port (default 3306) |
| `--mysql-bind <address>` | MySQL listen address (default 127.0.0.1) |
| `--no-mysql` | Disable the MySQL protocol |
| `--buffer-pool-size <pages>` | Buffer pool size (default 64 pages) |
| `--data-dir <path>` | Data directory |

```bash
code/build/backend/client/Release/engine_client.exe -u root -p root -h 127.0.0.1 -P 7878
```

</details>

## Testing

```bash
# Engine test suite
ctest --test-dir code/build/backend -C Release

# End-to-end SQL script, run from the repository root (creates and drops a database named "company")
code/build/backend/cli/Release/engine_cli.exe < code/test/test_full.sql
```

Beyond unit tests, the project is verified by:

- **Comparison with MySQL**: the same statements run on both and the results are compared
- **Crash fuzzing**: the server is killed during writes, and the recovered data is checked
- **Differential testing**: random queries run on the previous and new builds, and the output must match

## Limitations

- No TLS, replication or full-text indexes
- MySQL clients must use `mysql_native_password`; `caching_sha2_password` is not supported
- Table data is loaded into memory, and indexes are rebuilt at startup
- The macOS builds pass automated checks, but the app has not been tested by hand on a Mac
- The default account is `root` / `root`. Change its password before storing anything that matters

## Documentation

| Document | Contents |
|:--|:--|
| [SQL reference](docs/mds/SQL.md) | Every supported statement, one line each |
| [Build, run and test](docs/mds/instructions.md) | Full command reference |
| [AI integration](docs/mds/AI.md) | MCP tools and setup |
| [Project summary](docs/mds/SUMMARY.md) | Design work, performance and verification |

These documents are written in Korean. The first prototype of RuSQL, written in Rust, is preserved on the [`legacy` branch](https://github.com/rspstat/RuSQL/tree/legacy).

<details>
<summary>Study references (Korean)</summary>

<br>

- [B+Tree structure](https://chanho0912.tistory.com/109)
- [B+Tree illustrated](https://velog.io/@emplam27/%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0-%EA%B7%B8%EB%A6%BC%EC%9C%BC%EB%A1%9C-%EC%95%8C%EC%95%84%EB%B3%B4%EB%8A%94-B-Plus-Tree)
- [Transactions](https://leeeeeyeon-dev.tistory.com/121)

</details>

## License

RuSQL is released under the [MIT License](LICENSE). Vendored third-party libraries keep their own licenses; see [NOTICE.md](code/backend/third_party/NOTICE.md).
