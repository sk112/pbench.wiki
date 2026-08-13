## pbench run Commands and Options

Run `./pbench run --help` to see the online help for `pbench run`.

```
Run a benchmark that is defined by a sequence of JSON configuration files.

Usage:
  pbench run [flags] [list of root-level benchmark stage JSON files]

Flags:
  -c, --comment string         Add a comment to this run (optional)
      --engine string          Query engine to run the benchmark against: presto, trino, or snowflake (default "presto")
      --engine-config string   Connection config for the query engine. Required by --engine snowflake unless --snowflake is given (optional)
      --force-https            Force all API requests to use HTTPS
  -h, --help                   help for run
      --influx string          InfluxDB connection config for run recorder (optional)
      --mysql string           MySQL connection config for run recorder (optional)
  -n, --name string            Assign a name to this run. (default: "<main stage name>_<current time>")
  -o, --output-path string     Output directory path (default "current directory")
  -p, --password string        Presto user password (optional)
      --pulumi string          (only works when a MySQL run recorder is specified) Pulumi API config for storing deployment details with MySQL (optional)
  -k, --rand-skip int          Skip the first N random selections from the sequence (optional)
  -e, --seed int               Random seed for randomized execution (default <current time in microseconds>)
  -s, --server string          Presto server address (default "http://127.0.0.1:8080")
      --snowflake string       Snowflake connection config for run recorder (optional)
      --trino                  Use Trino protocol
  -u, --user string            Presto user name (default "pbench")
```
**_NOTE:_**
(OS X only)

On OS X when PBench is first run, a message may be displayed similar to the following:

`"pbench_arm64" can't be opened because Apple cannot check it for malicious software."`

Run the following command before extracting the tar file:

`xattr -d com.apple.quarantine pbench`

For more information, see  [Open a Mac app from an unidentified developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac).


### `-c, --comment string` (optional)

Add a comment to this run that is saved to a MySQL, InfluxDB, or Snowflake database. Must use `--influx string`, `--mysql string`, or `--snowflake string` with `-c`.

### `--engine string`

The query engine to run the benchmark against: `presto` (the default), `trino`, or `snowflake`.

`presto` and `trino` use the Presto server given by `-s, --server`. Note that `--engine trino` and `--trino` are the same thing — both select the Trino protocol.

`snowflake` runs the benchmark against an external Snowflake account instead of a Presto server, and needs a connection config from `--engine-config` or `--snowflake`. It is only available in a binary built with the `snowflake` build tag; otherwise `pbench run` exits with a message telling you to rebuild. See [Running a Benchmark Against Snowflake](Configuring-PBench#running-a-benchmark-against-snowflake).

### `--engine-config string` (optional)

Connection configuration for the engine selected by `--engine`. Required by `--engine snowflake` unless `--snowflake` is given, in which case the Snowflake run recorder's config is used for the connection too — running a benchmark against an account and recording the results into it usually means the same account.

Not used by `--engine presto` or `--engine trino`, which are configured with `-s`, `-u`, `-p`, and `--force-https`.

### `--force-https`

Force all API requests to use HTTPS regardless of the server URL scheme. Use when the Presto server requires TLS but the URL was specified with `http://`.

### `-h, --help`

Display the help for `pbench run`.

### `--influx string` (optional)

InfluxDB connection configuration for run recorder. For example, if the configuration is in a JSON file in the local directory, this option would be `--influx influx.json`. Optionally, add a comment saved to the database using `-c`. See [InfluxDB](Configuring-PBench#influxdb).

### `--mysql string` (optional)

MySQL connection configuration for run recorder. For example, if the configuration is in a JSON file in the local directory, this option would be `--mysql mysql.json`. Optionally, add a comment saved to the database using `-c`. See [MySQL](Configuring-PBench#mysql).

### `-n, --name string`

Assign a name to the benchmark run.

If `-n` is not used, the default run name is `<main stage name>_<current time>`.

See [Run Directory](Understanding-PBench-Output#run-directory) for explanations and examples.

### `-o, --output-path string`

The output directory to write benchmark output files to, relative to the current directory that `pbench run` is run from.

If `-o` is not used, the default is the current directory.

See [Output Directory](Understanding-PBench-Output#output-directory) for explanations and examples.

### `-p, --password string` (optional)

Password for the Presto server.

### `--pulumi string` (optional)

Pulumi API connection configuration for run recorder. For example, if the configuration is in a JSON file in the local directory, this option would be `--pulumi pulumi.json`.

Using `--pulumi` requires a MySQL connection configuration specified with `--mysql`.

### `-k, --rand-skip int` (optional)

Skip the first `int` selections from the random sequence.

### `-e, --seed int`

Random seed for randomized execution. Specify the source seed to reproduce the same random sequence.

The default seed value is the current time in microseconds (`time.Now().UnixMicro()`), so each run uses a different random sequence unless you explicitly set a seed.

### `-s, --server string`

The Presto server address. The default is `http://127.0.0.1:8080`.

Ignored by `--engine snowflake`, which takes its endpoint from the account in its connection config.

### `--snowflake string` (optional)

Snowflake connection configuration for run recorder. For example, if the configuration is in a JSON file in the local directory, this option would be `--snowflake snowflake.json`. Optionally, add a comment saved to the database using `-c`. See [Snowflake](Configuring-PBench#snowflake).

The recorder creates its `pbench_runs` and `pbench_queries` tables in the `database` and `schema` named in the config, both of which are required for it. It also doubles as the engine connection config when `--engine snowflake` is used without `--engine-config`.

Only available in a binary built with the `snowflake` build tag; otherwise the run stops at startup with a message telling you to rebuild, rather than running the benchmark without recording it.

### `--trino`

Use the Trino protocol. This rewrites `X-Presto-*` HTTP headers to `X-Trino-*` for compatibility with Trino servers.

### `-u, --user string`

Username for the Presto server. The default username is `pbench`.

### `[list of root-level benchmark stage JSON files]`
Include one or more stage JSON files that PBench combines to run the benchmark.

Because PBench combines the stage JSON files to define the benchmark, the base folder used to evaluate relative paths in all of the stage JSON files. For example, in the `benchmarks` directory, running the command

`pbench run java.oss.json tpc-ds/sf10.json tpc-ds/ds_power.json xyz.json`

uses `benchmarks` as the base directory to evaluate all relative paths in all of the stage JSON files.

## Examples

For more examples, see [`pbench run` on the Command Reference page](Command-Reference#pbench-run).