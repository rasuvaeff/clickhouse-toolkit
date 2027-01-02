# ClickHouse Toolkit

[![Latest Stable Version](https://poser.pugx.org/rasuvaeff/clickhouse-toolkit/v)](https://packagist.org/packages/rasuvaeff/clickhouse-toolkit)
[![Total Downloads](https://poser.pugx.org/rasuvaeff/clickhouse-toolkit/downloads)](https://packagist.org/packages/rasuvaeff/clickhouse-toolkit)
[![Build](https://github.com/rasuvaeff/clickhouse-toolkit/actions/workflows/build.yml/badge.svg)](https://github.com/rasuvaeff/clickhouse-toolkit/actions/workflows/build.yml)
[![Static analysis](https://github.com/rasuvaeff/clickhouse-toolkit/actions/workflows/static-analysis.yml/badge.svg)](https://github.com/rasuvaeff/clickhouse-toolkit/actions/workflows/static-analysis.yml)
[![Psalm level](https://img.shields.io/badge/psalm-level_1-blue.svg)](https://github.com/rasuvaeff/clickhouse-toolkit/actions/workflows/static-analysis.yml)
[![PHP](https://img.shields.io/packagist/dependency-v/rasuvaeff/clickhouse-toolkit/php)](https://packagist.org/packages/rasuvaeff/clickhouse-toolkit)
[![License](https://img.shields.io/badge/license-BSD--3--Clause-blue.svg)](LICENSE.md)

[Русская версия](README.ru.md)

Lightweight, framework-agnostic ClickHouse helpers for PHP applications.

```php
$qb = new ClickHouseQueryBuilder(allowedFields: ['id', 'status'], fieldTypes: ['id' => T::UInt64]);
$where = $qb->buildWhere(new Equals('status', 'active'));
$sql = $qb->buildSelect(table: 'events', where: $where->sql, limit: 20);
```

- **`ClickHouseClientFactory`** + **`ClickHouseConfig`** — build a configured client over any PSR-18 HTTP client (auto-discovered or injected; HTTP/HTTPS).
- **`ClickHouseQueryBuilder`** — turn [`yiisoft/data`](https://github.com/yiisoft/data) filters and sort into safe, parameterized SQL.
- **`ClickHouseFilterVisitor`** + **`ClickHouseSqlFilterVisitor`** — extensible visitor for SQL generation per filter type.
- **`ClickHouseDataReader`** — an immutable `DataReaderInterface` ready for yiisoft/data paginators.
- **`ClickHouseKeysetReader`** — bounded-memory streaming of large result sets via keyset pagination.
- **`ContextClickHouseClient`** — decorator tying every operation to a `rasuvaeff/context` deadline (`max_execution_time` budget, cancel-on-client-close for read-only queries).
- **`ClickHouseBatchWriter`** — buffered, batched inserts.
- **`ClickHouseTableBuilder`** — fluent `CREATE TABLE` DDL.
- **`ClickHousePartitionManager`** — list / drop / detach / attach / move / replace / freeze partitions, clear a column in a partition.
- **`ClickHouseMutationBuilder`** — async `ALTER … UPDATE/DELETE` with mutation tracking.
- **`ClickHouseMigrationRunner`** — idempotent, checksum-verified `*.sql` migrations.
- **`ClickHouseMigrationGenerator`** — creates new migration files with auto-incremented numeric prefixes.
- **`ClickHouseDataType`** — type-name constants and factories for parametric/nested types.

Built on top of [`simpod/clickhouse-client`](https://github.com/simPod/clickhouse-client). The query/reader pieces integrate with the `yiisoft/data` reader abstractions, so they slot naturally into Yii3 admin grids and paginated APIs, but nothing here requires the full framework.

> **Using an AI coding assistant?** [`llms.txt`](llms.txt) is a compact,
> self-contained reference of the whole public API plus copy-paste recipes —
> drop it into the model's context. Contributors: see [`AGENTS.md`](AGENTS.md).
> Projects using the [llm/skills](https://github.com/roxblnfk/skills) Composer
> plugin also get this package's agent skill synced into `.agents/skills/`
> automatically on install.

## Table of contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Components](#components)
  - [Context-aware ClickHouse client](#context-aware-clickhouse-client)
  - [ClickHouseConfig & ClickHouseClientFactory](#clickhouseconfig--clickhouseclientfactory)
  - [ClickHouseQueryBuilder & WhereClause](#clickhousequerybuilder--whereclause)
  - [Select builder: aggregates, `GROUP BY`, `FINAL`](#select-builder-aggregates-group-by-final)
  - [ClickHouseFilterVisitor](#clickhousefiltervisitor)
  - [ClickHouseDataReader](#clickhousedatareader)
  - [ClickHouseKeysetReader](#clickhousekeysetreader)
  - [ClickHouseBatchWriter](#clickhousebatchwriter)
  - [ClickHouseTableBuilder](#clickhousetablebuilder)
  - [ClickHousePartitionManager](#clickhousepartitionmanager)
  - [ClickHouseMutationBuilder](#clickhousemutationbuilder)
  - [ClickHouseMigrationRunner](#clickhousemigrationrunner)
  - [ClickHouseMigrationGenerator & status()](#clickhousemigrationgenerator--status)
  - [Console commands](#console-commands)
  - [ClickHouseDataType](#clickhousedatatype)
  - [Interfaces](#interfaces)
  - [Timezone handling](#timezone-handling)
- [Dependency injection](#dependency-injection)
- [Security notes](#security-notes)
- [What is intentionally not included](#what-is-intentionally-not-included)
- [Examples](#examples)
- [Development](#development)
- [License](#license)

## Requirements

| Requirement | Version |
|-------------|---------|
| PHP         | `8.3 - 8.6`  |
| A PSR-18 HTTP client + PSR-17 factories | any implementation |
| ClickHouse server | tested against 23.x – 26.x over the HTTP interface (port `8123`) |

The toolkit depends on `psr/http-client`, `psr/http-factory`, `psr/http-message`, `psr/log`, `php-http/discovery`, `simpod/clickhouse-client`, `yiisoft/data`, `symfony/console` (for the console commands below) and `rasuvaeff/context` (for the context-aware client below) — but **not** on any concrete HTTP client. It auto-discovers an installed PSR-18 client/PSR-17 factories via [php-http/discovery](https://docs.php-http.org/en/latest/discovery.html), or you can inject your own.

## Installation

```bash
composer require rasuvaeff/clickhouse-toolkit
```

You also need a PSR-18 client and PSR-17 factories if your project doesn't already ship one, e.g.:

```bash
composer require guzzlehttp/guzzle
# or: composer require symfony/http-client nyholm/psr7
```

## Quick start

```php
use Rasuvaeff\ClickHouseToolkit\ClickHouseClientFactory;
use Rasuvaeff\ClickHouseToolkit\ClickHouseConfig;
use Rasuvaeff\ClickHouseToolkit\ClickHouseDataType as T;
use Rasuvaeff\ClickHouseToolkit\ClickHouseQueryBuilder;
use SimPod\ClickHouseClient\Format\JsonEachRow;
use Yiisoft\Data\Reader\Filter\In;
use Yiisoft\Data\Reader\Sort;

// 1. Build a client.
$client = (new ClickHouseClientFactory(new ClickHouseConfig(
    host: 'clickhouse',
    port: 8123,
    database: 'app',
    username: 'default',
    password: '',
)))->create();

// 2. Build a safe, parameterized query from user-supplied filters.
$qb = new ClickHouseQueryBuilder(
    allowedFields: ['id', 'status', 'created_at'],
    fieldTypes: ['id' => T::UInt64, 'created_at' => T::DateTime],
    defaultSort: 'id DESC',
);

$where = $qb->buildWhere(new In('status', ['active', 'pending']));
$orderBy = $qb->buildOrderBy(Sort::only(['created_at'])->withOrder(['created_at' => 'desc']));
$sql = $qb->buildSelect(table: 'events', columns: ['id', 'status'], where: $where->sql, orderBy: $orderBy, limit: 20);

// 3. Execute.
$output = $where->isEmpty()
    ? $client->select($sql, new JsonEachRow())
    : $client->selectWithParams($sql, $where->params, new JsonEachRow());

foreach ($output->data as $row) {
    // ...
}
```

## Components

### Context-aware ClickHouse client

The `ContextClickHouseClient` decorator ships with the package (backed by
[`rasuvaeff/context`](https://packagist.org/packages/rasuvaeff/context), one of
its required dependencies) and connects ClickHouse work to a request or job
deadline:

```php
use Rasuvaeff\ClickHouseToolkit\ContextClickHouseClient;
use Rasuvaeff\Context\Context;
use SimPod\ClickHouseClient\Format\JsonEachRow;

[$context, $controller] = Context::background()->withTimeout(2.0);
$client = new ContextClickHouseClient($clickHouseClient, $context);
$rows = $client->select('SELECT * FROM events', new JsonEachRow());
$controller->cancel();
```

Each operation checks the context before and after the call. The remaining
budget is passed as ClickHouse's `max_execution_time` setting in fractional
seconds (millisecond precision), so the server stops the query when the
budget runs out. A stricter positive `max_execution_time` you pass is kept; a
looser one, or `0` (unlimited), is replaced by the budget.

Every operation also gets `cancel_http_readonly_queries_on_client_close=1`
unless you set it: when the HTTP client gives up and closes the connection,
the server stops a read-only query instead of finishing it for nobody. The
HTTP timeout itself remains the responsibility of the PSR-18 client — without
one, the PHP side waits for the server.

### `ClickHouseConfig` & `ClickHouseClientFactory`

`ClickHouseConfig` holds connection settings; `ClickHouseClientFactory` turns it into a `SimPod\ClickHouseClient\Client\PsrClickHouseClient`. The HTTP client and PSR-17 factories are auto-discovered (or injected). The endpoint is an absolute URI built from the config; authentication and database are sent via `X-ClickHouse-*` headers (an `AuthenticatingHttpClient` decorator), so credentials never appear in the URL.

```php
final readonly class ClickHouseConfig
{
    public function __construct(
        public string $host = '127.0.0.1',
        public int $port = 8123,
        public string $database = 'default',
        public string $username = 'default',
        public string $password = '',
        public bool $secure = false,   // true -> https://
    ) {}

    public function baseUri(): string; // e.g. "http://127.0.0.1:8123"
}
```

```php
use Rasuvaeff\ClickHouseToolkit\ClickHouseClientFactory;
use Rasuvaeff\ClickHouseToolkit\ClickHouseConfig;

// Auto-discovers an installed PSR-18 client + PSR-17 factories:
$client = (new ClickHouseClientFactory(new ClickHouseConfig(
    host: 'ch.internal',
    secure: true,     // https
)))->create();

$client->executeQuery('SELECT 1');
```

To control **timeouts, retries or TLS**, build your own PSR-18 client and inject it (along with the PSR-17 factories you want):

```php
use GuzzleHttp\Client;

$factory = new ClickHouseClientFactory(
    config: new ClickHouseConfig(host: 'ch.internal', secure: true),
    httpClient: new Client(['timeout' => 10.0]),
    // requestFactory / streamFactory / uriFactory are optional (auto-discovered when null)
);
```

### `ClickHouseQueryBuilder` & `WhereClause`

Translates `yiisoft/data` filters and sort into parameterized ClickHouse SQL. The builder is the security boundary: **only fields present in `allowedFields` are emitted** in `WHERE` and `ORDER BY`; anything else is silently dropped. Comparison values become **bound parameters with unique keys** (`p0`, `p1`, …), so the same field may appear multiple times without collisions.

```php
public function __construct(
    private array $allowedFields,            // list<string>
    private array $fieldTypes = [],          // field => ClickHouse type, default "String" (use ClickHouseDataType constants)
    private string $defaultSort = '', // no ORDER BY by default; pass e.g. 'id DESC' for stable pagination
    private ?FilterInterface $mandatoryFilter = null,
    private ?string $serverTimezone = null,  // IANA timezone; DateTime values are converted before formatting
    private ?ClickHouseFilterVisitor $customVisitor = null, // null -> the default visitor; same as withVisitor()
) {}
```

| Method | Returns | Description |
|--------|---------|-------------|
| `buildWhere(?FilterInterface $filter = null)` | `WhereClause` | `{sql, params}`; `sql` is empty when nothing matched. |
| `buildOrderBy(?Sort $sort, array $alsoOrderable = [])` | `string` | ORDER BY fragment (allow-list-checked, plus the extra fields — see the select builder), or `defaultSort`; empty string means no `ORDER BY`. |
| `buildSelect(string $table, array $columns = [], string $where = '', ?string $orderBy = null, ?int $limit = 20, int $offset = 0)` | `string` | `columns` empty → `SELECT *`; empty order → no `ORDER BY`; `limit` null → no LIMIT/OFFSET. |
| `buildCount(string $table, string $where = '')` | `string` | `SELECT count() AS cnt FROM ...`. |
| `buildDistinct(string $table, string $column)` | `string` | `SELECT DISTINCT col FROM ... ORDER BY col`. |
| `select(string $table)` | `SelectQuery` | The full statement builder below — the query builder's allow-list, field types, mandatory filter and visitor all flow into it. |

`WhereClause` is a small DTO: `public string $sql`, `public array $params`, and `isEmpty(): bool`.

**Supported filters**

| `yiisoft/data` filter | Rendered as | Notes |
|-----------------------|-------------|-------|
| `All`                 | empty `WHERE` | |
| `None`                | `0` | matches nothing |
| `Equals`              | `field = {p0:Type}` | |
| `GreaterThan` / `GreaterThanOrEqual` | `field > / >= {p0:Type}` | |
| `LessThan` / `LessThanOrEqual` | `field < / <= {p0:Type}` | |
| `EqualsNull`          | `field IS NULL` | no params |
| `In`                  | `field IN ({p0:Type}, {p1:Type}, …)` | empty values → `0` (match nothing) |
| `Between`             | `field BETWEEN {p0:Type} AND {p1:Type}` | |
| `Like`                | `field ILIKE {p0:String}` (or `LIKE` if `caseSensitive`) | non-string fields are wrapped in `toString(field)`; empty values are dropped; value bound + wildcard-escaped; honours `LikeMode` Contains/StartsWith/EndsWith |
| `Not`                 | `NOT (...)` | dropped if the inner filter is empty |
| `AndX` / `OrX`        | `(a AND/OR b …)` | empty sub-filters skipped |

`DateTimeInterface` values are normalized to `Y-m-d H:i:s`; `bool` to `0/1`.

**Mandatory filters (tenant / owner / ACL)**

The builder is fluent and immutable. `withMandatoryFilter()` attaches an
always-applied filter that is **AND-combined** with the user filter and **bypasses
the allow-list** (its fields need not be in `allowedFields`; identifiers are still
validated). This is the safe way to enforce access constraints — the user filter can
only narrow within it.

```php
$qb = ClickHouseQueryBuilder::create(['id', 'status'], ['id' => T::UInt64])
    ->withMandatoryFilter(new Equals('tenant_id', $tenantId));

$where = $qb->buildWhere($userFilter); // (tenant_id = {p0:...}) AND (<user filter>)
```

**Raw expressions**

`ClickHouseRawFilter` is a `FilterInterface` that emits a raw SQL fragment for things
the typed filters can't express. The SQL is trusted (never from user input); values
go in `$params` using `{name:Type}` placeholders. Names are isolated per filter: a
name already taken in the query — by a sibling raw filter, a builder key (`p0`,
`p1`, …) or the mandatory filter — is renamed to `name_0`, `name_1`, … together
with its `{name:Type}` token, so two raw filters may both use `{v:UInt64}` and both
values stay bound.

```php
use Rasuvaeff\ClickHouseToolkit\ClickHouseRawFilter;

$where = $qb->buildWhere(new ClickHouseRawFilter('toDate(created_at) = {d:Date}', ['d' => '2024-01-01']));
```

**Full read + count cycle**

```php
use Yiisoft\Data\Reader\Filter\AndX;
use Yiisoft\Data\Reader\Filter\Equals;
use Yiisoft\Data\Reader\Filter\GreaterThanOrEqual;

$where = $qb->buildWhere(new AndX(
    new Equals('status', 'active'),
    new GreaterThanOrEqual('user_id', 1000),
));

$selectSql = $qb->buildSelect(table: 'events', columns: ['id', 'status'], where: $where->sql, limit: 50);
$countSql  = $qb->buildCount(table: 'events', where: $where->sql);

$rows  = $client->selectWithParams($selectSql, $where->params, new JsonEachRow())->data;
$total = (int) ($client->selectWithParams($countSql, $where->params, new JsonEachRow())->data[0]['cnt'] ?? 0);
```

### Select builder: aggregates, `GROUP BY`, `FINAL`

`buildSelect()`/`buildCount()`/`buildDistinct()` cover three fixed statement shapes. A typical analytics read needs more, and every consumer used to concatenate the rest of the statement by hand around `WhereClause::$sql` — the exact place where identifier validation stops applying. `SelectQuery` (#45) assembles the whole statement instead:

```php
use Rasuvaeff\ClickHouseToolkit\Aggregate;
use Rasuvaeff\ClickHouseToolkit\Scalar;

$qb = (new ClickHouseQueryBuilder(
    allowedFields: ['status'],
    fieldTypes: ['status' => 'String'],
))->withMandatoryFilter(new Equals('source', 'shop'));

$query = $qb->select(table: 'order_results')
    ->final()                                             // ReplacingMergeTree dedup read
    ->columns('status')
    ->aggregate(Aggregate::count(alias: 'orders'))
    ->aggregate(Aggregate::sum(column: 'amount_cents', alias: 'amount_cents'))
    ->aggregate(Aggregate::countIf(condition: new Equals('status', 'paid'), alias: 'paid_orders'))
    ->groupBy('status')
    ->orderBy(Sort::only(['orders'])->withOrder(['orders' => 'desc']))
    ->limit(20)
    ->build();

// SELECT status, count() AS orders, sum(amount_cents) AS amount_cents,
//        countIf(status = {p1:String}) AS paid_orders
// FROM order_results FINAL WHERE (source = {p0:String}) GROUP BY status
// ORDER BY orders DESC LIMIT {limit:UInt32}
$rows = $client->selectWithParams($query->sql, $query->params, new JsonEachRow())->data;
```

`build()` returns a `ParameterizedQuery` — `public string $sql` plus `public array $params`, the exact arguments of `selectWithParams()`.

The guarantees are the builder's, carried over:

- **Every identifier is validated** — table, columns, GROUP BY fields, and the aliases of aggregates and scalars go through the same `Identifier::assert()` as `buildSelect()`.
- **Projections come from closed sets.** `Aggregate` (`count`, `sum`, `min`, `max`, `avg`, `uniqExact`, and the conditional `countIf`/`sumIf`/`uniqExactIf`) and `Scalar` (`toString`) have private constructors and named factories only — there is no raw-expression factory, so a projection cannot become an injection point.
- **A conditional aggregate takes its condition as a `FilterInterface`** — rendered by the same filter visitor WHERE uses, so the allow-list, the type map and parameter binding all apply. A condition the allow-list drops entirely is an `InvalidArgumentException`, not a silent `countIf()` → `count()` change of meaning.
- **Mandatory filters apply** exactly as in `buildWhere()`: a `withMandatoryFilter()` set on the query builder is AND-combined into every statement.
- **LIMIT/OFFSET are placeholders** (`{limit:UInt32}` / `{offset:UInt32}`, deterministic names), so the statement text stays constant and the ClickHouse query log groups repeated reads under one `normalized_query_hash`. A filter parameter that already owns the name is renamed by `PlaceholderRemap` — the only case where the text moves.
- **ORDER BY accepts the allow-list plus everything the query itself projects or groups by** (aggregate aliases included) — `GROUP BY status ORDER BY status` must not silently lose its ordering because `status` never needed to be filterable. Criteria naming anything else are dropped, as in `buildOrderBy()`. An entirely dropped sort falls back to the builder's `defaultSort`.

| Method | Description |
|--------|-------------|
| `final()` | Appends `FINAL` — the normal read for Replacing/CollapsingMergeTree tables. |
| `columns(string ...$columns)` | Plain column identifiers, validated. |
| `aggregate(Aggregate $aggregate)` | From the closed set above. |
| `scalar(Scalar $scalar)` | `Scalar::toString(column:, alias:)` today. |
| `where(?FilterInterface $filter)` | The user filter, allow-listed; the mandatory filter rides on top. |
| `groupBy(string ...$columns)` | Validated identifiers. |
| `orderBy(?Sort $sort)` | Null (default) emits no `ORDER BY` at all. |
| `limit(?int $limit)` / `offset(int $offset)` | Bound placeholders; offset requires a limit. |
| `build()` | `ParameterizedQuery { sql, params }`. |

**Not included, by design:** `JOIN` and subqueries have no shape that cannot smuggle a raw expression, so they stay in a hand-written constant skeleton with every value bound as `{name:Type}` — trusted code only. `HAVING` over aggregate results is not expressible yet; the same closed-set reasoning will apply when it is.

### `ClickHouseFilterVisitor`

The query builder delegates SQL generation to a visitor. `ClickHouseFilterVisitor` is the interface with a `visit*()` method per filter type; `ClickHouseSqlFilterVisitor` is the default implementation. Use `dispatch(FilterInterface $filter, int &$index, bool $trusted)` to route any filter to the right method.

Implement `ClickHouseFilterVisitor` and inject via `withVisitor()` to customise SQL generation:

```php
use Rasuvaeff\ClickHouseToolkit\ClickHouseFilterVisitor;
use Rasuvaeff\ClickHouseToolkit\ClickHouseQueryBuilder;

$qb = ClickHouseQueryBuilder::create(['id'], ['id' => 'UInt64'])
    ->withVisitor(new MyCustomVisitor());
```

### `ClickHouseDataReader`

An immutable `Yiisoft\Data\Reader\DataReaderInterface` backed by a ClickHouse table. Filtering, sorting and pagination are delegated to the query builder; rows are mapped to your value type by a supplied mapper. It plugs straight into yiisoft/data paginators (`OffsetPaginator`, `KeysetPaginator`).

```php
use Rasuvaeff\ClickHouseToolkit\ClickHouseDataReader;
use Rasuvaeff\ClickHouseToolkit\ClickHouseDataType as T;
use Rasuvaeff\ClickHouseToolkit\ClickHouseQueryBuilder;
use Yiisoft\Data\Reader\Filter\Equals;
use Yiisoft\Data\Reader\Sort;

$reader = new ClickHouseDataReader(
    client: $client,
    table: 'events',
    queryBuilder: new ClickHouseQueryBuilder(
        allowedFields: ['id', 'type', 'created_at'],
    fieldTypes: ['id' => T::UInt64, 'created_at' => T::DateTime],
        defaultSort: 'id DESC',
    ),
    mapper: static fn (array $row): array => ['id' => (int) $row['id'], 'type' => (string) $row['type']],
    columns: ['id', 'type'],
);

$page = $reader
    ->withFilter(new Equals('type', 'click'))
    ->withSort(Sort::only(['id'])->withOrder(['id' => 'desc']))
    ->withLimit(20)
    ->withOffset(40);

$total = $page->count();   // ignores limit/offset
$rows  = $page->read();    // mapped values
```

Implements `read()`, `readOne()`, `count()`, `getIterator()`, and the immutable `withFilter/withSort/withLimit/withOffset` (+ getters). With no limit set, `read()` omits `LIMIT` and returns the full result.

The reader is generic in the mapper's return type, and every `withX()` carries that type over — annotate the reader once and `read()`/`readOne()` stay typed behind any chain of them, with no `@var` at the call site:

```php
/** @var ClickHouseDataReader<EventRow> $reader */
$reader = new ClickHouseDataReader(/* … */ mapper: static fn (array $row): EventRow => new EventRow((int) $row['id']));

$reader->withFilter(new Equals('id', 1))->readOne(); // EventRow|null
$reader->withLimit(20)->read();                      // list<EventRow>
```

> `read()` / `getIterator()` materialize the whole result in memory. To iterate a large result set with bounded memory, use `ClickHouseKeysetReader` below.

### `ClickHouseKeysetReader`

Streams a large result set with **bounded memory** using keyset (seek) pagination. Each page is a normal query — `WHERE <key> > <last-seen> ORDER BY <key> LIMIT <pageSize>` — so the whole result is never loaded at once and, unlike `LIMIT/OFFSET`, deep pages stay cheap (a primary-index range scan instead of skipping rows). The query builder's mandatory (tenant/ACL) filter and the allow-list apply on every page.

```php
use Rasuvaeff\ClickHouseToolkit\ClickHouseKeysetReader;
use Rasuvaeff\ClickHouseToolkit\ClickHouseQueryBuilder;
use Rasuvaeff\ClickHouseToolkit\ClickHouseDataType as T;
use Yiisoft\Data\Reader\Filter\Equals;

$reader = new ClickHouseKeysetReader(
    client: $client,
    table: 'events',
    queryBuilder: new ClickHouseQueryBuilder(
        allowedFields: ['id', 'status'],
        fieldTypes: ['id' => T::UInt64],
    ),
    mapper: static fn (array $row): int => (int) $row['id'],
    keyColumns: ['id' => T::UInt64],   // ordered map column => ClickHouse type
    columns: ['id', 'status'],          // key columns are added automatically
    pageSize: 1000,
    filter: new Equals('status', 'active'),
);

foreach ($reader->stream() as $id) {   // one page in memory at a time
    // ...
}
```

The key columns **must form a unique, ascending total order** — for a non-unique sort column add a unique tie-breaker, expressed as a column tuple compared with ClickHouse tuple comparison:

```php
keyColumns: ['created_at' => T::DateTime, 'id' => T::UInt64],
// boundary: (created_at, id) > ({ck0:DateTime}, {ck1:UInt64})
```

Otherwise rows sharing a boundary key can be skipped. Key columns must be non-nullable. Boundary parameters are named `ck0`, `ck1`, …; a base filter that uses the same names is renamed on merge, like any other clash.

### `ClickHouseBatchWriter`

Buffers rows and inserts them in fixed-size batches. Each row is projected onto the declared columns (extra keys dropped, missing keys → `null`), so loosely-shaped associative rows are fine. Failures are wrapped in `ClickHouseWriteException`.

```php
use Rasuvaeff\ClickHouseToolkit\ClickHouseBatchWriter;

$writer = new ClickHouseBatchWriter(
    client: $client,
    table: 'events',
    columns: ['id', 'type', 'user_id', 'created_at'],
    batchSize: 1000,
);

$writer->write($rows); // $rows: iterable<array<string, mixed>> — a generator keeps memory flat
```

Implements `ClickHouseWriterInterface` (`write(iterable $rows): void`).

For high-throughput ingestion, pass ClickHouse query `settings` — they are
applied to every batch `INSERT`. For example, offload buffering to the server
with [async inserts](https://clickhouse.com/docs/en/optimize/asynchronous-inserts):

```php
$writer = new ClickHouseBatchWriter(
    client: $client,
    table: 'events',
    columns: ['id', 'type', 'user_id', 'created_at'],
    batchSize: 10_000,
    settings: ['async_insert' => 1, 'wait_for_async_insert' => 0],
);
```

### `ClickHouseTableBuilder`

Fluent `CREATE TABLE` builder. `build()` returns the SQL; `execute()` runs it via
the client. The table name and column names are validated identifiers; column
types, the engine, and the ORDER BY / PARTITION BY / PRIMARY KEY expressions are
emitted verbatim — DDL is developer-authored, so keep them trusted.

```php
use Rasuvaeff\ClickHouseToolkit\ClickHouseDataType as T;
use Rasuvaeff\ClickHouseToolkit\ClickHouseTableBuilder;

ClickHouseTableBuilder::create($client, 'events')
    ->ifNotExists()
    ->column('id', T::UInt64)
    ->column('created_at', T::DateTime)
    ->engine('MergeTree()')
    ->partitionBy('toYYYYMM(created_at)')
    ->primaryKey('id')
    ->orderBy('(id, created_at)')
    ->execute();
```

`build()`/`execute()` throw if no columns or no engine were set.

### `ClickHousePartitionManager`

Manages MergeTree partitions through `ALTER TABLE … PARTITION`. Partition
operations can't use bound parameters, so a partition is addressed by its **id**
(from `getPartitions()`) and emitted as an escaped `PARTITION ID '…'`; table and
column names are validated identifiers.

```php
use Rasuvaeff\ClickHouseToolkit\ClickHousePartitionManager;

$pm = new ClickHousePartitionManager($client);

foreach ($pm->getPartitions('events') as $p) {
    // ['partition' => '202401', 'partition_id' => '202401', 'rows' => 12345, 'bytes' => 987654]
}

$pm->dropPartition('events', '202401');
$pm->detachPartition('events', '202401');
$pm->attachPartition('events', '202401');
$pm->freezePartition('events', '202401');
$pm->clearColumnInPartition('events', '202401', 'payload');
$pm->movePartition('events', 'events_archive', '202401');     // MOVE … TO TABLE
$pm->replacePartition('events', 'events_mirror', '202401');   // REPLACE … FROM
```

### `ClickHouseMutationBuilder`

Submits and tracks mutations — `ALTER TABLE … UPDATE/DELETE`, the only way to
modify or delete existing rows. Mutations are asynchronous. The `$set` and
`$condition` fragments are trusted (developer-authored); pass user values as
bound `{name:Type}` parameters (ClickHouse supports parameters in `ALTER`).

```php
use Rasuvaeff\ClickHouseToolkit\ClickHouseMutationBuilder;

$mb = new ClickHouseMutationBuilder($client);

$mb->update('events', 'status = {st:String}', 'id = {id:UInt64}', ['st' => 'archived', 'id' => 42]);
$mb->delete('events', 'created_at < {cutoff:DateTime}', ['cutoff' => '2023-01-01 00:00:00']);

$mb->waitForMutations('events', timeout: 30.0); // poll system.mutations until done -> bool

foreach ($mb->getMutations('events') as $m) {
    // ['mutation_id' => '...', 'command' => '...', 'is_done' => true, 'parts_to_do' => 0, 'latest_fail_reason' => '']
}

$mb->killMutation('events', $mutationId);
```

### `ClickHouseMigrationRunner`

Applies `*.sql` files from a directory in filename order, recording each applied file with a **content checksum** in a bookkeeping table (`_migrations` by default).

- **Idempotent** — already-applied files are skipped.
- **Tamper-evident** — if an already-applied file's contents changed, a `ClickHouseMigrationException` is thrown instead of silently diverging.
- **One statement per file** — contents are sent as a single query (no naive `;` splitting).
- **Optional PSR-3 logging** — pass a `LoggerInterface` to log applied/skipped files.
- **Parameterisable** — `{{key}}` tokens are replaced from `$placeholders` before the file is hashed and executed, so a package can ship DDL whose table names the application configures. An unresolved token is an error, not a query sent to the server.
- **Relocatable bookkeeping** — `$migrationsTable` renames the tracking table itself.
- **Fail-fast on the directory** — a `migrationsPath` that does not exist (or is not a directory) raises a `ClickHouseMigrationException` naming the path. `glob()` returns an empty list for a mistyped path exactly as it does for an empty directory, so without this check a wrong path on one environment reported "nothing to apply" and left the schema uncreated; the first failure surfaced later, on a query against a table that was never made.

```php
use Rasuvaeff\ClickHouseToolkit\ClickHouseMigrationRunner;

$runner = new ClickHouseMigrationRunner(
    client: $client,
    migrationsPath: __DIR__ . '/migrations',
    logger: $logger, // optional PSR-3
    placeholders: ['events_table' => 'my_events'], // optional; replaces {{events_table}}
    migrationsTable: '_migrations', // optional; the bookkeeping table
);

$applied = $runner->run(); // list<string> of files applied this call
```

#### Choosing the bookkeeping table

Two situations need a name other than the default:

- **Adopting the runner where `_migrations` already exists** with a different
  schema — a home-grown `(name, applied_at)` table, say. The runner's own
  `CREATE TABLE IF NOT EXISTS` finds the table and does nothing, then the first
  read fails on the missing `checksum` column. That happens *before* any
  migration file is read, so the repair cannot ship as a migration. Point the
  runner at a fresh name instead, let it re-apply the (idempotent) migrations,
  and drop the old table whenever convenient.
- **Two applications sharing one ClickHouse database** — give each its own
  bookkeeping table.

The name is interpolated into SQL, not bound, so it must be a plain identifier
(`/^[A-Za-z_]\w*\z/`); anything else throws an `InvalidArgumentException` from
the constructor. A db-qualified `analytics._migrations` is refused as well: the
backticks wrap the whole string, so it would name one table containing a dot.
Select the database on the client instead.

The checksum covers the **resolved** SQL, not the raw file. Two consequences,
both deliberate:

- switching a shipped migration from a literal name to `{{placeholder}}` is
  invisible to installations using the default value — the resolved text is
  byte-identical to what they applied;
- changing a value *after* a migration has been applied is reported as a
  divergence instead of quietly creating a second table. Create the new table
  yourself, or drop the bookkeeping row, then re-run.

Placeholder values are interpolated verbatim into DDL. They come from your
configuration, not from user input — validate them with `Identifier::assertPlain()`
if they can ever originate elsewhere.

Tracking table (created automatically, named by `$migrationsTable`):

```sql
CREATE TABLE IF NOT EXISTS `_migrations` (
    name String, checksum String, applied_at DateTime64(6) DEFAULT now64(6)
) ENGINE = ReplacingMergeTree(applied_at) ORDER BY name
```

Name files so lexicographic order equals execution order, e.g. `001_create_events.sql`, `002_add_index.sql`.

> **Concurrency & partial failure.** ClickHouse has no transactions and the runner uses no distributed lock: the applied-list is read, then each file is executed and recorded separately. Two runners started at once may both run the same pending file, and if a file's DDL succeeds but the bookkeeping insert does not, the next run repeats it. Run migrations from a single deploy step, prefer idempotent DDL (`CREATE TABLE IF NOT EXISTS`, `ALTER TABLE ... ADD COLUMN IF NOT EXISTS`), and wrap `run()` in an external lock if you need stronger guarantees.

### `ClickHouseMigrationGenerator` & `status()`

Two helpers that round out the migration workflow:

- **`ClickHouseMigrationGenerator`** creates a new migration file with the next sequential numeric prefix. It is a plain filesystem helper — no ClickHouse client required.
- **`ClickHouseMigrationRunner::status()`** reports the state of every migration file relative to the bookkeeping table.

```php
use Rasuvaeff\ClickHouseToolkit\ClickHouseMigrationGenerator;

$generator = new ClickHouseMigrationGenerator(__DIR__ . '/migrations');

$path = $generator->generate('add events index');
// Creates migrations/003_add_events_index.sql (003 = highest existing prefix + 1)
// with a header comment; write your DDL below the header.
```

The description is sanitised to a slug (lowercase, non-alphanumeric runs collapse to `_`, trimmed). Prefix width matches the widest existing one and grows past `999` (`999` → `1000`).

```php
use Rasuvaeff\ClickHouseToolkit\ClickHouseMigrationState;

$statuses = $runner->status(); // list<ClickHouseMigrationStatus>, sorted by name

foreach ($statuses as $status) {
    // $status->name       — '001_create_events.sql'
    // $status->state      — ClickHouseMigrationState::Applied
    // $status->checksum   — sha1 of the current file (null for Missing)
    // $status->appliedAt  — stored applied_at string (null for Pending)
}
```

| State | Meaning |
|---|---|
| `Applied` | File exists, checksum matches the stored one. |
| `Pending` | File exists, not recorded in the bookkeeping table yet. |
| `Missing` | Recorded in the bookkeeping table, but the source file was removed. |
| `Diverged` | File exists and was recorded, but the checksum no longer matches (or conflicting checksums were recorded). |

Unlike `run()`, `status()` never throws on divergence — it surfaces the anomaly through the `Diverged` state.

### Console commands

Three Symfony Console commands wrap the migration API for CLI use. They live in `Rasuvaeff\ClickHouseToolkit\Command` and require `symfony/console` (^7.2, listed in `require`).

| Command | Wraps | Description |
|---|---|---|
| `clickhouse:migrations:generate <description>` | `ClickHouseMigrationGenerator::generate()` | Creates `NNN_description.sql` with the next prefix. Exit `2` on invalid description, `1` on filesystem failure. |
| `clickhouse:migrations:status` | `ClickHouseMigrationRunner::status()` | Prints a table of migrations + state counts. Exit `1` when any `Missing` or `Diverged` exists. |
| `clickhouse:migrations:migrate` | `ClickHouseMigrationRunner::run()` + `status()` | Applies pending migrations, one line per file. Idempotent. Warns about recorded migrations whose file is gone from disk, and still exits `0` — see below. |

> **Why `migrate` warns where `status` fails.** `run()` walks the files on disk, so a
> record whose file was deleted is invisible to it: `status` reported `1 missing` while
> `migrate` reported an up-to-date schema in the same state. `migrate` now reads the
> status after applying and names those records — but still exits `0`, because its job is
> applying what is pending, and a deleted file is not a reason to fail a deploy. Use
> `clickhouse:migrations:status` as the gate: that one exits `1` on `Missing` or `Diverged`.

Register them in your Symfony Console `Application`:

```php
use Rasuvaeff\ClickHouseToolkit\ClickHouseMigrationGenerator;
use Rasuvaeff\ClickHouseToolkit\ClickHouseMigrationRunner;
use Rasuvaeff\ClickHouseToolkit\Command\ClickHouseMigrationsGenerateCommand;
use Rasuvaeff\ClickHouseToolkit\Command\ClickHouseMigrationsRunCommand;
use Rasuvaeff\ClickHouseToolkit\Command\ClickHouseMigrationsStatusCommand;
use Symfony\Component\Console\Application;

$application = new Application('clickhouse-migrations');
$application->addCommands([
    new ClickHouseMigrationsGenerateCommand(new ClickHouseMigrationGenerator($migrationsPath)),
    new ClickHouseMigrationsStatusCommand($runner),
    new ClickHouseMigrationsRunCommand($runner),
]);
$application->run();
```

A runnable wiring example is in [`examples/console-application.php`](examples/console-application.php).

To wire the API directly into Yii3, Symfony or Laravel (container binding + your
own console command), see [`examples/framework-integrations.md`](examples/framework-integrations.md).

### `ClickHouseDataType`

Type-name constants and factories so type definitions are self-documenting and
typo-proof. Types are plain strings, usable anywhere one is expected
(`ClickHouseTableBuilder` columns, `ClickHouseQueryBuilder` field types).

```php
use Rasuvaeff\ClickHouseToolkit\ClickHouseDataType as T;

T::UInt64;                                  // 'UInt64'
T::nullable(T::String);                     // 'Nullable(String)'
T::array(T::nullable(T::String));           // 'Array(Nullable(String))'
T::map(T::String, T::UInt64);               // 'Map(String, UInt64)'
T::decimal(10, 2);                          // 'Decimal(10, 2)'
T::dateTime64(3, 'UTC');                    // "DateTime64(3, 'UTC')"
T::enum8(['active' => 1, 'inactive' => 2]); // "Enum8('active' = 1, 'inactive' = 2)"
```

Composite types (Enum, timezone-qualified DateTime) are for column definitions,
not query-parameter types.

### Interfaces

| Interface | Method(s) | Purpose |
|-----------|-----------|---------|
| `ClickHouseMigrationRunnerInterface` | `run(): list<string>` | Implemented by `ClickHouseMigrationRunner`. |
| `ClickHouseWriterInterface` | `write(iterable $rows): void` | Implemented by `ClickHouseBatchWriter`. |
| `ClickHouseReaderInterface` | `findByFilters(...)`, `countByFilters(...)` | A simpler reader contract than `DataReaderInterface`; implement it per table when you don't need the full reader (see [`examples/EventReader.php`](examples/EventReader.php)). |
| `ClickHouseFilterVisitor` | `visit*()` per filter type | SQL generation for each filter type. Implemented by `ClickHouseSqlFilterVisitor`. Inject a custom implementation via `withVisitor()`. |

### Timezone handling

`ClickHouseQueryBuilder` accepts an optional `serverTimezone` (IANA name, e.g. `"UTC"`, `"Europe/Moscow"`). When set, `DateTimeInterface` filter values are converted to that timezone before being formatted as `Y-m-d H:i:s`. This applies to filters whose value is a `DateTimeInterface` object (`Equals`, comparisons, `Between`); `In` values are scalar/string values and are passed as provided. Without `serverTimezone`, the object's own timezone is used (backward compatible).

```php
$qb = new ClickHouseQueryBuilder(
    allowedFields: ['created_at'],
    fieldTypes: ['created_at' => T::DateTime],
    serverTimezone: 'UTC',
);

// A DateTimeImmutable in Europe/Moscow (+03:00) will be formatted as UTC.
$where = $qb->buildWhere(new Equals('created_at', new \DateTimeImmutable('2024-06-15 15:00:00+03:00')));
// params: ['p0' => '2024-06-15 12:00:00']
```

Fluent: `$qb->withServerTimezone('UTC')` returns a new instance.

## Dependency injection

Any PSR-11 container works. Example using Yiisoft DI definitions (Yii3):

```php
use Rasuvaeff\ClickHouseToolkit\ClickHouseClientFactory;
use Rasuvaeff\ClickHouseToolkit\ClickHouseConfig;
use Rasuvaeff\ClickHouseToolkit\ClickHouseMigrationRunner;
use Rasuvaeff\ClickHouseToolkit\ClickHouseMigrationRunnerInterface;
use SimPod\ClickHouseClient\Client\ClickHouseClient;
use SimPod\ClickHouseClient\Client\PsrClickHouseClient;

return [
    ClickHouseConfig::class => static fn (): ClickHouseConfig => new ClickHouseConfig(
        host: $_ENV['CLICKHOUSE_HOST'] ?? 'clickhouse',
        port: (int) ($_ENV['CLICKHOUSE_PORT'] ?? 8123),
        database: $_ENV['CLICKHOUSE_DB'] ?? 'app',
        username: $_ENV['CLICKHOUSE_USER'] ?? 'default',
        password: $_ENV['CLICKHOUSE_PASSWORD'] ?? '',
    ),

    PsrClickHouseClient::class => static fn (ClickHouseClientFactory $f): PsrClickHouseClient => $f->create(),
    ClickHouseClient::class => PsrClickHouseClient::class, // toolkit classes type-hint the interface

    ClickHouseMigrationRunnerInterface::class => static fn (ClickHouseClient $client): ClickHouseMigrationRunner => new ClickHouseMigrationRunner(
        client: $client,
        migrationsPath: dirname(__DIR__) . '/resources/clickhouse-migrations',
    ),
];
```

See [`examples/di-container.php`](examples/di-container.php) for a runnable plain-PHP container wiring.

## Security notes

- **Allow-list enforcement.** `ClickHouseQueryBuilder` only emits allow-listed fields in `WHERE` and `ORDER BY` (each `allowedFields` entry is validated as an identifier at construction). Pass user-controlled filter/sort objects straight through — unknown fields are dropped.
- **Disallowed user filters are silently dropped** (widening, not narrowing). For mandatory tenant/owner/ACL constraints do **not** rely on user filters — use `withMandatoryFilter()`, which is always applied and AND-combined so the user filter can only narrow within it.
- **Bound parameters.** All comparison/`In`/`Between`/`Like` values are passed as ClickHouse bound parameters (`{pN:Type}`) with unique keys; values are never concatenated into SQL.
- **`Like` escaping.** `Like` values are wildcard-escaped (`addcslashes($value, '%_\\')`) and bound as a parameter — the quote is not escaped (it lives in the parameter, not the SQL). Empty `Like` values are dropped. Non-string fields are compared as `toString(field) LIKE/ILIKE {pN:String}` so user filters cannot make ClickHouse reject numeric/date columns.
- **Table/column names** passed to `buildSelect`/`buildCount`/`buildDistinct` and the `columns` projection are **not** escaped, but they are **validated** as plain SQL identifiers (`db.table` allowed); a malformed identifier throws `InvalidArgumentException`. Still pass trusted, plain identifiers — the validator rejects raw expressions (`toDate(x) AS d`), so build those yourself.
- **Pagination.** `buildSelect` rejects negative `limit`/`offset` with `InvalidArgumentException`.
- **`orderBy`** passed to `buildSelect`, and the constructor's non-empty `defaultSort`, are trusted raw ORDER BY fragments — **not** validated. Use `buildOrderBy()` output (allow-list-checked) or a hard-coded constant; never build them from untrusted input. The default `defaultSort` is empty, so generic builders do not assume an `id` column; set one explicitly for stable pagination.
- **`fieldTypes`** type tokens are validated (allowing parametric types like `Array(Nullable(String))`) so they can't break out of the `{name:Type}` placeholder. They are developer configuration, not user input.
- **Credentials** travel in `X-ClickHouse-*` headers, not the URL.

## What is intentionally not included

- Concrete readers/writers for specific tables (row shapes are app-specific — use `ClickHouseDataReader` with a mapper, or implement `ClickHouseReaderInterface`).
- Migration rollback / down-migrations. ClickHouse DDL (`ALTER ... DELETE`) is often irreversible, so rollback creates a false sense of safety. Use forward-fix migrations with idempotent DDL instead.
- Connection pooling or retries. Inject your own PSR-18 client (see [Quick start](#quick-start)) if you need timeouts, retry policies or circuit breakers.
- Framework bootloaders/service providers (wire it in your app — see [Dependency injection](#dependency-injection)).

## Examples

Runnable, self-contained examples live in [`examples/`](examples/):

| File | Server? | Shows |
|------|:-------:|-------|
| [`query-builder.php`](examples/query-builder.php) | no | Every supported filter/sort/select/count/distinct — prints the generated SQL. |
| [`di-container.php`](examples/di-container.php) | no | Wiring the toolkit into a PSR-11 container. |
| [`client.php`](examples/client.php) | yes | Building a client and running a query. |
| [`run-migrations.php`](examples/run-migrations.php) + [`migrations/`](examples/migrations) | yes | Applying `*.sql` migrations idempotently. |
| [`generate-migration.php`](examples/generate-migration.php) | no | Creating a new migration file with `ClickHouseMigrationGenerator`. |
| [`migrations-status.php`](examples/migrations-status.php) | yes | Reporting migration state via `ClickHouseMigrationRunner::status()`. |
| [`console-application.php`](examples/console-application.php) | yes | Wiring the three Symfony Console commands into an `Application`. |
| [`batch-writer.php`](examples/batch-writer.php) | yes | Batched inserts via `ClickHouseBatchWriter`. |
| [`reader.php`](examples/reader.php) + [`EventReader.php`](examples/EventReader.php) | yes | A `ClickHouseReaderInterface` implementation with row mapping. |
| [`data-reader.php`](examples/data-reader.php) | yes | Immutable `ClickHouseDataReader` (paginator-ready). |

See [`examples/README.md`](examples/README.md) for how to run them.

## Development

```bash
composer install
composer build       # validate + normalize + require-checker + cs + psalm + testo
composer test        # testo, the Unit suite (Integration runs separately, see below)
composer cs:fix      # apply php-cs-fixer
composer psalm       # static analysis (errorLevel=1)
```

Integration tests in `tests/Integration/` run end-to-end against a real server and are skipped unless `CLICKHOUSE_HOST` is set:

```bash
CLICKHOUSE_HOST=127.0.0.1 CLICKHOUSE_PASSWORD=… vendor/bin/testo --suite=Integration
```

CI runs `composer build` on PHP 8.3, 8.4 and 8.5; on 8.6 the same gate runs without cs and require-checker (both tools do not support 8.6 yet). On every version it then runs the Integration suite against a ClickHouse service container.

## License

BSD-3-Clause. See [LICENSE.md](LICENSE.md).
