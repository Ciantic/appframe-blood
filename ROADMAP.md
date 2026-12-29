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

## Phase 1: Schema & Validation Layers *(Done)*

Foundation layers with zero host capabilities (`caps: []`), unlocking API request validation, DB ↔ API error/schema sharing, and TypeScript/Zod SDK generation.

- [x] **`appframe/schema/`**:
  - [x] Target-neutral `SchemaExpr` AST, `SchemaField`, and nominal/brand helpers (`unwrap_nominal`, `brand_primitive`, `branded`)
  - [x] `Schema` trait + implementations for Blood primitives, `Option<T>`, `Vec<T>`, `Map<K, V>`, `Box<T>`, `std.Uuid`, `appframe.UuidV7`, `std.FieldPatch<T>`, `appframe.Selected<T>`, `std.json.Value`
  - [x] `SchemaRegistry` (post-order registration, conflict detection, `RecursiveRef` validation)
  - [x] `FilterOperator` enum and pure-data query metadata descriptors (`QueryRouteSpec`, `QueryEntitySpec`, `QueryFieldSpec`, `QueryRelationSpec`, `QueryRelationCardinality`)
  - [x] `@derive(appframe.Schema)` comptime deriver (`@appframe.Schema(...)` container/field/variant attributes and constraint keys)
  - [x] Bridge `appframe/db` (`QueryGraph.route_spec`, `Schema` impls for `MutationAction` and `MutationResult`)
- [x] **`appframe/validation/`**:
  - [x] `ValidationError` and `ValidationErrors` (with `std.Json` + `Schema` impls)
  - [x] `ValidationContext` with nested field (`a.b`) and index (`items[0]`) path tracking
  - [x] `Validate` and `ValidateFields` traits + container impls (`Option<T>`, `Vec<T>`, `std.FieldPatch<T>`, `Map<str, V>`)
  - [x] Built-in rules (`rule_non_empty`, `rule_trimmed_non_empty`, `rule_min_length`, `rule_max_length`, `rule_min_value`, `rule_max_value`, `rule_finite`, `rule_email`, `rule_uuid`, `rule_uuidv7`, `rule_pattern` via Blood `regex`)
  - [x] `@derive(appframe.Validate)` and `@derive(appframe.ValidateFields)` comptime derivers (`@appframe.Validate(...)` rules, `dive`, `flatten`, `skip`)

---

## Phase 2: Database Completeness & PostgreSQL Runtime *(Done)*

Finish the remaining `db` parity items from [TODO.md](TODO.md).

- [x] **Inverse relations**: Derive inverse relations by swapping declared join keys (`RelationMeta.inverse`, declarative `[inverse = ...]` + `QueryGraph.derive_inverses`, imperative `QueryGraph.add_inverse`) and validating both endpoints
- [x] **`appframe_postgres` package**: Live PostgreSQL `DbSession` adapter (`PgDb` / `PgSession` on Blood `pg`), parameter binding, row decoding, transactions/savepoints, and live `pg_catalog` introspection (`parse_pg_catalog` / `introspect_postgres`)
- [x] **Cross-dialect test suite**: Offline + live SQLite tests and env-gated live PostgreSQL tests (`APPFRAME_TEST_PG_URL`)
- [x] **Typed service DB handles & runtime dispatch**: `BoundDatabase` / `DbFor` / `SchemaVerification` in `appframe`, and runtime-selected `AnyDb` / `AnySession` in `appframe_db`
- [x] **Decimals & collation**: High-precision decimal (>18 digits, up to 64) canonical key comparison/sorting on SQLite, and documented/tested cross-backend Unicode `ilike` behavior (`bsqlite` ASCII-only vs Postgres Unicode `ILIKE`)

---

## Phase 3: Transport-Agnostic API, HTTP & WebSocket Layers *(Done)*

Separate routing, middleware, authentication, and error envelopes from transport specifics.

- [x] **`appframe/api/`**: Transport-agnostic `ApiRouter`, `RouteEntry`, `RouteMeta`, `ApiRequest`/`ApiResponse`, `ApiError` (RFC 9457 `problem_json`, including `405 Method Not Allowed`), `StreamEvent`/`StreamSpec`, composable `ApiDispatch` middleware layers (`AuthMiddleware`, `ResponseHeaderMiddleware`, `KnownRouteMiddleware`), `ApiTransaction` + `call_batch`/`call_transaction`/`dispatch_batch_request`, and `ApiDispatch`/`ApiAuthenticator`/`ApiStreamDispatch`/`ApiPushStreamDispatch` services (`caps: []`, zero `db/` coupling)
- [x] **`appframe_http`**: Adapter compiling `ApiRouter` onto Blood’s `http` package (`register_api_routes`, `ApiHttpExchange`, `AuthApiHttpExchange`, `handle_batch_http_request`), RFC 9457 `error_to_http_response`, and `websocket_upgrade_outcome`
- [x] **`appframe_ws`**: Unified WebSocket adapter supporting multiplexed JSON RPC + `ServerPush` (true concurrent async push via `ApiPushStreamDispatch` + `run_push_ws_session` / `run_ws_connection_push`) and `Bidirectional` streams (`ClientFrame`/`ServerFrame`, `WsConfig`, `WsSessionState`, `run_ws_connection`, `ApiHttpWsExchange`, auth hooks)

---

## Phase 4: DB ↔ API CRUD Bridge (`appframe/crud/`) *(Done)*

Eliminate handwritten CRUD boilerplate in services and examples.

- [x] Generic `crud_query` / `crud_query_public` / `crud_insert` / `crud_insert_validated` / `crud_patch` / `crud_patch_validated` / `crud_merge` / `crud_delete` / `crud_try_dispatch`, `DbSessionTransaction` (bridging `DbSession` to `ApiTransaction`), and `add_crud_routes` builders
- [x] Per-operation write authorization (`MutationOp`, `MutationAuthorizer`, `AllowAllMutations`, `DenyAllMutations`) alongside `QueryAuthorizer`
- [x] Standard `DbError` / `QueryError` / `AuthorizationError` / `ValidationErrors` → `ApiError` conversions (`appframe/crud/errors.blood`)
- [x] Wired live end-to-end CRUD HTTP + WebSocket RPC surface in `examples/todo-backend/crud_api.blood` with full SQLite test suite

---

## Phase 5: TypeScript & Zod SDK Generation (`appframe/sdk/` & `sdk-ts/`) *(Done)*

Generate end-to-end typed client SDKs from `ApiRouter` and `schema` descriptors (`caps: []`, zero `db/` coupling).

- [x] `ApiSpec`, `RouteSpec`, `StreamRouteSpec`, and `ApiSpecError` extracted from `ApiRouter` (`appframe/sdk/spec.blood`)
- [x] Query route schema & projection type generation from `QueryRouteSpec` (`appframe/sdk/query.blood`)
- [x] TypeScript + Zod v4 emitters with pluggable `TsExtension` trait (`appframe/sdk/zod.blood`, `appframe/sdk/ts.blood`: `emit_ts`, `emit_ts_with_ext`, `emit_ts_from_router`, `emit_ts_from_router_with_ext`, `write_ts`) and companion `sdk-ts/` TypeScript runtime client package

---

## Phase 6: Reusable Services & Examples *(Done)*

- [x] **`user_service`** (`services/user_service`, `caps: []`): `Tenant`, `User`, `UserSession` models, `Permission` / `AuthSession`, and `SessionQueryAuth` / `SessionMutationAuth` / `SessionRouteAuth` layers
- [x] **`email_service`** (`services/email_service`, `caps: []`): `EmailId`, `Email`, `QueueEmailInput`, `email_schema`, and queue ops (`queue_email`, `list_pending_emails`, `mark_email_sent`)
- [x] **Examples**: `examples/backend-example` (multi-service `user_service` + `invoice_service` CRUD, transactional batching, middleware, async `clock` WS stream, SDK check), `examples/websocket-chat` (bidirectional `chat` + server-push `history` over `appframe_ws` + SDK check), and `examples/http-custom-permissions` (composed `user_service` + tenant-scoped `Document` + `appframe_http` + SDK check)
