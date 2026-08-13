This page presents how to create new configuration files for PBench. 

See [Configuration File Examples](Configuration-File-Examples) for several examples of how to create configuration files for specific goals.

## Creating a Stage File

Create a JSON file for each stage of a benchmark. 

Always begin the file with a [`description`](Parameters#description). 

Set the catalog and schema using [`catalog`](Parameters#catalog) and [`schema`](Parameters#schema).

Use [`queries`](Parameters#queries) and [`query_files`](Parameters#query_files) to define the SQL queries to run in a stage. 

Use [`next`](Parameters#next) to define the order of stage files in a benchmark. 

For more information, see [Parameters](Parameters). 

### Defining the Order of Stages

Use the [`next`](Parameters#next) parameter in a stage file to define the order of stage files in a benchmark. 

For example, consider the four files ``stage1.json``, ``stage2.json``, ``stage3.json``, and ``stage4.json``: 

![a stage flow diagram](stage-flow.png)

* ``stage1.json`` has the following entry for ``next``: 

  ```json
  "next": [
    "stage2.json",
    "stage3.json"
  ]
  ```

  `stage2` and `stage3` are started in parallel when `stage1` completes.

  `stage2` and `stage3` inherit parameters from `stage1`. See [Inherited Parameters in Stage Files](Configuring-PBench#inherited-parameters-in-stage-files).

* ``stage2.json`` and ``stage3.json`` have the following entry for ``next``: 

  ```json
  "next": [
    "stage4.json"
  ]
  ```

  `stage4` inherits its parameters from the stage that starts it: 
  * if `stage3` completes before `stage2`, then `stage3` passes inheritable parameters to `stage4`
  * if `stage2` completes before `stage3`, then `stage2` passes inheritable parameters to `stage4`

  See [Inherited Parameters in Stage Files](Configuring-PBench#inherited-parameters-in-stage-files).

    When both `stage2` and `stage3` are finished, `stage4` is started.
 
* ``stage4.json`` is the last stage of the benchmark run and has no ``next`` parameter entry. 


### Inherited Parameters in Stage Files

A child stage inherits some parameters from its parent stage if those parameters are not explicitly set in the child file. If a child stage has multiple parents, the child stage inherits those parameters from the first of the parent stages that finishes, which starts the child stage.

The parameters that a child stage inherits from a parent stage are: 

* [`abort_on_error`](Parameters#abort_on_error)
* [`catalog`](Parameters#catalog)
* [`cold_runs`](Parameters#cold_runs)
* [`no_random_duplicates`](Parameters#no_random_duplicates)
* [`random_execution`](Parameters#random_execution)
* [`randomly_execute_until`](Parameters#randomly_execute_until)
* [`save_column_metadata`](Parameters#save_column_metadata)
* [`save_json`](Parameters#save_json)
* [`save_output`](Parameters#save_output)
* [`schema`](Parameters#schema)
* [`session_params`](Parameters#session_params)
* [`timezone`](Parameters#timezone)
* [`warm_runs`](Parameters#warm_runs)

If a child stage sets a different ``catalog``, ``schema``, or ``timezone`` than what the inherited client has, a new client is automatically created. You can also use ``start_on_new_client = true`` to force a new client (e.g., to get fresh session params).

For more information, see [Parameters](Parameters).

## Creating a Query File

A query file is a file containing one or more - usually several - SQL queries that are called by the [`query_files`](Parameters#query_files) parameter of a stage file. For a query file example, see [query_01.sql](https://github.com/prestodb/pbench/blob/main/benchmarks/tpc-ds/queries/query_01.sql).

### Setting Session Parameters in Query Files

In addition to the [`session_params`](Parameters#session_params) stage parameter, you can use `SET SESSION` statements directly in query files. The Presto client handles the server's `X-Presto-Set-Session` response header, so session parameters are applied to all subsequent queries in the same client session.

```sql
SET SESSION join_reordering_strategy = 'NONE';
SET SESSION hive.parquet_pushdown_filter_enabled = true;
SELECT l_orderkey, l_partkey FROM lineitem WHERE l_extendedprice <= 950;
```

This is useful when you need specific session parameters for a particular query without restructuring your stage files. The `SET SESSION` statement is executed as a normal query — no special syntax is required.

**Note:** Session parameters set this way persist for the duration of the client session. If a stage uses `start_on_new_client: true`, a fresh session is created and previously set parameters will not carry over.

## Configuring InfluxDB, MySQL, and Snowflake Connections

Save the connection information for InfluxDB, MySQL, and Snowflake databases in configuration files, then use those configuration files with `pbench run` with the `--influx`, `--mysql`, and `--snowflake` command options.

### InfluxDB

**_NOTE:_**  
An example configuration template for InfluxDB named `influxdb.template.json` can be found in the PBench repository.
Copy `influxdb.template.json` to the directory local to PBench and edit it as appropriate. 

Create a file named `influxdb.json` similar to the following example and edited as appropriate in the directory local to PBench. 

Use `--influx influxdb.json` with `pbench run` to call the new file.

```json 
{
  "url": "https://example.com",
  "org": "myorg",
  "bucket": "benchmark",
  "token": "*******=="
}
```

### MySQL

**_NOTE:_**  
An example configuration template for MySQL named `mysql.template.json` can be found in the PBench repository.
Copy `mysql.template.json` to the directory local to PBench and edit it as appropriate. 

Create a file named `mysql.json` similar to the following example and edited as appropriate in the directory local to PBench. 

Use `--mysql mysql.json` with `pbench run` to call the new file.

```json 
{
  "username": "presto",
  "password": "*******",
  "server": "localhost",
  "database": "test"
}
```

`server` is `host:port` — a bare host connects to the default port 3306.

#### Create the tables first

PBench does **not** create the tables it records into. Apply the DDL by hand, once, before the first run:

```bash
mysql -h <host> -P <port> -u <user> -p <database> \
  < stage/pbench_runs_ddl.sql
mysql -h <host> -P <port> -u <user> -p <database> \
  < stage/pbench_queries_ddl.sql
mysql -h <host> -P <port> -u <user> -p <database> \
  < stage/pbench_clusters_ddl.sql
```

| Table | Holds |
| --- | --- |
| `pbench_runs` | One row per run: name, cluster, start time, duration, and the counts of queries run, failed, and row-count mismatches. |
| `pbench_queries` | One row per query execution: stage, query file, cold/warm, timings, row count, and info URL. Hash-partitioned on `run_id` into 16 partitions. |
| `pbench_clusters` | One row per cluster name and FQDN seen, with the time it was first recorded. |

The DDL is `create table if not exists`, so re-running it is harmless. If a table is missing, PBench logs `the MySQL run recorder tables do not exist` with the names and starts the run **without** MySQL recording rather than creating them — the benchmark account then needs only `INSERT`, `UPDATE`, and `SELECT`, not `CREATE`, and a run never opens with DDL that can sit behind another session's metadata lock.

`loadjson --mysql` writes to different tables again, the `presto_query_*` event listener tables; their DDL is `stage/event_listener_ddl.sql` and is also applied by hand.

TLS is off unless `tls` is set to `true`, in which case `caCertPath` is required and `clientCertPath`/`clientKeyPath` enable mutual TLS. A certificate that cannot be read stops PBench from setting the recorder up rather than being ignored.

Three optional fields bound how long PBench will wait on the server. They exist because the MySQL driver's own defaults are an unbounded read and write, so a dropped connection, a wrong port that accepts TCP but never speaks MySQL, or a `CREATE TABLE` blocked on another session's metadata lock would hang the benchmark rather than fail it — see [a run that hangs with `--mysql`](Errors-and-Troubleshooting#a-run-hangs-when---mysql-is-used).

| Field | Default | Description |
| --- | --- | --- |
| `connectTimeoutSeconds` | 10 | Time allowed to establish the connection, including the MySQL handshake. |
| `readTimeoutSeconds` | 60 | Time allowed to read a response to one statement. |
| `writeTimeoutSeconds` | 60 | Time allowed to write one statement. |

Nothing the recorder runs is a large statement — three `CREATE TABLE IF NOT EXISTS` at startup and one `INSERT` or `UPDATE` per query — so the defaults are generous. Omit a field to take the default; set it to a negative number to restore the driver's unbounded behavior for a server too slow to work with a bounded one.

### Snowflake

**_NOTE:_**  
Snowflake support is only compiled into PBench when it is built with the `snowflake` build tag, because the Snowflake driver brings a large dependency tree with it. The released binaries do not include it — see [Build Tags](Development#build-tags). A binary without it stops the run at startup with "this build does not include Snowflake support. Please rebuild with `make TAGS=snowflake`", rather than running the benchmark and silently not recording it.

**_NOTE:_**  
An example configuration template for Snowflake named `snowflake.template.json` can be found in the PBench repository.
Copy `snowflake.template.json` to the directory local to PBench and edit it as appropriate.

PBench authenticates to Snowflake with key-pair (JWT) authentication only. Password and browser-based SSO logins are not supported. To set up a key pair, generate an RSA key in PKCS#8 format and register its public half on the Snowflake user:

```bash
# Generate the private key. Drop -nocrypt to be prompted for a passphrase and get an
# encrypted key, which PBench also accepts.
openssl genrsa 2048 | openssl pkcs8 -topk8 -inform PEM -out rsa_key.p8 -nocrypt

# Extract the public half to register on the Snowflake user.
openssl rsa -in rsa_key.p8 -pubout -out rsa_key.pub
```

```sql
alter user pbench_user set rsa_public_key='<contents of rsa_key.pub without the BEGIN/END lines>';
```

Create a file named `snowflake.json` similar to the following example and edited as appropriate in the directory local to PBench.

Use `--snowflake snowflake.json` with `pbench run` to call the new file.

```json
{
  "account": "myorg-myaccount",
  "user": "pbench_user",
  "private_key_path": "~/.snowflake/rsa_key.p8",
  "private_key_passphrase_env": "SNOWFLAKE_PRIVATE_KEY_PASSPHRASE",
  "warehouse": "BENCH_WH",
  "role": "BENCH_ROLE",
  "database": "SNOWFLAKE_SAMPLE_DATA",
  "schema": "TPCH_SF1",
  "use_cached_result": false,
  "tag_queries": true,
  "fetch_batch_size": 1000,
  "login_timeout_seconds": 60,
  "query_info_timeout_seconds": 60,
  "params": {
    "STATEMENT_TIMEOUT_IN_SECONDS": "3600"
  }
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `account` | yes | The account identifier, preferably in `<organization>-<account>` form. |
| `user` | yes | The Snowflake user to authenticate as. Must be spelled exactly as `SHOW USERS` reports it, punctuation included. |
| `private_key_path` | one of these two | Path to an unencrypted or encrypted PKCS#8 PEM private key, for key-pair (JWT) authentication. `~` is expanded. |
| `private_key_passphrase_env` | no | Name of an environment variable holding the key's passphrase. Preferred over `private_key_passphrase` so the passphrase does not have to live in a file. |
| `private_key_passphrase` | no | The key's passphrase. Used only when `private_key_passphrase_env` is unset or names a variable that does not exist. |
| `password_env` | one of these two | Name of an environment variable holding the user's password, for password authentication. See the note below. |
| `password` | no | The user's password. Used only when `password_env` is unset or names a variable that does not exist. Prefer `password_env`. |
| `warehouse` | no | The virtual warehouse queries run on. Warehouse size is usually the main thing a Snowflake benchmark varies. |
| `role` | no | The role to activate on login. |
| `database`, `schema` | for the run recorder | Where queries run by default, and where the recorder creates its tables. A stage's `catalog` and `schema` override them for queries. |
| `host`, `port` | no | Override the derived `<account>.snowflakecomputing.com` endpoint. Only needed for private link or non-standard deployments. |
| `use_cached_result` | no | Defaults to `false`. See the note below. |
| `tag_queries` | no | Defaults to `true`. Prepends a `/* pbench: <query source> */` comment to each query so an individual execution can be picked out of `QUERY_HISTORY` by its text. Separate from the session's `QUERY_TAG`, which PBench always sets to the run name and stage id. |
| `fetch_batch_size` | no | How many rows PBench buffers before handing them to the output writer. Defaults to `1000`. |
| `login_timeout_seconds` | no | Bounds the login retry loop. The driver's own default is five minutes of retrying. |
| `query_info_timeout_seconds` | no | Bounds the [`save_json`](Parameters#save_json) query info lookup. Defaults to `60`. See the note below. |
| `query_url_template` | no | Builds the info URL recorded for each query, with `{query_id}` replaced by the Snowflake query id. When empty, PBench derives a Snowsight query profile URL from an `<organization>-<account>` identifier, and records no URL if `account` is a legacy locator. |
| `params` | no | Extra Snowflake session parameters applied at login. A stage's `session_params` take precedence over these. |

> [!NOTE]
> **Key-pair or password, not both.** `private_key_path` and `password`/`password_env` select different authentication methods, so setting both is a config error rather than a silent preference — otherwise adding a password to a config that still names a private key would look like a no-op when the login kept failing. Remove whichever one you are not using.
>
> Key-pair is the better choice for a benchmark run, and is what the template configures. Snowflake account policy can refuse single-factor password sign-in outright for a human user, and where it is allowed an MFA-enrolled user is prompted for a passcode, which an unattended run cannot answer. PBench sends a password with the driver's `SNOWFLAKE` authenticator and does not support supplying an MFA passcode: a TOTP code lives for 30 seconds, so there is nothing useful to put in a config file.
>
> Both `*_env` fields take the **name** of an environment variable, not the value. A variable that is not exported, or exported but empty, is reported as such at startup rather than becoming an empty secret.

**_NOTE:_**  
`query_info_timeout_seconds` exists because Snowflake has no single "query info" endpoint the way Presto does. PBench assembles the file from two table-function queries, `INFORMATION_SCHEMA.QUERY_HISTORY` and `GET_QUERY_OPERATOR_STATS`, which run through Snowflake's metadata layer and need a running warehouse — seconds each, plus several more if the warehouse has to resume. They are issued concurrently and share this deadline. If a query JSON file comes back containing only errors:

```json
{
  "operator_stats_error": "context deadline exceeded",
  "query_history_error": "context deadline exceeded",
  "query_id": "01c65493-040a-9391-0030-af6f00428952"
}
```

raise this value. The lookup runs on a background goroutine, so a generous deadline does not slow the benchmark down — it only delays PBench exiting. Note also that `GET_QUERY_OPERATOR_STATS` returns nothing for queries that finish in under roughly 100 milliseconds, and is not always available the instant a query completes, so an occasional missing `operator_stats` is normal.

**_NOTE:_**  
`use_cached_result` defaults to `false`, which means PBench turns Snowflake's result cache **off**. With the cache on, running the same query a second time returns in milliseconds without touching the warehouse, so `warm_runs` would measure the cache rather than the engine. Set it to `true` only if measuring the result cache is the point of the benchmark.

## Running a Benchmark Against Snowflake

Use `--engine snowflake` to run the queries themselves against a Snowflake account instead of a Presto server:

```bash
pbench run --engine snowflake --engine-config snowflake.json benchmarks/tpch/tpch.json
```

To also record the results into that same account, pass `--snowflake`, which doubles as the engine config when `--engine-config` is omitted:

```bash
pbench run --engine snowflake --snowflake snowflake.json -c "BENCH_WH medium" benchmarks/tpch/tpch.json
```

Stage files work the same way as they do against Presto, with these mappings:

* [`catalog`](Parameters#catalog) selects the Snowflake **database**, and [`schema`](Parameters#schema) the schema. Both default to the `database` and `schema` in the connection config.
* [`session_params`](Parameters#session_params) are applied as Snowflake session parameters at login, and take precedence over the config file's `params`. Because a Snowflake connection is a pool of connections, session state is applied on every login rather than with `ALTER SESSION`, so PBench connects on the first query of a run — after the stage has finished configuring the session.
* [`timezone`](Parameters#timezone) sets the `TIMEZONE` session parameter.
* The session's `QUERY_TAG` is set to `<run name>,<stage id>` — the same two values PBench sends Presto as client tags. It is what makes a run findable in `QUERY_HISTORY` afterwards, since Snowflake offers no other column to put a run name in:

  ```sql
  select query_id, query_tag, total_elapsed_time
  from table(information_schema.query_history_by_session())
  where query_tag like 'aws_byoc_tpch_sf100_power_%';
  ```

  This is independent of `tag_queries`, which controls the comment prepended to the query text. `QUERY_TAG` also lands in the `source` and `client_tags` columns when the run is loaded with [`loadjson`](Command-Reference#loading-snowflake-query-info-files), so a dashboard grouping on `source` groups per run and stage rather than per stage alone.
* `SET SESSION` statements in query files are a Presto feature and do not apply. Use `session_params` or `params` instead.
* [`save_json`](Parameters#save_json) writes a query info file assembled from `QUERY_HISTORY` and `GET_QUERY_OPERATOR_STATS` instead of Presto's query JSON, so its shape differs from a Presto run's. Either can be unavailable depending on the role's privileges, in which case the file records the lookup error. These lookups are much slower than Presto's — see `query_info_timeout_seconds` above.
* The `info_url` recorded for each query is a Snowsight query profile link rather than a Presto UI link. It is derived from an `<organization>-<account>` identifier; a legacy account locator such as `xy12345.us-east-1` carries no organization name, so set `query_url_template` to get a link in that case.

Benchmark definitions themselves are not portable between engines: the shipped TPC-H and TPC-DS query files are written in Presto SQL, and any dialect differences (as well as table names) are yours to resolve.

To get a Snowflake run into a Grafana dashboard built on the MySQL event listener tables, run the benchmark with `save_json` enabled and then load the resulting query info files with [`pbench loadjson --mysql`](Command-Reference#loading-snowflake-query-info-files). Note that `pbench run --mysql` already records the run summary (`pbench_runs` and `pbench_queries`) for any engine, so `loadjson` is only needed for the per-query detail in the `presto_query_*` tables.

For more information, see [The Run Command](The-Run-Command). 