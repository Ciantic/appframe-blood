# `appframe` TODO

Adapted from `/home/jarppa/projects/rust/app-frame/`.

## Models, types, and metadata
- [x] Define schema models in Blood structs representing `table`, read-only `subquery`, `view`, or reusable `fragment` (spliced in with `flatten`)
- [x] Reusable value types (`DbType`) carrying SQL column types and optional defaults (explicit opt-in `inherit_default: true` so FK columns don't accidentally inherit PK defaults)
- [x] Multi-dialect declarations with paired per-backend SQL types, defaults, subquery/view SQL, and generated column expressions (`virtual_pg` / `virtual_sqlite`)
- [x] Column roles: `primary_key` (single or composite), `version` (optimistic locking), `created_at`, `updated_at`, `tenant` (multi-tenant scoping), and `auto_increment` (`.ByDefault` / `.Always`), with table auto-inference and `: none` opt-out
- [x] Constraints and DDL metadata: `unique` (field or composite), non-unique `index`, `generated` virtual columns, `readonly` columns, `spec: """..."""` comptime DSL, and triggers (`pg_triggers` / `sqlite_triggers` in `@appframe.Model`)

## Foreign keys, relations, and navigation
- [x] Define type-safe foreign keys on models (with optional `scope` for tenant-scoped composite FKs and `on_delete` / `on_update` actions)
- [x] Define named relations with `target`, `cardinality` (`One`, `OptionalOne`, `Many`), `local_keys` / `target_keys`, and `includable` flag
- [x] Generate navigation properties with `<Model>.relations()` and resolve typed includes through `QueryGraph`
- [ ] Derive inverse relations by swapping the declared join keys and validating both endpoints

## Queryability and generated CRUD types
- [x] Enforce per-column `query_ops` and `orderable` through generated field handles and database value validation
- [x] Parse and encode SDK queries with projections, reference and collection includes, filter groups, sorting, pagination and configurable limits
- [x] Decode the HTTP `q` parameter as JSON or Base64, with a default page size and model-specific operand validation
- [x] Generate companion types from model annotations via `@derive` / `std.meta` (`appframe.Table`, `appframe.Query`, `appframe.Insert`, `appframe.Patch`, `appframe.Delete`):
  - [x] Selectable column enum (`<Model>.Column`) and `<Model>.Select` (using `appframe.Selected<T>`)
  - [x] `<Model>.Insert` (required `T` vs optional `Option<T>` for nullable/defaulted columns; omits `readonly`/generated columns)
  - [x] `<Model>.Patch` (using `std.FieldPatch<T>`: missing = `.Unchanged`, `null` = `.Clear`, value = `.Set`; carries PK/`tenant`/`version`)
  - [x] `<Model>.Key` and `<Model>.Delete` (key struct and guarded/versioned delete struct)
  - [x] Typed query builder (`<Model>.query()`, `<Model>.fields()`) sharing a query tree with the wire parser

## Query planning and SQL rendering
- [x] Render standalone queries with `TypedQuery.render(dialect)` and return SQL plus ordered, typed parameters
- [x] Render tables, views and dialect-specific subqueries with explicit projections, quoted identifiers and bound filters, limits and offsets
- [x] Recheck typed builder inputs against column allowlists, operand codecs and query limits during rendering
- [x] Append missing tiebreakers or primary keys and specify null ordering for nullable sort columns
- [x] Render dialect-specific text patterns, list membership and array filters, including SQLite JSON arrays
- [x] Compare and sort SQLite text-backed `numeric(p,s)` fields as scaled integers for declared precision up to 18 digits
- [x] Plan nested queries with `QueryGraph.plan(query, dialect)`, retaining permissions and separating requested columns from hidden join keys
- [x] Apply the default root page size and use partitioned row numbers for per-parent collection limits and offsets
- [x] Bind single and composite keys with `PlannedInclude.batches(keys)`, skipping nulls and duplicates, using PostgreSQL arrays or SQLite batches within a parameter budget
- [x] Exercise generated root and paged child statements against in-memory `bsqlite` in the Todo tests
- [ ] Automate the cross-dialect invoice tests against PostgreSQL and SQLite, including large decimals, arrays, nullable ordering and multi-tenant pages
- [ ] Define handling for higher-precision decimals and Unicode case-insensitive matching across backends

## Query execution and routes
- [x] Add SQLite adapter (`appframe_sqlite`) that binds `SqlParam` values and decodes model primitives, including UUIDs, timestamps, decimals, arrays and blobs (PostgreSQL adapter pending)
- [x] Bind typed filters and mutation inputs and decode `DbType` wrappers without round trips through JSON text
- [x] Generate full-row (`FromRow`) and `<Model>.Select` (`FromSelectRow`) decoders that distinguish omitted fields from SQL NULL and report malformed rows
- [x] Execute root and child statements in one consistent database session (`DbSession` / `QueryPlan.execute` / `execute_typed`), collect join keys and assemble nested projections without exposing hidden columns
- [x] [Project and decode nested DTOs](appframe/Projections.md) with `@derive(appframe.Dto)`, `QueryGraph.project`, `ProjectedRow.decode` and `execute_into` on trusted and authorized plans
- [x] Check `One` and `OptionalOne` cardinalities, preserve collection order and return empty collections for missing children
- [x] Check root and nested permissions before executing user queries with `QueryGraph.authorize` and an application-provided `QueryAuthorizer`
- [x] Bind the authenticated tenant on every scoped SELECT before pagination and test nested includes, hostile filters and explicit global access against two SQLite tenants
- [x] Replace handwritten Todo list and lookup SQL with authorized plans and expose [validated Todo queries](examples/todo-backend/README.md) through HTTP and WebSocket operations
- [ ] Generate SDK query schemas and projection types from the same model and relation declarations

## Mutations and transactions

See [typed write examples](appframe/Mutations.md).
- [x] Build typed inserts with database defaults, Blood-generated defaults and returning projections
- [x] Build atomic patches and deletes with tenant guards, version checks and conflicts for stale writes
- [x] Add merge outcomes, batch writes and transaction rollback tests

## Service schemas and database composition
- [x] Define service schemas (`ServiceSchema`, `SchemaSource`) as collections of tables, subqueries (with declared table dependencies), views, etc. to build the full schema for a service
- [x] Compose multiple service schemas (`DatabaseSchema.combine`) with topological dependency ordering and cross-service validation
- [ ] Bind composed schemas to a database/pool handle scoped per service (`Database<D>` / `DbFor<S>`)
- [x] Generate validated DDL (`CREATE TABLE`, named constraints, deferred Postgres `ALTER TABLE ... FOREIGN KEY`, indexes, views, triggers) and verify model metadata against live schema snapshots (`verify_schema` + SQLite `introspect_sqlite`)
- [x] Move SQLite introspection out of the Todo example (`appframe_sqlite/introspect.blood`) and use `table_xinfo` to include generated columns
- [ ] Add live PostgreSQL introspection and verify generated expressions, defaults and constraint definitions
- [x] Align the invoice summary with Rust by excluding deleted and unassigned invoices and aggregating monetary totals

## Architecture
- [x] Keep an acyclic DAG separating pure-data schema/query/execution contracts (`appframe`, `caps: []`) from dialect driver packages (`appframe_sqlite`, future `appframe_postgres`)
- [ ] Separate API routing, transports (`http`, `ws_api`), and DB ↔ API glue in their own layers
