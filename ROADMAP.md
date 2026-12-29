# `appframe` (Blood) Roadmap

This roadmap tracks closing the gap between `appframe-blood` and the Rust reference implementation (`/home/jarppa/projects/rust/app-frame/`), while keeping `appframe` idiomatic to Blood (algebraic effects/layers, `caps: []` pure core, and `@deriver` + `std.meta` comptime code generation).

> **Out of scope:** Schema-first SQL-to-model codegen (`appframe-build`). Blood `appframe` stays model-first.

## Architecture & Dependency DAG

Keep core pure-data layers strictly acyclic and capability-free (`caps: []`), with I/O and drivers in separate packages:

- `appframe/schema/` → *(no internal dependencies)*
- `appframe/validation/` → `schema/`
- `appframe/db/` → `schema/`, `validation/`
- `appframe/api/` → `schema/`, `validation/` *(transport-agnostic routing, middleware, auth, errors, streams)*
- `appframe/crud/` → `db/`, `api/`, `schema/`, `validation/` *(DB ↔ API bridge)*
- `appframe/sdk/` → `schema/`, `api/` *(TypeScript + Zod v4 codegen)*
- Driver & transport packages (separate `package.blood` with explicit `caps`):
  - `appframe_sqlite` *(existing)*
  - `appframe_postgres` *(new, on Blood `pg`)*
  - `appframe_http` *(adapter over Blood `http`)*
  - `appframe_ws` *(multiplexed JSON-RPC + stream transport, evolving/replacing `ws_api`)*

---

## Phase 1: Schema & Validation Layers *(Planned — Next)*

Foundation layers with zero host capabilities (`caps: []`), unlocking API request validation, DB ↔ API error/schema sharing, and TypeScript/Zod SDK generation.

- [ ] **`appframe/schema/`**:
  - [ ] Target-neutral `SchemaExpr` AST, `SchemaField`, and nominal/brand helpers (`unwrap_nominal`, `brand_primitive`, `branded`)
  - [ ] `Schema` trait + implementations for Blood primitives, `Option<T>`, `Vec<T>`, `Map<str, T>`, `std.Uuid`, `appframe.UuidV7`, `std.FieldPatch<T>`, `appframe.Selected<T>`, `std.json.Value`
  - [ ] `SchemaRegistry` (post-order registration, conflict detection, `RecursiveRef` validation)
  - [ ] `FilterOperator` enum and pure-data query metadata descriptors (`QueryRouteSpec`, `QueryEntitySpec`, `QueryFieldSpec`, `QueryRelationSpec`, `QueryRelationCardinality`)
  - [ ] `@derive(appframe.Schema)` comptime deriver (`@appframe.Schema(...)` container/field/variant attributes + integration with `@appframe.Validate(...)` constraints)
  - [ ] Bridge `appframe/db` (`QueryGraph` / `ModelMeta` → `QueryRouteSpec`, `Schema` impls for `DbType`, `MergeAction`, `MergeOutcome`)
- [ ] **`appframe/validation/`**:
  - [ ] `ValidationError` and `ValidationErrors` (with `std.Json` + `Schema` impls)
  - [ ] `ValidationContext` with nested field (`a.b`) and index (`items[0]`) path tracking
  - [ ] `Validate` and `ValidateFields` traits + container impls (`Option<T>`, `Vec<T>`, `std.FieldPatch<T>`, `Map<K, V>`)
  - [ ] Built-in rules (`non_empty`, `trimmed_non_empty`, `min_length`, `max_length`, `min_value`, `max_value`, `finite`, `email`, `uuid`, `uuidv7`, `pattern` via Blood `regex` or pure matcher)
  - [ ] `@derive(appframe.Validate)` and `@derive(appframe.ValidateFields)` comptime derivers (`@appframe.Validate(...)` rules, `dive`, `flatten`, `skip`, `custom`)

---

## Phase 2: Database Completeness & PostgreSQL Runtime

Finish the remaining `db` parity items from [TODO.md](TODO.md).

- [ ] **Inverse relations**: Derive inverse relations by swapping declared join keys and validating both endpoints
- [ ] **`appframe_postgres` package**: Live PostgreSQL `DbSession` adapter (on Blood `pg`), parameter binding, row decoding, transactions/savepoints, and live `pg_catalog`/`information_schema` introspection
- [ ] **Cross-dialect test suite**: Automated Postgres + SQLite tests (including invoice service, arrays, nullable ordering, multi-tenant pages)
- [ ] **Typed service DB handles & runtime dispatch**: `Database<D>` / `DbFor<S>` scoped handles and runtime-selected `AnyDb` (Postgres or SQLite)
- [ ] **Decimals & collation**: High-precision decimal (>18 digits) handling and cross-backend Unicode case-insensitive matching

---

## Phase 3: Transport-Agnostic API, HTTP & WebSocket Layers

Separate routing, middleware, authentication, and error envelopes from transport specifics.

- [ ] **`appframe/api/`**: Transport-agnostic `Router`, `Route`, `RouteMeta`, `Middleware`, `Authenticator` (leveraging Blood `service`/`layer` effects instead of Rust’s `state` HList), `ApiError` / `ApiResult`, `Validated<T>`, and `StreamSpec` / `EventStream`
- [ ] **`appframe_http`**: Adapter compiling `api.Router` onto Blood’s `http` package, RFC 9457 Problem Details `error_to_response`, and WebSocket upgrade handoff
- [ ] **`appframe_ws`**: Unified WebSocket adapter supporting multiplexed JSON-RPC 2.0 + pure event streams (`StreamHandler`), auth hooks, and `WsConfig` (superseding standalone `ws_api`)

---

## Phase 4: DB ↔ API CRUD Bridge (`appframe/crud/`)

Eliminate handwritten CRUD boilerplate in services and examples.

- [ ] Generic `query_route`, `insert_route`, `patch_route`, `merge_route`, `delete_route` builders
- [ ] Per-operation authorizers (`QueryAuthorizer`, `InsertAuthorizer`, `PatchAuthorizer`, `MergeAuthorizer`, `DeleteAuthorizer`)
- [ ] Standard `DbError` / `ValidationErrors` → `ApiError` conversions
- [ ] Refactor `examples/todo-backend` and `examples/invoice-service` to use `api` + `crud` routes

---

## Phase 5: TypeScript & Zod SDK Generation (`appframe/sdk/`)

Generate end-to-end typed client SDKs from `api.Router` and `schema` descriptors.

- [ ] `ApiSpec`, `RouteSpec`, `StreamRouteSpec` extracted from `api.Router`
- [ ] Query route schema & projection type generation from `QueryRouteSpec`
- [ ] TypeScript + Zod v4 emitters (`emit_ts`, `write_ts`) and generated client tests

---

## Phase 6: Reusable Services & Examples

- [ ] **`user_service`**: Tenants, users, sessions, roles, and permission policies built on `appframe`
- [ ] **`email_service`**: Email queue and template models built on `appframe`
- [ ] **Examples**: WebSocket chat (`example-websocket-chat` equivalent) and custom HTTP permissions (`http-custom-permissions` equivalent)
