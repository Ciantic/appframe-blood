# `appframe` TODO

Adapted from `/home/jarppa/projects/rust/app-frame/`.

## Completed
- [x] Workspace layout (`examples/todo-backend`, `examples/invoice-service`, `ws_api`, `appframe`)
- [x] WebSocket JSON-RPC 2.0 deriver package (`ws_api`) with `@ws_op` defaulting to function name
- [x] Empty `appframe` library package wired into workspace

## Models, types, and metadata
- [ ] Define schema models in Blood structs representing `table`, read-only `subquery`, `view`, or reusable `fragment` (spliced in with `flatten`)
- [ ] Reusable value types (`DbType`) carrying SQL column types and optional defaults (explicit opt-in to inherit defaults so FK columns don't accidentally inherit PK defaults)
- [ ] Multi-dialect declarations with paired per-backend SQL types, defaults, subquery SQL, generated expressions, and triggers (e.g. SQLite via `bsqlite`, PostgreSQL via `pg`)
- [ ] Column roles: `primary_key` (single or composite), `version` (optimistic locking), `created_at`, `updated_at`, `tenant` (multi-tenant scoping), and `auto_increment` (`by_default` / `always`)
- [ ] Constraints and DDL metadata: `unique` (field or composite), non-unique `index`, `generated` columns, and triggers

## Foreign keys, relations, and navigation
- [ ] Define type-safe foreign keys on models (with optional `scope` for tenant-scoped composite FKs and `on_delete` / `on_update` actions)
- [ ] Define named relations with `target`, `cardinality` (`one`, `optional_one`, `many`), `local_key` / `target_key` (or `inverse`), and an `includable` flag for eager loading / query graphs
- [ ] Support navigation properties on relations

## Queryability and generated CRUD types
- [ ] Explicit per-column query allowlists (`query_ops(...)`) and `orderable` flags, enforced both at compile time and on wire input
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
