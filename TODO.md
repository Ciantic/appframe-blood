# `appframe` TODO

Adapted from `/home/jarppa/projects/rust/app-frame/`.

## Completed
- [ ] ...

## Models, types, and metadata
- [x] Define schema models in Blood structs representing `table`, read-only `subquery`, `view`, or reusable `fragment` (spliced in with `flatten` — `flatten` splicing still to do)
- [ ] Reusable value types (`DbType`) carrying SQL column types and optional defaults (explicit opt-in to inherit defaults so FK columns don't accidentally inherit PK defaults)
- [x] Multi-dialect declarations with paired per-backend SQL types, defaults, and subquery/view SQL (generated expressions and triggers still to do)
- [x] Column roles: `primary_key` (single or composite), `version` (optimistic locking), `created_at`, `updated_at`, `tenant` (multi-tenant scoping), and `auto_increment` (`by_default` / `always`)
- [x] Constraints and DDL metadata: `unique` (field or composite), non-unique `index`, and triggers (`pg_triggers` / `sqlite_triggers` in `@appframe.Model`; `generated` columns still to do)

## Foreign keys, relations, and navigation
- [x] Define type-safe foreign keys on models (with optional `scope` for tenant-scoped composite FKs and `on_delete` / `on_update` actions)
- [x] Define named relations with `target`, `cardinality` (`One`, `OptionalOne`, `Many`), `local_keys` / `target_keys`, and `includable` flag (`inverse` still to do)
- [ ] Support navigation properties on relations (typed query/include traversal)

## Queryability and generated CRUD types
- [x] Explicit per-column query allowlists (`query_ops`) and `orderable` flags recorded in `ModelMeta` (compile-time/wire enforcement still to do)
- [ ] Generate companion types and builders from model annotations via `@derive` / `std.meta`:
  - [ ] Selectable column enum (`<Model>Column`)
  - [ ] `<Model>Insert` (required `T` vs optional `Option<T>` for nullable/defaulted columns)
  - [ ] `<Model>Patch` (missing = unchanged, `null` = clear, value = set; carries `version` when present)
  - [ ] `<Model>Delete` (key struct)
  - [ ] Typed query / insert / patch / merge / delete builders

## Service schemas and database composition
- [ ] Define service schemas as collections of tables, subqueries (with declared table dependencies), views, etc. to build the full schema for a service
- [ ] Compose multiple service schemas onto one database/pool while scoping each service operation's handle to its own schema
- [ ] Generate DDL (`CREATE TABLE`, indexes, constraints, triggers) and verify model metadata against the live database schema

## Architecture
- [ ] Keep an acyclic DAG separating pure-data schema/query descriptors, DB execution, API routing, and transports (`http`, `ws_api`), with DB ↔ API glue in its own layer
