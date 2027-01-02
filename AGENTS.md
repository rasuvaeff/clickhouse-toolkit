# AGENTS.md — clickhouse-toolkit

Guidance for AI agents working on this package. Read before changing code.

## What this is

A small, framework-agnostic ClickHouse toolkit (PHP 8.3+): client factory,
migration runner, `yiisoft/data` → parameterized SQL query builder, immutable
`DataReader`, and a batched writer. Built on `simpod/clickhouse-client`. Depends
only on PSR interfaces for HTTP (no concrete client).

Public API is in `src/` (one class per file, `Rasuvaeff\ClickHouseToolkit\`).
`Identifier` is `@internal`; everything else user-facing is marked `@api`.

## Golden rules

1. **Verification is mandatory.** Never claim "done" without a fresh green
   `composer build` AND the integration suite against a real ClickHouse. "Should
   work" / "probably" do not count. Run the commands below and paste real output.
2. **No suppressions.** `@psalm-suppress`, `@phpstan-ignore`, baseline entries are
   not allowed. Fix the root cause (narrow types, restructure). Psalm runs at
   `errorLevel=1`.
3. **Don't widen the SQL-injection surface.** User-supplied values must always be
   bound parameters (`{pN:Type}`); identifiers (table/column/field/type) must go
   through `Identifier::assert()` / `Identifier::assertType()` or the allow-list.
4. **Preserve the public contract.** Pre-1.0 but treat signatures of `@api`
   classes as stable unless the task says otherwise; update README + tests with
   any change.
- **CI steps live in [`rasuvaeff/ci`](https://github.com/rasuvaeff/ci).** The
  workflows here keep the jobs, their names and the PHP matrix, and call
  `rasuvaeff/ci/<action>@v1`. Fix such a step there, not here. Job names are
  required checks and `release.yml` looks them up: do not rename them. Any
  other `uses:` must reference a 40-char commit SHA with a `# vN` comment.
  Verify with `zizmor --persona=auditor .github/`. Steps coupled to this
  package's service container and its env (`Wait for ClickHouse`,
  `Integration tests`) stay in this workflow: `rasuvaeff/ci` has no action for
  service-coupled steps, and its README keeps service containers in the
  package — `yii3-ab-testing-db` runs its database integration locally the
  same way.

## Commands

No PHP/Composer on the host — everything runs in Docker via the `composer:2`
image (which bundles PHP). Run from the package root.

```bash
# Full gate: validate + normalize + require-checker + cs + psalm + testo
docker run --rm -v "$PWD":/app -w /app composer:2 composer build

# Auto-fix code style first if cs fails
docker run --rm -v "$PWD":/app -w /app composer:2 composer cs:fix

# Single tool
docker run --rm -v "$PWD":/app -w /app composer:2 composer psalm
docker run --rm -v "$PWD":/app -w /app composer:2 composer test

# Coverage + mutation testing (with Testo + Infection):
docker run --rm -v "$PWD":/app -w /app composer:2 composer test:coverage
docker run --rm -v "$PWD":/app -w /app composer:2 composer mutation

# After changing composer.json (deps/metadata): refresh lock + re-normalize
docker run --rm -v "$PWD":/app -w /app composer:2 sh -c \
  'git config --global --add safe.directory /app; composer update -q; composer normalize'
```

`composer.lock` is gitignored (library). The `git ... dubious ownership` lines
from cs/normalize are harmless noise.

## Integration tests (real ClickHouse)

`tests/Integration/` is skipped unless `CLICKHOUSE_HOST` is set. CI pins
`clickhouse/clickhouse-server:24.8` — verify locally against the SAME version,
because some SQL (`DateTime64`/`now64`, `uniqExact`, parametric binds) only fails
on a live server, not in unit string-comparison tests.

```bash
docker rm -f ch-test 2>/dev/null
docker run -d --name ch-test -p 8123:8123 -e CLICKHOUSE_PASSWORD=ch_test \
  clickhouse/clickhouse-server:24.8
# wait until ready
for i in $(seq 1 40); do curl -fs -H 'X-ClickHouse-User: default' \
  -H 'X-ClickHouse-Key: ch_test' --data-binary 'SELECT 1' \
  http://127.0.0.1:8123/ | grep -q '^1$' && break; sleep 1; done
# run the suite (host network so the container reaches 127.0.0.1:8123)
docker run --rm --network host -v "$PWD":/app -w /app \
  -e CLICKHOUSE_HOST=127.0.0.1 -e CLICKHOUSE_PASSWORD=ch_test \
  composer:2 vendor/bin/testo --suite=Integration
docker rm -f ch-test
```

## Code style & invariants

- `declare(strict_types=1);` in every file. `final readonly class` by default
  (`ClickHouseDataReader` is `final` only — it is immutable via `clone` in
  `with*` methods, so it cannot be `readonly`).
- `@api` on every public class/interface (psalm flags them unused otherwise).
  `#[\Override]` on interface/parent implementations.
- Psalm's scope is `src/` **plus `tests/Types/`** — the only part of `tests/` it
  reads. Those files never run: they are type-level regressions (a reader
  annotated `ClickHouseDataReader<TypedRow>` whose `read()`/`readOne()` must stay
  `TypedRow` behind a chain of `withX()`). A generic contract has no runtime
  assertion that can protect it, so it lives in the `build` gate this way. Add to
  them when a generic signature changes; keep the rest of `tests/` out of psalm.
- Explicit return/param types; named arguments at call sites are the norm.
- Comments in code: Russian is allowed (project preference); keep them only where
  non-obvious.
- `ClickHouseQueryBuilder`: parameter keys are unique per occurrence (`p0`, `p1`,
  …) — never per field; this is a correctness invariant (repeated fields in
  OR/AND/IN must not collide). Disallowed/unknown *user* filters are **silently
  dropped** (widening) — enforce ACL/tenant constraints with
  `withMandatoryFilter()` (always applied, AND-combined, bypasses the allow-list),
  never via the user filter. `ClickHouseRawFilter` emits raw SQL (trusted; values
  via `{name:Type}` params). Parameter names are isolated at the two merge
  points — `ClickHouseSqlFilterVisitor::buildComposite()` and
  `ClickHouseQueryBuilder::buildWhere()` — through `PlaceholderRemap`: a name
  already collected is renamed `name_0`, `name_1`, … and its `{name:` token is
  rewritten (whole token, one pass). Every fragment a frame returns must
  therefore have its params keyed exactly by the tokens in its SQL; a custom
  `ClickHouseFilterVisitor` owns that invariant for its own composites (#34).
- `SelectQuery` (the statement builder, #45): projections are closed sets —
  `Aggregate` and `Scalar` have **private constructors and no raw-expression
  factory**; keep it that way, a new projection shape is a new named factory
  with identifier validation in the constructor. A conditional aggregate's
  condition goes through `renderFilter()` (same allow-list + params as WHERE),
  and an empty rendered condition **throws** — never let it silently become the
  unconditional aggregate. LIMIT/OFFSET placeholders keep deterministic names
  (`{limit:UInt32}`) so the statement text — and the query log's
  `normalized_query_hash` — stays constant; every fragment merge goes through
  `PlaceholderRemap`. Do not add a JOIN/subquery shape: it cannot be made
  injection-safe by construction, that is the documented raw-SQL escape hatch.
- Migration runner: the bookkeeping table (`_migrations` by default, renamed
  via `$migrationsTable`) is `ReplacingMergeTree(applied_at) ORDER BY name` with
  microsecond `DateTime64(6)`; reads via `argMax` + `uniqExact` conflict
  detection. The name is interpolated into SQL, so the constructor puts it
  through `Identifier::assertPlain()` — a `db.table` form is refused, since the
  backticks wrap the whole string. Tamper-evident (checksum mismatch →
  exception). One SQL statement per file; no naive `;` splitting.

## When you finish

- Update `README.md` for any user-facing change; update `CHANGELOG.md` if releasing.
- Re-run `composer build` and the integration suite; paste the output.
