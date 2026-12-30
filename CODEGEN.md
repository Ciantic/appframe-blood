# `appframe_gen` — Code Generation Design Sketch

> **Status:** Proposal / design sketch  
> **Scope:** Cross-item, whole-service Blood glue code generation (`routes`, `dispatch`, `ServiceSchema`, `QueryGraph`). SQL-to-model schema-first codegen (`appframe-build`) remains out of scope per [ROADMAP.md](ROADMAP.md).

---

## 1. Why plan this package?

In the Rust reference implementation (`/home/jarppa/projects/rust/app-frame`), proc macros keep route definitions concise and co-located:

```rust
#[tenant_permission("invoice:send")]
#[http_route(post, "/api/invoices/send")]
pub fn send_invoice(#[database] _db: InvoiceDb, invoices: Vec<SendInvoice>) -> Vec<InvoiceSentId> {
    ...
}
```

And mounting it in the router is a single line: `.add_route(send_invoice::route())`.

Blood has a different toolset:
- **What Blood *does* have:** `@deriver` + `std.meta` for `struct`/`enum` definitions (used heavily for `appframe.Model`, `appframe.DbType`, `appframe.Table`, `appframe.Schema`, `appframe.Validate`, `appframe.Dto`), plus first-class `service`/`layer` effects (so `needs { appframe.DbSession }` cleanly replaces Rust's `#[database]` parameter).
- **What Blood does *not* currently have:**
  - Rust-style proc-macro attributes on arbitrary `fn` items (`#[http_route]`, `#[tenant_permission]`).
  - A `build.rs` / `OUT_DIR` hook that runs generators during compilation and feeds generated files back from a build directory.
  - A public Blood parser/AST package in `anomalyco/blood` (`dev/pkg`). `pkg/syntax` is a highlighting lexer (it does support Blood, but emits spans/tones, not an AST), `pkg/tree_sitter` is a generic runtime with no bundled Blood grammar, and `blood map` / `blood show` inspect the compiler's accepted store (requiring code that already checks).

Because of that, cross-item wiring in `appframe-blood` is currently maintained by hand across multiple places:

- **Route IDs, metadata, and dispatch** — `examples/backend-example/router.blood`, `examples/todo-backend/crud_api.blood`, and `examples/http-custom-permissions/docs.blood` manually maintain:
  - Numeric `u32` route ID constants (`ROUTE_* = 1u32`, `CrudRouteIds.from_base(100u32)`) — easy to accidentally collide.
  - `RouteMeta` fields (`operation_id`, `scoped_permissions`, `transactional`, `database_slots`, `body_schema`, `output_schema`) — drift already happens (for example, `send_invoice_meta` omits `transactional: true` and `database_slots: ["business"]` compared to Rust's macro-generated metadata).
  - `if route_id == ...` dispatch ladders in `ApiDispatch.handle`, plus repeated `crud_try_dispatch<Model.Column, Model, Model.Insert, Model.Patch, Model.Delete>(...)` calls with duplicated model name strings.
- **Service registries** — `examples/invoice-service/db/schema.blood` lists every model twice: once in `ServiceSchema.add_model(M.meta())` and once in `QueryGraph.add<M.Column>()`.
- **CRUD input DTO mappers** — `examples/todo-backend/crud_api.blood` hand-writes `TodoInsertInput.to_insert`, `TodoPatchInput.to_patch` (`Option<T>` → `std.FieldPatch<T>`), and `TodoDeleteInput.to_delete`.

A small, explicit `appframe_gen` workspace package can eliminate this boilerplate and make metadata drift impossible — without fighting Blood or building a full parser before an official one exists.

---

## 2. Responsibility boundary: `@deriver` vs. `appframe_gen` vs. runtime

Rule of thumb:
- **Single `struct` / `enum` → itself or companion types:** keep in **`@deriver`** (in-compiler, zero files on disk, immediate `blood check` errors).
- **Many items → service-wide registry, router, or dispatch table:** put in **`appframe_gen`**.
- **Downstream target outputs from composed runtime metadata:** keep in **runtime emitters** (`ServiceSchema.generate_ddl`, `appframe/sdk/`).

| Concern | Where it belongs |
| --- | --- |
| `Model`, `DbType`, `Table`, `Query`, `Insert`, `Patch`, `Delete`, `Dto`, `Schema`, `Validate`, `ValidateFields` | `@deriver` (already implemented) |
| `OwnerTenantIds` | `@deriver` (small addition; replaces manual `impl appframe.OwnerTenantIds`) |
| `ROUTE_*` constants, `CrudRouteIds`, `RouteMeta`, `ApiRouter` registration, `ApiDispatch` glue | **`appframe_gen`** |
| `*_schema()` (`ServiceSchema`) and `*_query_graph()` (`QueryGraph`) | **`appframe_gen`** |
| CRUD input DTO ↔ `Insert`/`Patch`/`Delete` mappers (optional) | **`appframe_gen`** (or a future `@deriver` helper) |
| SQL DDL generation (`ServiceSchema.generate_ddl`) | Runtime emitter (existing) |
| TypeScript + Zod v4 SDK (`appframe/sdk/`) | Runtime emitter (existing; optionally invoked by `appframe_gen`) |

---

## 3. Architecture: deliberately minimal, replaceable frontend

Because an official Blood parser/AST will likely arrive later, `appframe_gen` should **not** attempt to build a full Blood parser. Instead, use a strict 3-stage pipeline with a clean seam:

```text
  .blood source files (may not type-check yet)
        │
        ▼
  ┌─────────────────────────────────────────┐
  │ 1. Frontend scanner (replaceable seam)  │
  │    Tiny line/token scan for annotations │
  │    + namespace + pub fn/struct headers  │
  └─────────────────────────────────────────┘
        │
        ▼
  ┌─────────────────────────────────────────┐
  │ 2. Pure IR (e.g. ServiceDecl, RouteDecl,│
  │    ModelDecl, CrudRouteDecl)            │
  └─────────────────────────────────────────┘
        │
        ▼
  ┌─────────────────────────────────────────┐
  │ 3. Deterministic Blood emitter          │
  │    Writes *_gen.blood (or --check)      │
  └─────────────────────────────────────────┘
```

Key properties:
1. **Works on code that doesn't compile yet.** Scanning source text directly means `appframe_gen` never invokes `blood check` first. `blood check` / `blood test` runs *after* generation and verifies the combined types.
2. **Easy to replace later.** When an official Blood parser/AST ships, only stage 1 is swapped out; the annotation format, IR structs, and emitter stay intact.
3. **Optional `syntax` lexer reuse.** If skipping comments/strings gets fiddly, stage 1 can reuse Blood's `pkg/syntax` highlighting lexer without writing a grammar.
4. **Deterministic output.** Sort declarations deterministically and assign sequential `u32` route IDs without gaps or accidental collisions.

---

## 4. Sketch: annotation format & generated output

### Input (domain file, e.g. `examples/invoice-service/routes.blood`)

```blood
namespace invoice_service

@derive(Eq, Show, std.Json, appframe.Schema, appframe.OwnerTenantIds)
pub struct SendInvoice {
    pub id: InvoiceId,
    pub tenant_id: TenantId,
}

/// @route post "/api/invoices/send"
/// @operation_id "sendInvoice"
/// @tenant_permission "invoice:send"
/// @transactional business
/// Sends a batch of invoices and returns placeholder sent IDs matching the input length.
pub fn send_invoice(invoices: [SendInvoice]) -> Vec<InvoiceSentId> needs { appframe.DbSession } {
    ...
}
```

Notes:
- Keep annotations as structured `/// @key ...` doc-comment lines so files remain 100% valid Blood syntax today (no unknown `@attr` compiler refusals).
- Only parse the **immediately following** header (`pub fn name(params) -> Ret [needs {...}] [fails {...}]`). Ignore function bodies completely.
- For single-service code, `send_invoice` itself stays a pure effect-annotated function testable directly with `provide { appframe.sqlite.SqliteSession(db) } { send_invoice(...) }`.

### Input (alternative: manifest file)

For teams that prefer zero comment-parsing, the same IR could also be loaded from a small TOML/YAML/JSON manifest (Blood already has `toml`, `yaml`, and `std.json`). Because stage 2 (`RouteDecl`, `ModelDecl`, etc.) is decoupled from stage 1, supporting both later is trivial.

### Output (`routes_gen.blood`)

Generated code should be plain, readable Blood that humans can inspect in diffs:

```blood
// @generated by appframe_gen — do not edit manually.
namespace backend_example

pub const ROUTE_SEND_INVOICE: u32 = 4u32

pub fn register_generated_routes(move router: appframe.ApiRouter) -> appframe.ApiRouter fails { appframe.ApiError } {
    let send_invoice_meta = appframe.json_array_route_meta<invoice_service.SendInvoice, invoice_service.InvoiceSentId>("sendInvoice", true)
        .add_scoped_permission("invoice:send")
        .with_transactional(true)
        .with_database_slots(["business"])
    appframe.ApiRouter.add_http(move router, ROUTE_SEND_INVOICE, .Post, "/api/invoices/send", move send_invoice_meta)?
}

pub fn dispatch_generated_route(route_id: u32, req: appframe.ApiRequest) -> Option<appframe.ApiResponse> needs {
    appframe.DbSession,
    appframe.QueryAuthorizer,
    appframe.MutationAuthorizer,
    std.sys.Clock,
    std.sys.Random,
} fails { appframe.ApiError } {
    if route_id == ROUTE_SEND_INVOICE {
        let invoices = req.json<Vec<invoice_service.SendInvoice>>()?
        appframe.authorize_tenant_items(invoices.view_of(), "invoice:send")?
        return .Some(appframe.ApiResponse.ok_json(invoice_service.send_invoice(invoices.view_of())))
    }
    .None
}
```

And for schema/query registries (`schema_gen.blood`):
- `pub fn invoice_schema() -> appframe.ServiceSchema`
- `pub fn invoice_query_graph() -> appframe.QueryGraph`

---

## 5. Where generated files live & workflow

Because Blood has no `build.rs` / `OUT_DIR` mechanism, generated `.blood` files must live inside the package's source tree (configured by `src` / `batches` in `package.blood`).

Two options:

| Option | Pros | Cons |
| --- | --- | --- |
| **Committed `*_gen.blood`** (recommended default) | `blood check` / `blood test` work immediately after `git clone`; PR diffs show generated code; matches `go generate` | Occasional generated-file diff noise; needs `--check` in CI |
| **Gitignored `gen/` directory** | Clean diffs and no merge conflicts on generated files | Fresh clones won't pass `blood check` until generator runs via a wrapper script / CI step |

CLI sketch:
```sh
blood run appframe_gen -- --root examples/backend-example          # write *_gen.blood
blood run appframe_gen -- --root examples/backend-example --check  # exit non-zero if stale
```

---

## 6. Non-goals

- Not a full Blood parser or type checker.
- Not replacing `@deriver` for single-type codegen.
- Not introducing a custom `service` layer per route just for decoration (Blood `service`/`layer` wrapping stays opt-in for runtime concerns like logging, metrics, or swappable test doubles).
- Not implementing schema-first SQL-to-model codegen (`appframe-build`).

---

## 7. Suggested rollout

1. **Immediate small wins (no codegen package needed yet):**
   - Ensure `send_invoice_meta` sets `transactional: true` and `database_slots: ["business"]` to match Rust parity.
   - Add `@derive(appframe.OwnerTenantIds)` via `@deriver` so `SendInvoice` doesn't need a manual `impl`.
2. **Prototype `appframe_gen`:**
   - Start with the minimal IR (`RouteDecl`, `ModelDecl`) and emitter for `examples/invoice-service` + `examples/backend-example`.
   - Support `--check` mode for CI/test verification.
3. **Expand only when boilerplate hurts:**
   - CRUD route registration (`add_model_crud_routes` + `crud_try_dispatch`).
   - `ServiceSchema` + `QueryGraph` registry generation.
   - Optional CRUD input DTO mappers (`to_insert` / `to_patch` / `to_delete`).
4. **Future swap:**
   - Replace the stage-1 scanner with Blood's official parser/AST when available, keeping the IR and emitter unchanged.
