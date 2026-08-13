This page covers how to build, test, and contribute to PBench.

## Prerequisites

- Go 1.26+
- Python 3 (required by some benchmark test fixtures that use shell script hooks)

## Building

```bash
go build ./...
```

Optional features are behind build tags. Build through the Makefile to enable them:

```bash
make TAGS=snowflake          # Snowflake engine and run recorder
make TAGS=influx             # InfluxDB run recorder
make TAGS=influx,snowflake   # both

# In Linux
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -tags=snowflake -o pbench_linux_amd64
```

See [Build Tags](Development#build-tags) for the full list.

## Running Tests

```bash
# Run all tests
go test ./... -race -count=1 -timeout 120s

# Run the tests behind a build tag. The tagged and untagged builds are different code, so
# each needs its own run
go test -tags=snowflake ./... -race -count=1

# Run a single test
go test ./... -run TestFunctionName -race -count=1

# Run tests for a specific package
go test ./stage/... -count=1

# Run tests with coverage
go test ./... -coverprofile=coverage.out -covermode=atomic
go tool cover -func=coverage.out | grep total
```

## Linting

```bash
go vet ./...
gofmt -w .
staticcheck ./...

# Also lint the tagged builds, which the untagged run does not see
go vet -tags=snowflake ./...
staticcheck -tags=snowflake ./...
```

## Continuous Integration

PBench uses GitHub Actions for CI. The workflow is defined in `.github/workflows/ci.yml` and runs on every push and pull request to `main`. It includes the following jobs:

| Job | What it does |
|-----|-------------|
| **Test** | `go test ./... -v -race -count=1` with Python 3 available for shell script hooks |
| **Coverage** | Runs tests with `-coverprofile`, checks against a minimum coverage threshold, uploads the coverage report as an artifact |
| **Lint** | `go vet`, `gofmt` formatting check, `staticcheck` |
| **Vulnerability Check** | `govulncheck ./...` to scan for known vulnerabilities in dependencies |
| **Build** | `go build ./...` and verifies `go.mod` is tidy |

## Writing Tests

### Mock Presto Server

PBench uses `prestotest.MockPrestoServer` from [presto-go-client](https://github.com/prestodb/presto-go-client) for integration testing. This allows tests to run against a realistic Presto-like HTTP server without requiring an actual Presto cluster.

#### Basic usage

```go
import (
    presto "github.com/prestodb/presto-go-client/v2"
    "github.com/prestodb/presto-go-client/v2/prestotest"
)

func TestMyFeature(t *testing.T) {
    mock := prestotest.NewMockPrestoServer()
    defer mock.Close()

    // Register a query with expected SQL and mock response
    mock.AddQuery(&prestotest.MockQueryTemplate{
        SQL:     "SELECT id, name FROM users",
        Columns: []presto.Column{
            {Name: "id", Type: "bigint"},
            {Name: "name", Type: "varchar"},
        },
        Data: [][]any{{1, "alice"}, {2, "bob"}},
    })

    // Create a client pointing at the mock server
    client, _ := presto.NewClient(mock.URL())

    // Use the client in your test...
}
```

#### Multi-batch results

Use `DataBatches` to split results across multiple HTTP responses, simulating how Presto returns large result sets:

```go
mock.AddQuery(&prestotest.MockQueryTemplate{
    SQL:         "SELECT id FROM large_table",
    Columns:     []presto.Column{{Name: "id", Type: "bigint"}},
    Data:        [][]any{{1}, {2}, {3}, {4}, {5}, {6}},
    DataBatches: 3, // Split 6 rows into 3 batches of 2
})
```

#### Simulating errors

Use `Error` and `QueueBatches` to simulate query failures that appear during result fetching (matching real Presto behavior where errors often appear after the initial queued state):

```go
mock.AddQuery(&prestotest.MockQueryTemplate{
    SQL:          "SELECT * FROM nonexistent",
    QueueBatches: 2,
    Error: &presto.QueryError{
        ErrorName: "TABLE_NOT_FOUND",
        Message:   "Table does not exist",
        ErrorCode: 1,
        ErrorType: "USER_ERROR",
    },
})
```

#### Latency simulation

Use `SetDefaultLatency` to add artificial latency, useful for testing cancellation and timeout behavior:

```go
mock.SetDefaultLatency(100 * time.Millisecond)
```

### Testing `prestoapi.QueryAndUnmarshal`

For code that uses `prestoapi.QueryAndUnmarshal`, the mock server provides end-to-end testing from query submission through result unmarshalling:

```go
type UserRow struct {
    ID   int    `presto:"id"`
    Name string `presto:"name"`
}

var results []UserRow
err := prestoapi.QueryAndUnmarshal(ctx, &client.Session, "SELECT id, name FROM users", &results)
```

### Testing Stage Execution

The `stage` package has helper functions for testing full stage graph execution. See `stage/stage_test.go` for examples of:

- Parsing and executing multi-stage benchmark graphs
- Random execution mode
- Cold/warm runs
- Expected row count validation
- Save output verification
- Context cancellation and abort-on-error behavior

The pattern is:

```go
mock := setupMockServer()
defer mock.Close()

stage, _, _ := ParseStageGraphFromFile("path/to/stage.json")
stage.InitStates()
stage.States.NewClient = func() engine.Client {
    client, _ := presto.NewClient(mock.URL())
    return engine.NewPrestoClient(client)
}
stage.Run(context.Background())
```

`States.NewClient` returns an `engine.Client`, not a `*presto.Client`, so a mock Presto client has to be wrapped in the Presto adapter. See [Query Engines](Development#query-engines).

## Releasing

### Via GitHub Actions (recommended)

Go to **Actions > Release > Run workflow** on the GitHub repository page. Fill in the version number and optional release notes, then click **Run workflow**. The workflow will cross-compile, package, and create the release automatically.

### Via command line

Requires the [GitHub CLI](https://cli.github.com/) (`gh`) to be installed and authenticated.

```bash
make release VERSION=1.2
```

### What gets released

Both methods produce the same output:
1. Cross-compile for all platforms (darwin/linux, amd64/arm64)
2. Package each binary with benchmarks and cluster templates into a tarball
3. Create a GitHub release tagged `v1.2` and upload the four tarballs

The release will contain:
- `pbench_darwin_amd64.tar.gz`
- `pbench_darwin_arm64.tar.gz`
- `pbench_linux_amd64.tar.gz`
- `pbench_linux_arm64.tar.gz`
- Source code archives (added automatically by GitHub)

## Project Structure

```
pbench/
  main.go                  # Entry point
  cmd/                     # Cobra command definitions
    cmd.go                 # Root command
    run.go, save.go, ...   # Subcommand wiring (flags, args)
    run/                   # pbench run implementation
    save/                  # pbench save implementation
    loadjson/              # pbench loadjson implementation
    forward/               # pbench forward implementation
    cmp/                   # pbench cmp implementation
    replay/                # pbench replay implementation
    round/                 # pbench round implementation
    genconfig/             # pbench genconfig implementation
    genddl/                # pbench genddl implementation
    queryplan/             # pbench queryplan implementation
  stage/                   # Stage graph parsing, execution, run recorders
  engine/                  # Query engine abstraction (Presto adapter, Snowflake client)
  prestoapi/               # Query unmarshalling, SQL splitter, plan node parsing
  utils/                   # Shared utilities (ORM, Row, PrestoFlags, etc.)
  log/                     # Logging wrapper (zerolog)
  clusters/                # Cluster configuration types
  benchmarks/              # Benchmark definition files (TPC-DS, TPC-H, test fixtures)
  .github/workflows/       # CI pipeline
```

### Build Tags

- `influx` — Enables InfluxDB run recorder (`stage/influx_run_recorder.go`). Without this tag, a stub is used.
- `snowflake` — Enables `--engine snowflake` (`engine/snowflake.go`) and the Snowflake run recorder (`stage/snowflake_run_recorder.go`). Opt-in because the Snowflake driver pulls in a large dependency tree (Arrow, the AWS and Azure SDKs, OpenTelemetry) that nothing else needs. Without this tag, stubs in `engine/no_snowflake.go` and `stage/no_snowflake.go` are used.
- `experimental` — Enables experimental commands (e.g., `pbench round`).

A stub is not a no-op: `stage.NotSupportedRecorder` fails at `Start`, which aborts the run, so a benchmark configured to publish its results never quietly runs without doing so. `engine/snowflake_config.go` is deliberately outside the tag and free of any Snowflake driver import, so config parsing and validation still work in a default build.

### Query Engines

Stages submit queries through the `engine.Client` interface rather than talking to a Presto client directly. `--engine` selects the implementation, `cmd/run/main.go:prepareEngine` builds the factory, and `SharedStageStates.NewClient` holds it. Every client created during a run is tracked and closed when the run ends.

Two parts of the contract are easy to get wrong when adding an engine or a caller:

- `Client.Submit` may return a non-nil `Result` **together with** a non-nil error, because both engines can report a query id for a query that failed. Callers read the id off the result before checking the error.
- `Batch.ColumnMetadata` is an `any` that is serialized verbatim, so Presto's own `[]presto.Column` reaches the `.cols.json` file unchanged.

The Snowflake client differs from the Presto client in two ways that affect benchmark numbers:

- A Snowflake connection is a pool, so a later query may land on a different connection than an `ALTER SESSION` did. All session state — database, schema, warehouse, role, time zone, session parameters, query tag — is instead baked into the DSN and applied by the driver on every login, and connecting is deferred until the first query so a stage can finish configuring the session first.
- `USE_CACHED_RESULT` is disabled by default. With Snowflake's result cache on, a repeated query returns without running, so warm runs would measure the cache.

The Snowflake run recorder also does not mirror the MySQL recorder's write pattern. MySQL inserts a row and updates the run's counters after every query; on Snowflake that would be two round trips of a few hundred milliseconds each per query, which is enough to show up in the benchmark's own timings, and would rewrite the run table's micro-partitions repeatedly. Query rows are buffered and inserted in batches instead, and the run summary is written once at the end. Run ids come from a sequence because the Snowflake driver has no `LastInsertId()`.

## Command Architecture

Each subcommand lives in `cmd/<name>/main.go` with a corresponding `cmd/<name>.go` for cobra wiring (flags, args). Package-level variables for flags and runtime state is the standard cobra pattern — each package corresponds to exactly one command, and only one command runs per process, so this is fine.

### Concurrency Pattern

Several commands (`save`, `forward`, `replay`, `loadjson`) share the same parallelism pattern:

```go
var (
    parallelismGuard chan struct{}   // semaphore for max concurrency
    runningTasks     sync.WaitGroup // tracks in-flight goroutines
)
```

This could potentially be extracted into a shared `WorkerPool` utility if more commands adopt this pattern.

### Notable Design Choices

| Command | Notes |
|---------|-------|
| **run** | Delegates orchestration to `stage/` package. Cleanest separation of concerns. `prepareClient()` auto-detects catalog/schema/timezone mismatches and creates a new client when needed. `prepareEngine()` resolves `--engine` into the client factory the stages use, and fails at startup rather than on the first query of every stage. |
| **forward** | Most complex command — polls source cluster, filters/transforms queries, forwards to N target clusters with a query cache for cancellation propagation. |
| **loadjson** | Creates a pseudo-stage to reuse run recorder infrastructure. Uses `syncedTime` to infer run start/end from individual query timestamps. |
| **save** | `handleQueryError` in `table_summary.go` returns `(retry, fatal)` — callers decide whether to retry or abort. Fatal errors from metadata queries (SHOW CREATE TABLE, SHOW STATS, DESCRIBE) stop the current table; non-fatal errors in partition loops are retried. |
| **genconfig** | Uses generic `map[string]any` for parameters instead of typed structs. Computation logic lives in a `.prelude` template file using `set` to mutate the map. The `-p` flag is repeatable for stacking parameter files. Templates reference snake_case JSON keys directly. |
| **genddl** | Defaults to TPC-DS but configurable via `workload` and `workload_definition` fields in config file. Paths resolved relative to config file directory. |
| **queryplan** | Parses query plan JSON from CSV files and outputs join information as JSON. Uses a string flag `output` for the file path and a separate `outputFile` variable for the `*os.File`. |

### SET SESSION Support

As of presto-go-client v2.1.1 (pbench v1.2.3), `SET SESSION` statements work as normal queries. The client automatically processes the `X-Presto-Set-Session` response header from the Presto server, so session parameters are applied to all subsequent queries in the same client session. This eliminates the need for custom `SET SESSION` handling — users can include `SET SESSION` directly in query files alongside their SQL.

### Error Handling Philosophy

Commands are generally **continue-on-error**: individual item failures (queries, files, tables) are logged but don't abort the entire operation. This is intentional — for batch operations like loading 1000 JSON files or saving 200 table summaries, a single failure shouldn't stop the whole run. The only exceptions are truly unrecoverable errors (can't connect to server, can't open input file) which use `log.Fatal()`.
