### `command not found: pbench`

PBench is not on your PATH. Either use `./pbench` (from the repo directory), or run `sudo make install` to install it to `/usr/local/bin/pbench`.

### `exec format error: ./pbench`

The binary was compiled for a different OS or architecture. Run `make clean && make pbench` on your machine to build the correct binary.

### `the MySQL run recorder tables do not exist`

PBench does not create them. Apply `stage/pbench_runs_ddl.sql`, `stage/pbench_queries_ddl.sql`, and `stage/pbench_clusters_ddl.sql` to the database named in `mysql.json` — see [Create the tables first](Configuring-PBench#create-the-tables-first). The log line lists exactly which ones are missing.

The run continues after this error, but **without** recording anything to MySQL. If only some tables are listed, check that `database` in `mysql.json` is the schema you applied the DDL to; the check looks in `DATABASE()`, the same schema the recorder's own statements resolve against.

### A run hangs or stalls when `--mysql` is used

The run recorder talks to MySQL synchronously, so a server that accepts the connection but stops answering stalls the benchmark instead of failing it. Where it stalls tells you which statement is stuck — look for these two lines in the log:

```
MySQL connection initialized, benchmark result summary will be sent to this database.
added a new run to the MySQL database
```

**Neither line appears.** The stall is in the connection or in the `information_schema` query that checks the tables exist. A `server` pointing at a port that accepts TCP without speaking MySQL (an HTTP proxy, an SSH tunnel to the wrong port) leaves the handshake unanswered.

**Both lines appear and the run stops partway through.** Each query result is written to MySQL as it completes, and the channel carrying results holds only 16, so once an `INSERT` blocks, the queries themselves stop being submitted. Check the server side:

```sql
SHOW PROCESSLIST;
SHOW ENGINE INNODB STATUS;   -- look for a lock wait on pbench_queries or pbench_runs
```

Either way, `kill -QUIT <pid>` (or `Ctrl-\`) dumps every goroutine's stack and names the blocked call outright, which beats guessing.

PBench bounds all three phases — 10 seconds to connect, 60 to read, 60 to write — so a stall becomes an error rather than an indefinite hang. Set `connectTimeoutSeconds`, `readTimeoutSeconds`, or `writeTimeoutSeconds` in `mysql.json` to change them; see [MySQL](Configuring-PBench#mysql). A build predating these has no timeouts at all and will wait forever.

An older build also created the three tables itself, and a `CREATE TABLE` waiting on another session's metadata lock waits for `lock_wait_timeout`, which defaults to a **year**. That was the commonest cause of an indefinite stall before the first query, and it is why the tables are now created by hand.

One thing none of this covers: if the connection fails outright, PBench logs `failed to connect to MySQL for the run recorder` and the benchmark **runs to completion without recording anything**. A run that finishes normally but leaves `pbench_runs` empty is that message, not a hang.

### MySQL fails with `invalid connection`

The connection was abandoned mid-statement, usually right after an `i/o timeout` line from the driver such as:

```
[mysql] packets.go:58 read tcp 10.0.0.5:53927->203.0.113.10:31163: i/o timeout
```

The statement was sent and no reply arrived within `readTimeoutSeconds` (60 by default). A read deadline that fires part-way through a packet leaves the connection out of sync, so the driver discards it rather than retrying — the `i/o timeout` is the cause and `invalid connection` is the consequence.

Since the connection and login already succeeded by this point, the network path and credentials are fine; the server accepted the statement and did not answer it. Look for a lock wait or a saturated server with `SHOW PROCESSLIST`. Raise `readTimeoutSeconds` if the statement is genuinely just slow.

### `this build does not include Snowflake support`

`--engine snowflake` or `--snowflake` was used with a binary built without the `snowflake` build tag, which the released binaries are. Rebuild with `make TAGS=snowflake`. See [Build Tags](Development#build-tags).

### `failed to parse Snowflake private key`

The key at `private_key_path` is not a PKCS#8 PEM key, or it is encrypted and the passphrase is wrong. Convert the key with `openssl pkcs8 -topk8`. If the error text mentions `asn1: structure error`, the file is not PKCS#8 at all — a key whose first line reads `-----BEGIN RSA PRIVATE KEY-----` is PKCS#1 and has to be converted. See [Snowflake](Configuring-PBench#snowflake).

### `the Snowflake private key ... is encrypted, but no passphrase was resolved`

The key file is an `ENCRYPTED PRIVATE KEY` but PBench resolved an empty passphrase. The rest of the message names which setting it looked at and whether it was set. The usual cause is putting the passphrase itself in `private_key_passphrase_env`, which takes the **name of an environment variable**, not its value:

```json
"private_key_passphrase_env": "SNOWFLAKE_PRIVATE_KEY_PASSPHRASE"
```

with `export SNOWFLAKE_PRIVATE_KEY_PASSPHRASE=...` in the shell that runs PBench. Use `private_key_passphrase` instead if you want the passphrase in the config file. Note that `private_key_passphrase_env` naming a variable that *is* exported but empty is reported separately, because an empty passphrase is indistinguishable from no passphrase to the key parser.

### `390144 (08004): JWT token is invalid`

Snowflake accepted the connection but rejected key-pair authentication. The key parsed fine — this is a login failure, not a key problem. Snowflake returns this error for two different causes and will not say which, so PBench appends both to the message along with the fingerprint of the key it signed with.

**The registered public key does not match the private key.** Compare the fingerprint in PBench's error against the account:

```sql
DESC USER <user>;   -- look at RSA_PUBLIC_KEY_FP
```

If they differ (or it is empty), register the public half of the key PBench is using:

```bash
openssl rsa -in rsa_key.p8 -pubout -passin env:SNOWFLAKE_PRIVATE_KEY_PASSPHRASE
```

```sql
ALTER USER <user> SET RSA_PUBLIC_KEY='MIIBIjANBgkq...';   -- body only, no BEGIN/END lines
```

Note that Snowflake supports two slots, `RSA_PUBLIC_KEY` and `RSA_PUBLIC_KEY_2`; a key rotation that filled the second slot leaves a stale key in the first.

**The `user` in the config is not the user Snowflake has.** The JWT's subject is `<ACCOUNT>.<USER>`, and a user that does not exist produces the same error as a bad key. Check the spelling with `SHOW USERS LIKE '<prefix>%'` — a user named `SK.MD` is a different user from `SKMD`. The driver uppercases both account and user for you, so casing alone is never the cause, and it truncates the account at the first dot, so a legacy locator with a region (`xy12345.us-east-1`) still yields the right account name in the JWT.

Two further causes, if both of the above check out: the key is smaller than the 2048-bit minimum Snowflake requires, or the clock on the machine running PBench is off by more than the JWT lifetime (60 seconds by default), which makes every token expire on arrival.

### Snowflake warm runs are suspiciously fast

Snowflake's result cache returns a repeated query without running it. PBench disables it by default, so check that `use_cached_result` has not been set to `true` in the connection config, and that a `params` entry or a stage's `session_params` is not setting `USE_CACHED_RESULT` back on — stage `session_params` take precedence over everything else.