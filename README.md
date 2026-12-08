# Mysql2 (JRuby)

[![CI](https://github.com/kares/mysql2-jruby/actions/workflows/test.yml/badge.svg)](https://github.com/kares/mysql2-jruby/actions/workflows/test.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/kares)

JRuby-native implementation of [mysql2](https://github.com/brianmario/mysql2) backed
by the **MySQL Connector/J** JDBC driver instead of *libmysqlclient*.

**NOTE:** primary goal of this gem is **ActiveRecord compatibility**: letting Rails
applications run on JRuby using Rails's stock `mysql2` adapter completely unmodified; 
rather than replicating every low-level *libmysqlclient* C API feature.

## Setup

**Requirements:** JRuby `>= 9.4`, Java `>= 11`, and MySQL Connector/J `>= 8.4.0`.

To run `ActiveRecord`'s `mysql2` adapter unmodified, gem is published under the 
**`mysql2`** name (as a `-java` variant) in a https://gem.coop namespace:

```ruby
source "https://rubygems.org"

gem "rails", "~> 8.0.0"

# mysql2 -java variant as a drop-in replacement on JRuby
source "https://gem.coop/@kares" do
  gem "mysql2", "~> 0.5", platform: :jruby
end
```
<!--
If the gem is installed under its own name instead (`mysql2-jruby`), require
`mysql2/compat` before ActiveRecord loads the adapter — it registers a `mysql2`
alias so the adapter's `gem "mysql2", "~> 0.5"` resolves:

```ruby
gem "mysql2-jruby", platform: :jruby, require: "mysql2/compat"
```
-->

### Connector/J (Required on the Classpath)

The **MySQL Connector/J** JDBC driver (`com.mysql:mysql-connector-j`, `>= 8.4.0`)
is **not** bundled with the gem and **must be available on the JVM classpath** at runtime.

You can provide the driver in one of the following ways:

1. **via [`jar-dependencies`](https://github.com/jruby/jar-dependencies)** (default gem with JRuby):
   This gem declares `jar com.mysql:mysql-connector-j` in its gemspec `requirements`, and
   `lib/mysql2.rb` invokes `require_jar` automatically if the driver is not already on the classpath.
   Run `lock_jars` in your project to resolve and generate `Jars.lock` (or pin a specific version
   in a `Jarfile`):

   ```sh
   bundle install
   lock_jars
   ```

2. **via `CLASSPATH`, `RUBY_MYSQL2_CONNECTOR_JAR`, or `require`:**
   Place the Connector/J jar on the JVM `CLASSPATH`, `require '/path/to/mysql-connector-j.jar'`
   before `require 'mysql2'`, or point `RUBY_MYSQL2_CONNECTOR_JAR` at the jar file:

   ```sh
   export RUBY_MYSQL2_CONNECTOR_JAR=/path/to/mysql-connector-j-9.7.0.jar
   ```

## Usage

With Rails / ActiveRecord, keep `adapter: mysql2` in `config/database.yml` unchanged. 
Any JDBC-specific `:properties` or `:url` options can also be passed through `database.yml`.

Direct client usage matches `mysql2`:

```ruby
require 'mysql2'
client = Mysql2::Client.new(username: 'root', password: 'r00t', database: 'borg')

client.query("SELECT id, name, created_at FROM users").each do |row|
  row['id']         # => Integer
  row['name']       # => String (UTF-8)
  row['created_at'] # => Time
end
```

Standard `mysql2` connection, SSL, flag, prepared-statement, and query options (`:as`,
`:symbolize_keys`, `:cast`, `:cast_booleans`, `:database_timezone`, `:application_timezone`,
`:cache_rows`) are supported, plus two JDBC escape hatches:

- `:url` — a full JDBC URL used verbatim, overriding host/port/database
- `:properties` — a Hash of Connector/J driver properties passed through to the driver

## Status

CI tests against JRuby 9.4 / 10.x, Java 11 / 21, MySQL 8.0 / 8.4, and Rails 7.2 / 8.0 / 8.1
(see [`.github/workflows/test.yml`](.github/workflows/test.yml)).

| suite | status |
| --- | --- |
| Rails' ActiveRecord suite (`mysql2` adapter) | **~99% passing, 0 failures** across Rails 7.2, 8.0, 8.1 |
| upstream `mysql2` RSpec suite | **0 failures** on JDBC-applicable examples (65 out-of-scope excluded) |
| in-house minitest checks | **0 failures** |

ActiveRecord excludes (in `test/rails/excludes/mysql2/`) are JRuby core issues (e.g. `Marshal`,
`Array#-`, SnakeYAML limits) or tests assuming GIL concurrency, not adapter gaps.

Performance against CRuby + the C `mysql2` gem is tracked in [`benchmark/RESULTS.md`](benchmark/RESULTS.md).
TL;DR (geometric mean, CRuby 4.0.1 vs JRuby 10.1.3.0 / Rails 8.1.4.1): **~1.35x–1.55x** on driver
throughput (with or without CRuby YJIT); in ActiveRecord, **~1.34x** without YJIT and **~0.97x**
overall against CRuby `+YJIT` (where JRuby still leads bulk model loads at **1.1x–1.2x**).

## Limitations

Because this gem runs on top of JDBC rather than *libmysqlclient*, some features from
the C `mysql2` gem either have no JDBC equivalent or behave slightly differently.

### Not supported

- **Async / EventMachine** — `Mysql2::EM` is not provided. The `:async` query option is accepted
  for compatibility, but queries always run synchronously.
- **Streaming** (`stream: true`) — result sets are buffered in memory and can be iterated multiple
  times; single-pass streaming is not implemented yet.
- **Iterating multiple result sets** — `more_results?`, `next_result`, and `store_result` are not
  implemented. Multi-statement queries work (`flags: ["MULTI_STATEMENTS"]` or `set_server_option`),
  returning the first result set and draining the rest (`abandon_results!` is supported for
  ActiveRecord's batch execution).
- **Unix domain sockets** (`:socket`) and **`#socket`** — `:socket` is ignored and Connector/J
  connects over TCP/IP instead; no underlying OS file descriptor is exposed.
- ***libmysqlclient*-only options and APIs** — `:default_file`, `:default_group`, `:secure_auth`,
  and `:connect_attrs` are ignored; `:write_timeout` is validated but has no JDBC analog;
  `#session_track` is not implemented; `#automatic_close` is a no-op stub (the JVM does not support `fork`).

### Behavioral differences

- **`:flags` are mapped to driver properties.** Common flags (`FOUND_ROWS`, `MULTI_STATEMENTS`,
  `SSL`, `SSL_VERIFY_SERVER_CERT`, `COMPRESS`, `INTERACTIVE`) are translated into their Connector/J
  equivalents (use `:local_infile` for `allowLoadLocalInfile`). Other bitmask flags are accepted and
  ignored, and all `Mysql2::Client` flag constants remain defined so existing configs work unchanged.
- **Client-side prepared statements by default.** Connector/J *emulates* prepared statements on
  the client (`useServerPrepStmts=false`), so `Prepared_stmt_count` on the server does not
  increment and bound `Time`/`DateTime` parameters return as `VAR_STRING` unless read from a typed
  table column. Opt into server-side prepared statements with
  `properties: { useServerPrepStmts: "true" }`.
- **In-flight queries cannot be interrupted by `Thread#raise` / `Timeout.timeout`.**
  JRuby cannot preempt a blocking JDBC socket read, so Ruby timeouts only fire after the query
  finishes. Use `:read_timeout` (mapped to JDBC `socketTimeout`) to bound query execution time.
- **Error messages and SQLSTATEs come from Connector/J.** `Mysql2::Error#error_number` still
  reports the MySQL server error code, but client-side failures (such as a dropped connection)
  use Connector/J's wording and SQLSTATE (e.g. `"Communications link failure"` / `08S01`).
- **Server status flags on results** — `query_was_slow` and `no_index_used` are not supported.
- **Thread safety** — unlike the C extension, which raises immediately on concurrent access, thread
  behavior follows Connector/J. Avoid sharing a single `Mysql2::Client` across threads; use a
  connection pool (as ActiveRecord does).
- **SSL / TLS defaults and keystores.** Unlike Connector/J (which defaults to `PREFERRED`), this gem
  defaults to `sslMode=DISABLED` unless SSL options/flags/properties are given, and sets
  `allowPublicKeyRetrieval=true` so local MySQL 8+ TCP connections work out of the box. On untrusted
  networks, enable TLS (e.g. `ssl_mode: :required` / `:verify_identity`) or pass
  `get_server_public_key: false` (optionally with `server_public_key_path:`). `:sslca`, `:sslcapath`,
  `:sslcert`, and `:sslkey` accept standard PEM files as well as `.p12`/`.jks` keystores (compatible
  with `activerecord-jdbc-adapter`); when verifying without `:sslca`, Connector/J uses the JVM's
  default truststore (`cacerts`).

## Build & test

Test tasks default to connecting to MySQL at `127.0.0.1:13306` (`root`/`root`); override with
`MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, and `MYSQL_PASSWORD`.

```sh
jruby -S rake connector   # download Connector/J -> vendor/ (or set RUBY_MYSQL2_CONNECTOR_JAR)
jruby -S rake compile     # -> lib/mysql2.jar
jruby -S rake test        # in-house minitest sanity checks (creates the `test` DB)
```

The upstream `mysql2` spec suite runs out of the `./mysql2` submodule (or `MYSQL2=path`),
with this gem swapped in for the C extension:

```sh
git submodule update --init mysql2
jruby -S rake mysql2:db:build
jruby -S rake mysql2:spec  # SPEC=spec/mysql2/result_spec.rb to limit
```

Rails's own `ActiveRecord` suite runs against a Rails checkout:

```sh
RAILS=../rails jruby -S rake rails:bundle    # once, installs the suite's test deps
RAILS=../rails jruby -S rake rails:db:build  # creates activerecord_unittest{,2}
RAILS=../rails jruby -S rake rails:test      # full suite; TEST=test/cases/... to limit
```

Per-test skips live in `test/rails/excludes/mysql2/` (and `test/mysql2/excludes.txt` for the
upstream spec suite); set `NO_EXCLUDES=true` to run without them.

## Support

For commercial support, invoiced sponsorship, or help with JRuby/Rails upgrades and production
issues, reach out via [kares.org](https://kares.org).

## License

Copyright (c) 2026 Karol Bucek.

This gem's Ruby and Java code is licensed under the
[GNU Lesser General Public License v3.0 or later](LICENSE) (`LGPL-3.0-or-later`),
incorporating the [GNU General Public License v3.0](COPYING); source is included in the gem.

MySQL Connector/J is a separate runtime dependency and is not bundled with this gem.
Oracle distributes its Community edition under GPLv2 with the
[Universal FOSS Exception v1.0](https://oss.oracle.com/licenses/universal-foss-exception/).
The exception permits linking with open-source software distributed with complete
corresponding source under an OSI-approved license, including LGPL 3.0 (or later),
while each part retains its own license.
Connector/J remains subject to its own license and notices!
