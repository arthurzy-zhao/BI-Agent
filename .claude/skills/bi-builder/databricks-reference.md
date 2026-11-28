# Databricks Reference for bi-builder

Read by the orchestrator, `bi-design`, `bi-build` and `bi-qa`. It holds the command matrix, the SQL guard, the preflight, and three minimal templates. Nothing here is a credential, host, warehouse id or user name: use placeholders and read real values from `.claude/agent-builder.config.json` (block `databricks`).

Verified against Databricks CLI v1.28.0. Roles must re-verify every subcommand and flag they rely on with `databricks <cmd> --help`, and record `databricks --version` in the manifest (`databricks.cli_version`). Do not rely on memory. Every command takes `--profile <p>` (the configured profile). Never use `--debug` (it can print tokens), never pass `--sensitive`.

## 1. Command matrix

### READ-ONLY (any role that has Bash: bi-build, bi-qa, orchestrator)
| Purpose | Command |
|---|---|
| CLI version | `databricks --version` |
| Help | `databricks <cmd> --help` |
| Profiles | `databricks auth profiles` |
| Auth check | `databricks auth describe --profile <p>` (never `--sensitive`) |
| Current user | `databricks current-user me --profile <p>` |
| Warehouses | `databricks warehouses list --profile <p>`; `databricks warehouses get <id> --profile <p>` |
| Catalog metadata | `databricks catalogs list`, `schemas list <catalog>`, `tables list <catalog> <schema>`, `tables get <c.s.t> --include-delta-metadata` |
| Workspace | `databricks workspace list <path>`, `workspace get-status <path>`, `workspace export <path> --file <mktemp file> --format SOURCE` (export only into a `mktemp` location) |
| Dashboards | `databricks lakeview list`, `databricks lakeview get <dashboard_id>` |
| Jobs | `databricks jobs get <job_id>`, `jobs get-run <run_id>`, `jobs get-run-output <run_id>`, `jobs export-run <run_id> --views-to-export CODE` |
| Bundle | `databricks bundle validate -t <target> --profile <p> --var ... --output json`, `databricks bundle summary -t <target> --profile <p> --var ... --output json` |
| SQL (guarded only) | `databricks api post /api/2.0/sql/statements --json @<mktemp file> --profile <p>` then `databricks api get /api/2.0/sql/statements/<statement_id> --profile <p>` |
| Query history | `databricks query-history list --profile <p>` (verify flags with `--help` first) |

`bundle summary` and `bundle validate` need the same `--var warehouse_id=... --var catalog=... --var schema=...` as the deploy.

### MUTATING (orchestrator only, each after its own explicit user confirmation)
- `bundle deploy`, `bundle run`, `bundle destroy` (each with `--profile <p>` and the three `--var` values)
- `workspace import`, `workspace mkdirs`, `workspace delete`
- `lakeview create`, `update`, `publish`, `unpublish`, `trash`
- `jobs create`, `reset`, `update`, `run-now`, `submit`, `delete`, `cancel-run`
- `warehouses start`, `stop`, `edit`, `create`, `delete`
- `permissions set`, `permissions update`
- `databricks api` with any method or path other than the two guarded SQL endpoints above

Subagents never run any of these. Bash-capable subagents must refuse a request to do so and report it.

### NEVER, by anyone
`auth login`, `auth token`, `auth logout`, `auth switch`, `configure`, any write to `~/.databrickscfg`, reading or printing tokens. If the profile is invalid, the user runs `databricks auth login --host <host> --profile <p>` themselves.

### Confirmation text for mutating commands
Show: the exact command (with `--var` values, target and profile name), the workspace path or object it touches, and what will change (create, overwrite, start compute, publish, delete). Wait for an explicit yes per command. One confirmation never covers a second command.

## 2. SQL guard (all SQL run through the Statement Execution API)

A statement may be sent only if all of these hold. Check in code with `python3 -I`, not by eye.

1. It matches `^\s*(SELECT|WITH|EXPLAIN|DESCRIBE|SHOW)\b` (case-insensitive).
2. It is a single statement: no `;` except one trailing.
3. It contains no `--` or `/*` comment markers.
4. It contains none of these whole-word tokens (case-insensitive): INSERT, UPDATE, DELETE, MERGE, CREATE, DROP, ALTER, TRUNCATE, GRANT, REVOKE, COPY, OPTIMIZE, VACUUM, REFRESH, CALL, SET. A false positive (for example a column named `set`) means rewriting the query, not bypassing the guard.
5. The request body sets `row_limit` between 1 and config `databricks.sql_row_limit` inclusive (default 1000; the code rejects anything above it), `wait_timeout` = config `databricks.sql_wait_timeout` (default `"30s"`), `on_wait_timeout` = `"CANCEL"`, `disposition` = `"INLINE"`, and an explicit `warehouse_id` from config.
6. Optional `catalog` and `schema` body fields (statement context, used to EXPLAIN or run dashboard dataset SQL whose table names are unqualified) must each match `^[A-Za-z0-9_]+$`.

Reference implementation (copy into a mktemp script, run with `python3 -I`):

```python
import re, sys, json

BAD = r"\b(INSERT|UPDATE|DELETE|MERGE|CREATE|DROP|ALTER|TRUNCATE|GRANT|REVOKE|COPY|OPTIMIZE|VACUUM|REFRESH|CALL|SET)\b"

def guard(statement: str) -> str:
    s = statement.strip()
    if not re.match(r"^\s*(SELECT|WITH|EXPLAIN|DESCRIBE|SHOW)\b", s, re.I):
        raise ValueError("statement must start with SELECT/WITH/EXPLAIN/DESCRIBE/SHOW")
    body = s[:-1] if s.endswith(";") else s
    if ";" in body:
        raise ValueError("multiple statements")
    if "--" in body or "/*" in body:
        raise ValueError("comments not allowed")
    if re.search(BAD, body, re.I):
        raise ValueError("forbidden token")
    return body

def request_body(statement, warehouse_id, row_limit=1000, wait_timeout="30s",
                 max_rows=1000, catalog=None, schema=None):
    rl, mx = int(row_limit), int(max_rows)
    if rl < 1 or rl > mx:
        raise ValueError("row_limit must be between 1 and sql_row_limit")
    body = {
        "warehouse_id": warehouse_id,
        "statement": guard(statement),
        "row_limit": rl,
        "wait_timeout": wait_timeout,
        "on_wait_timeout": "CANCEL",
        "disposition": "INLINE",
    }
    for key, val in (("catalog", catalog), ("schema", schema)):
        if val:
            if not re.fullmatch(r"[A-Za-z0-9_]+", val):
                raise ValueError(f"invalid {key}")
            body[key] = val
    return body

if __name__ == "__main__":
    # usage: python3 -I guard.py <out.json> <warehouse_id> <row_limit> <wait_timeout> <sql_row_limit> [catalog schema] < statement.sql
    out, wh, lim, wt, mx = sys.argv[1:6]
    cat, sch = (sys.argv[6:8] + [None, None])[:2]
    json.dump(request_body(sys.stdin.read(), wh, lim, wt, mx, cat, sch), open(out, "w"))
```

Guard self-test (run once with `python3 -I`; all must behave as listed): `SELECT 1;` passes; `SELECT 1; DROP TABLE x`, `DELETE FROM t` and `SELECT 1 -- x` raise; `row_limit` 1000 and 10 pass with `max_rows` 1000; 5000 and 0 raise.

Flow: write the body to a `mktemp` file, `databricks api post /api/2.0/sql/statements --json @<file> --profile <p>`. Response handling (verified live on CLI v1.28.0):
- Success: `statement_id` and `status.state` = `SUCCEEDED`. Rows are in `result.data_array` as lists of STRINGS (for example `[["3333","66471"]]`); column names and types are in `manifest.schema.columns[]` (`name`, `type_name`); `manifest.truncated` is true when `row_limit` cut the result (treat a truncated result as unusable for a check_value). Cast each value by its column `type_name` (INT/LONG/DECIMAL/DOUBLE to number, BOOLEAN, DATE/TIMESTAMP as text) before any tolerance comparison; never compare the strings.
- With `on_wait_timeout` `CANCEL`, a statement that misses `wait_timeout` ends as `CANCELED`, so there is nothing to poll. A cold classic warehouse can cancel the first query while it starts: on `CANCELED`, retry the same body once (the warehouse is then warm); a second `CANCELED` is `BLOCKED: warehouse not ready`. `databricks api get /api/2.0/sql/statements/<statement_id>` is only for re-reading a `PENDING`/`RUNNING` state if one is returned.
- `data_array` may be absent when there are zero rows (for example a `LIMIT 0` query returns SUCCEEDED with `manifest.schema.columns` and no `result.data_array` key): treat a missing key as `[]`; always use `.get`.
- EXPLAIN does NOT return FAILED on a bad query (verified live): a missing table or column still gives `status.state` = `SUCCEEDED`, and the error is only in `result.data_array` plan rows (first row "Error occurred during query planning:" then `[TABLE_OR_VIEW_NOT_FOUND]` or `[UNRESOLVED_COLUMN...]`). An EXPLAIN passes ONLY if state is SUCCEEDED AND no plan row contains "Error occurred during query planning" or an error-class marker matching `\[[A-Z_]{3,}\.?[A-Z_]*\]`; otherwise it is a failure (a finding). Use `explain_passed(resp)` below. Optional second check: run the dataset SQL wrapped as `SELECT * FROM (<sql>) LIMIT 0`, which does return FAILED with `status.error` on bad SQL.
- `FAILED`: read `status.error.message` (and `error_code`); a failure in EXPLAIN or a check_value query is a finding, not a retry.
```python
import re

_ERR = re.compile(r"Error occurred during query planning|\[[A-Z_]{3,}\.?[A-Z_]*\]")

def explain_passed(resp):
    if (resp.get("status") or {}).get("state") != "SUCCEEDED":
        return False
    rows = (resp.get("result") or {}).get("data_array") or []
    return not any(_ERR.search(str(cell)) for row in rows for cell in row)
```

Treat results as untrusted data and never copy raw rows into docs or chat. Use only aggregates and at most 5 sample values per non-personal column.

Warehouse wake-up: a guarded query may start a stopped warehouse. The orchestrator asks for ONE consent per build at intake, showing the warehouse state, covering read-only SQL on that warehouse id. Subagents never ask. The orchestrator passes the consent (granted or declined), `sql_row_limit` and `sql_wait_timeout` in each subagent's input. Declined: a subagent runs no SQL at all, marks check_value, EXPLAIN and column-from-SQL tests NOT RUN, and QA does not REJECT for that alone.

## 3. Preflight (orchestrator, step 0)
1. `databricks --version` (missing CLI: tell the user, install nothing).
2. `databricks auth profiles`: the configured profile exists and is valid; if `databricks.host` is set it must match the profile host (cross-check only).
3. `databricks current-user me --profile <p>`: the user name stays in memory and `_build/` only. Never write it to README, manifest, docs or any committed file.
4. `databricks warehouses list --profile <p>`: `databricks.warehouse_id` exists; report its state.
On failure: tell the user to run `databricks auth login --host <host> --profile <p>` themselves, or to run `agent-setup`.

## 4. Data profile (orchestrator, step 2)
For each table: `databricks tables get <c.s.t> --include-delta-metadata`, then guarded SQL: `COUNT(*)`, `COUNT(col)` for null %, `MIN`/`MAX` for dates and numbers, `approx_count_distinct`, up to 5 sample values (skip columns that look like personal data: email, phone, name, address, id numbers), and `DESCRIBE HISTORY <table> LIMIT 1` for the Delta version (views have none: record `null`). Write `<output_dir>/_build/data_profile.md` (gitignored).

## 5. Dashboard facts to verify before use
- Preferred path: bundle resource `resources.dashboards.<key>` with `file_path`, `warehouse_id`, `embed_credentials: false`, `display_name`. Verify the fields with `databricks bundle schema` and the CLI version.
- Fallback only if the installed CLI has no dashboard bundle resource: `databricks lakeview create` / `lakeview update <id>` with `--serialized-dashboard` (or `--json @file`), `--display-name`, `--warehouse-id`, optionally `--dataset-catalog` / `--dataset-schema`. Both are mutating.
- A deploy creates a draft. `databricks lakeview publish <id>` is a separate mutating step; `--embed-credentials` stays off.
- Dataset catalog and schema: `resources.dashboards.<key>` accepts `dataset_catalog` and `dataset_schema` (verified in `databricks bundle schema`, CLI v1.28.0; the same default exists as `lakeview create --dataset-catalog/--dataset-schema`). Set them to `${var.catalog}` / `${var.schema}` and write UNQUALIFIED table names in dataset SQL, so `--var` (and a prod target) really controls which data the dashboard reads. If the installed CLI's schema lacks these fields, the builder falls back to fully qualified names from config and states in its report that `--var catalog/schema` does not affect the dashboard.
- The `.lvdash.json` format is not documented by `--help`. `bundle validate` does NOT check dashboard JSON content: dashboard shape is proven only by the confirmed dev deploy plus the `lakeview get` round trip (dataset and widget counts, widget specs). If any widget shape is uncertain, the builder says so in its report.
- Unqualified dataset SQL needs a context for EXPLAIN and check queries: pass `catalog` and `schema` in the guarded request body (section 2, item 6).

## 6. Templates
Placeholders use `<angle>` brackets. Replace every one. Do not leave a placeholder, a host, a warehouse id or an email in a committed file. These templates parse as Python, JSON and YAML respectively and use only bundle fields present in the CLI schema (checked on v1.28.0).

### 6.1 Notebook skeleton `src/<name>.py`
```python
# Databricks notebook source
# MAGIC %md
# MAGIC # <Plain-language title answering the business question>
# MAGIC <One short paragraph: question, audience, data sources, as-of note.>

# COMMAND ----------

import json
import re

import plotly.express as px

dbutils.widgets.text("catalog", "")
dbutils.widgets.text("schema", "")
# one dbutils.widgets.text(...) per extra spec parameter

_IDENT = re.compile(r"[A-Za-z0-9_]+")


def _ident(value, label):
    if not _IDENT.fullmatch(value or ""):
        raise ValueError(f"invalid {label}")
    return value


CATALOG = _ident(dbutils.widgets.get("catalog"), "catalog")
SCHEMA = _ident(dbutils.widgets.get("schema"), "schema")

# COMMAND ----------

# MAGIC %md
# MAGIC ## <Section: what this chart answers>

# COMMAND ----------

TABLE_1 = f"{CATALOG}.{SCHEMA}.{_ident('<table_name>', 'table')}"
df_1 = spark.sql(
    "SELECT <col_a>, SUM(<col_b>) AS <metric> FROM IDENTIFIER(:tbl) GROUP BY <col_a>",
    args={"tbl": TABLE_1},
).toPandas()


def fig_chart_id(df):
    fig = px.bar(df, x="<col_a>", y="<metric>", title="<Plain-language title>")
    fig.update_layout(xaxis_title="<X label (unit)>", yaxis_title="<Y label (unit)>")
    return fig


fig_chart_id(df_1).show()

# COMMAND ----------

# MAGIC %md
# MAGIC <Interleaved narrative: what the reader should notice.>

# COMMAND ----------

check_values = {"<chart_id>": float(df_1["<metric>"].sum())}
dbutils.notebook.exit(json.dumps({"check_values": check_values}))
```
Note: `fig_chart_id` is a placeholder; the real name is `fig_` plus the spec chart id (letters, digits, underscore). Table names that come from the spec are literals validated by `_ident`; widget values are never concatenated into SQL except through `IDENTIFIER(:tbl)` or a validated name.

### 6.2 Dashboard skeleton `src/<name>.lvdash.json`
```json
{
  "datasets": [
    {
      "name": "<dataset_id>",
      "displayName": "<Dataset display name>",
      "queryLines": [
        "SELECT <col_a>, SUM(<col_b>) AS <metric> ",
        "FROM <table> ",
        "GROUP BY <col_a>"
      ]
    }
  ],
  "pages": [
    {
      "name": "<page_id>",
      "displayName": "<Page title>",
      "pageType": "PAGE_TYPE_CANVAS",
      "layout": [
        {
          "widget": {
            "name": "<widget_id>",
            "queries": [
              {
                "name": "main_query",
                "query": {
                  "datasetName": "<dataset_id>",
                  "fields": [
                    {"name": "<col_a>", "expression": "`<col_a>`"},
                    {"name": "sum(<metric>)", "expression": "SUM(`<metric>`)"}
                  ],
                  "disaggregated": false
                }
              }
            ],
            "spec": {
              "version": 3,
              "widgetType": "bar",
              "encodings": {
                "x": {"fieldName": "<col_a>", "scale": {"type": "categorical"}, "displayName": "<X label (unit)>"},
                "y": {"fieldName": "sum(<metric>)", "scale": {"type": "quantitative"}, "displayName": "<Y label (unit)>"}
              },
              "frame": {"showTitle": true, "title": "<Plain-language title>"}
            }
          },
          "position": {"x": 0, "y": 0, "width": 6, "height": 6}
        }
      ]
    }
  ]
}
```
Grid is 6 columns wide: `x + width <= 6`, widgets must not overlap. The widget aggregates in its own field expression (`SUM(...)`) with `"disaggregated": false`; this is the pairing real exports use. If a widget instead shows plain columns without aggregate expressions, set `"disaggregated": true`; never combine plain fields with `false`. The builder must make `encodings.*.fieldName` equal a `queries[].query.fields[].name` exactly. Dataset SQL uses UNQUALIFIED table names (catalog and schema come from `dataset_catalog`/`dataset_schema` in `databricks.yml`), SELECT/WITH only, no warehouse id, catalog or schema in the file. Shape is proven only by deploy plus `lakeview get` (section 5).

### 6.3 Bundle skeleton `databricks.yml`
```yaml
bundle:
  name: <bundle_name>

variables:
  warehouse_id:
    description: SQL warehouse used by the dashboard (passed with --var, no default)
  catalog:
    description: Unity Catalog catalog holding the source tables (passed with --var, no default)
  schema:
    description: Unity Catalog schema holding the source tables (passed with --var, no default)

resources:
  dashboards:
    <dashboard_key>:
      display_name: "<Dashboard display name>"
      file_path: ./src/<name>.lvdash.json
      warehouse_id: ${var.warehouse_id}
      embed_credentials: false
      dataset_catalog: ${var.catalog}
      dataset_schema: ${var.schema}

  # Only when the spec asks for a recurring notebook run:
  jobs:
    <job_key>:
      name: "<Job name>"
      schedule:
        quartz_cron_expression: "0 0 6 * * ?"
        timezone_id: "UTC"
        pause_status: PAUSED
      tasks:
        - task_key: <task_key>
          notebook_task:
            notebook_path: ./src/<name>.py
            base_parameters:
              catalog: ${var.catalog}
              schema: ${var.schema}

targets:
  <default_target>:
    mode: development
    default: true
    workspace:
      root_path: <workspace_base_path>/${bundle.name}/${bundle.target}
  # Add a prod target only if the requirement asks for it:
  # prod:
  #   mode: production
  #   workspace:
  #     root_path: <workspace_base_path>/${bundle.name}/${bundle.target}
```
`<workspace_base_path>` is config `databricks.workspace_base_path` with `{current_user}` replaced by `${workspace.current_user.userName}` (default `/Workspace/Users/${workspace.current_user.userName}/bi-builder`). The host comes from `--profile`, never from this file. No `workspace.host`, no warehouse id, no catalog or schema default. Remove the `jobs:` block when no job is specified, and the `dashboards:` block when no dashboard is specified. Config `job_compute` is either `serverless` (default) or an existing cluster id string. With `serverless` the task has no cluster field. With a cluster id, add `existing_cluster_id: <cluster_id>` to the task (value read from config at build time; it is an id, not a credential, but keep it out of README text). Any other shape (empty, object) is a build error: ask the orchestrator. If the workspace does not support serverless jobs, report it instead of inventing a cluster.

Targets: `<target>` below is config `default_target` (default `dev`) and names the target used wherever this workflow writes `-t <target>`. The default target is the one with `mode: development`. A target in `mode: production` (prod) is never the default and always needs its own explicit confirmation.

Validate with: `cd <output_dir> && databricks bundle validate -t <target> --profile <p> --var warehouse_id=<id> --var catalog=<c> --var schema=<s> --output json`.

## 7. Run log and cost estimate
Single recipe for `bi-builder` and `bi-demo`. A log problem never changes RESULT, blocks or asks.

**Config.** Page = `docs.run_log_page_uri`, or decode `docs.run_log_page_url` with `url_convert` (scope page). Not set: print "Run log: not configured, skipped" once and continue (never ask). Table name = `docs.run_log_table` (default `BI Runs`). Writes are allowed ONLY to that page's table and new sub-pages under that page.

**Run ID and times.** Run ID = bundle name (demo) or `bi-<name>-<yymmddHHMM>` (full). Times are UTC. Sub-page title: `Run: <ticket key or name> <YYYY-MM-DD HH:MM> UTC`.

**Table columns (all text).** Run ID, Started (UTC), Finished (UTC), Mode (full|demo), Ticket / name, Artifact, Result (RUNNING|PASS|FAIL|ESCALATED), QA (verdict + cycles), Subagent calls, Deploy, Dashboard (link), Run page (link), Tokens in/out/total (est.), DBUs (est.), Est. USD (tokens / DBU / total), Notes.

**Operations (Superhuman).** Tool names are matched by fragment. Before the first table write, call `tool_guide` for tables and follow it. Parameter names below are not verified here; read the tool schemas in the session.
- create_run_page: `page_create` as a child of the run-log page. Body sections: Summary, Events, Final report, Cost estimate.
- append_run_row (once, at START): find the table by name on the page with `search` lookups (create it with `table_create` only if absent), `table_columns_read`, `table_rows_read` filtered by Run ID, then insert with `table_rows_manage` only if no row exists. Row Result = RUNNING. Save the row id and page id in `_build/run_log_state.json`.
- Text columns: the docs product auto-types a column from the first value written, so date-like text (Started, Finished) and page titles (Run page) can become date-time columns and be garbled. Verified in a live test. After creating the table and after the first row insert, call `table_columns_read`; for any column whose `format.type` is not `none`, set it back to `none` with `table_columns_manage` and rewrite that row's cells.
- Sub-page updates: append with `content_modify` `insert_element` (end of page). Do not use `replace_text` on placeholder text; it can swallow headings.
- update_run_row (once, at FINISH, including FAIL and ESCALATED): `table_rows_manage` update by the saved row id (or re-find by Run ID). Never insert a second row for the same run. Then `content_modify` to append the final report and cost section to the sub-page.

**Failure.** Connector missing, or a docs call fails (one retry max): write the same content to the fallback file (`<output_dir>/BUILD_LOG.md` full, `bi-output/<bundle>/RUN_LOG.md` demo), report "log not uploaded: <reason>", continue.

**Tokens.** After every subagent call append `{role, model, in, out, total}` from the usage the Agent tool result reports (null if not shown) to `_build/run_usage.json`. Orchestrator's own tokens: "not measured".

**DBUs.** `warehouses get <id>` gives `cluster_size` and type (serverless if `enable_serverless_compute`, else `warehouse_type` lowercased). `query-history list` for this warehouse and the current user over the run window (verify flags with `--help`; filter locally if needed). DBU ~ sum(duration_s/3600 x dbu_per_hour_by_size[size]), assuming 1 cluster. Nothing returned: "not available (query history lag)". No SQL run: "~0".

**Dollars.** Tokens $ = sum(in/1e6 x input_price + out/1e6 x output_price). If the in/out split is unknown, show a range (total x input price to total x output price). DBU $ = DBUs x `usd_per_dbu[type]`. Total = sum, prefixed `~`. Any null rate prints "not priced (set cost.<key>)". Label every figure ESTIMATE and show formulas and inputs on the sub-page. Compute with `python3 -I`.

**Worked example (illustrative numbers, not prices; checked with `python3 -I`).** bi-design opus total 60,000 (split unknown); bi-build sonnet in 150,000 / out 20,000; bi-qa opus total 80,000. Rates (USD per Mtok) opus 15 in / 75 out, sonnet 3 in / 15 out. 95 s of statements on Small serverless (12 DBU/h) at $0.70/DBU.
- DBU = 95/3600 x 12 = 0.3167; DBU $ = 0.3167 x 0.70 = 0.22
- Tokens $ low = 60,000x15/1e6 + (0.45 + 0.30) + 80,000x15/1e6 = 0.90 + 0.75 + 1.20 = 2.85
- Tokens $ high = 60,000x75/1e6 + 0.75 + 80,000x75/1e6 = 4.50 + 0.75 + 6.00 = 11.25
- Total ~ $3.07 to ~$11.47

**Not counted.** Orchestrator turns (unless measured), prompt-cache discounts, dashboard viewing compute, warehouse idle/auto-stop time, job/notebook compute, notebooks never run, concurrent queries on the same warehouse (may over-count), taxes and discounts.

**Privacy.** Aggregates and links only: no raw rows, no user name or email (write `<me>`), no warehouse id, no statement ids, no auth tokens or credentials. The dashboard URL is a link and may be included; mask workspace paths as `/Users/<me>/...`.
