# `appframe` TODO

Adapted from `/home/jarppa/projects/rust/app-frame/`.

## Completed
- [ ] ...

## Models, types, and metadata
- [x] Define schema models in Blood structs representing `table`, read-only `subquery`, `view`, or reusable `fragment` (spliced in with `flatten`)
- [x] Reusable value types (`DbType`) carrying SQL column types and optional defaults (explicit opt-in `inherit_default: true` so FK columns don't accidentally inherit PK defaults)
- [x] Multi-dialect declarations with paired per-backend SQL types, defaults, subquery/view SQL, and generated column expressions (`virtual_pg` / `virtual_sqlite`)
- [x] Column roles: `primary_key` (single or composite), `version` (optimistic locking), `created_at`, `updated_at`, `tenant` (multi-tenant scoping), and `auto_increment` (`.ByDefault` / `.Always`), with table auto-inference and `: none` opt-out
- [x] Constraints and DDL metadata: `unique` (field or composite), non-unique `index`, `generated` virtual columns, `readonly` columns, `spec: """..."""` comptime DSL, and triggers (`pg_triggers` / `sqlite_triggers` in `@appframe.Model`)

## Foreign keys, relations, and navigation
- [x] Define type-safe foreign keys on models (with optional `scope` for tenant-scoped composite FKs and `on_delete` / `on_update` actions)
- [x] Define named relations with `target`, `cardinality` (`One`, `OptionalOne`, `Many`), `local_keys` / `target_keys`, and `includable` flag (`inverse` still to do)
- [ ] Support navigation properties on relations (typed query/include traversal)

## Queryability and generated CRUD types
- [x] Explicit per-column query allowlists (`query_ops`) and `orderable` flags recorded in `ModelMeta` (compile-time/wire enforcement still to do)
- [x] Generate companion types from model annotations via `@derive` / `std.meta` (`appframe.Table`, `appframe.Query`, `appframe.Insert`, `appframe.Patch`, `appframe.Delete`):
  - [x] Selectable column enum (`<Model>.Column`) and `<Model>.Select` (using `appframe.Selected<T>`)
  - [x] `<Model>.Insert` (required `T` vs optional `Option<T>` for nullable/defaulted columns; omits `readonly`/generated columns)
  - [x] `<Model>.Patch` (using `std.FieldPatch<T>`: missing = `.Unchanged`, `null` = `.Clear`, value = `.Set`; carries PK/`tenant`/`version`)
  - [x] `<Model>.Key` and `<Model>.Delete` (key struct and guarded/versioned delete struct)
  - [ ] Typed query / insert / patch / merge / delete builders

## Service schemas and database composition
- [x] Define service schemas (`ServiceSchema`, `SchemaSource`) as collections of tables, subqueries (with declared table dependencies), views, etc. to build the full schema for a service
- [x] Compose multiple service schemas (`DatabaseSchema.combine`) with topological dependency ordering and cross-service validation
- [ ] Bind composed schemas to a database/pool handle scoped per service (`Database<D>` / `DbFor<S>`)
- [x] Generate validated DDL (`CREATE TABLE`, named constraints, deferred Postgres `ALTER TABLE ... FOREIGN KEY`, indexes, views, triggers) and verify model metadata against live schema snapshots (`verify_schema` + SQLite `introspect_sqlite`; Postgres live introspection still to do)

## Architecture
- [ ] Keep an acyclic DAG separating pure-data schema/query descriptors, DB execution, API routing, and transports (`http`, `ws_api`), with DB ↔ API glue in its own layer
