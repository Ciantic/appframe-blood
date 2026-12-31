# `appframe_gen` — Code Generation Design Sketch

> **Status** — Proposal. The generator, manifest format, and CLI below are planned.
>
> **Scope** — Cross-item Blood wiring for routes, dispatch, `ServiceSchema`, and `QueryGraph`. Schema-first SQL-to-model generation (`appframe-build`) remains out of scope per [ROADMAP.md](ROADMAP.md).

## 1. Why plan this package?

In the Rust reference implementation (`/home/jarppa/projects/rust/app-frame`), proc macros keep route definitions concise and co-located.

```rust
#[tenant_permission("invoice:send")]
#[http_route(post, "/api/invoices/send")]
pub fn send_invoice(#[database] _db: InvoiceDb, invoices: Vec<SendInvoice>) -> Vec<InvoiceSentId> {
    ...
}
```

Mounting the handler takes one line, `.add_route(send_invoice::route())`.

Blood has `@deriver` and `std.meta` for structs and enums. Its effects let a handler request `needs { appframe.DbSession }`. Blood 0.0.26 lacks arbitrary function attribute macros, a `build.rs` / `OUT_DIR` hook, and a public Blood AST package. The `syntax` package provides highlighting spans, `tree_sitter` lacks a bundled Blood grammar, and `blood map` and `blood show` inspect the compiler's accepted store.

The resulting duplication shows up in three places.

- [The backend router](examples/backend-example/router.blood) maintains numeric IDs, route metadata, registration, and dispatch separately. For example, `send_invoice_meta` omits the transaction flag and `business` slot asserted by Rust's backend tests. [Transactional batches](appframe/api/batch.blood) reject the route as a result.
- [The invoice registry](examples/invoice-service/db/schema.blood) lists the same models in `ServiceSchema` and `QueryGraph`. The lists happen to match today, but they serve different purposes.
- [The Todo backend](examples/todo-backend/crud_api.blood) maps input DTOs to insert, patch, and delete types by hand, including `Option<T>` to `std.FieldPatch<T>` conversions.

Generate registration and dispatch from the same validated declarations to reduce drift. Tests still need to verify that the declared policy matches the intended behavior.

## 2. Responsibility boundaries

| Concern | Owner |
| --- | --- |
| Single-type generation for `Model`, `DbType`, `Table`, `Query`, `Insert`, `Patch`, `Delete`, `Dto`, `Schema`, `Validate`, `ValidateFields` | Existing `@deriver` implementations |
| `OwnerTenantIds` for `SendInvoice` | Proposed `@deriver` |
| Handler signature, HTTP contract, authorization policy, transaction eligibility | Service declaration |
| Service selection, database slot bindings, generated ID range | Backend manifest |
| `ROUTE_*` constants, `CrudRouteIds`, `RouteMeta`, `ApiRouter` registration, `ApiDispatch` glue | `appframe_gen` |
| `ServiceSchema` and `QueryGraph` registries | `appframe_gen` from service-owned declarations |
| Authentication, session provisioning, transaction execution, middleware | Backend runtime layers |
| SQL DDL and TypeScript + Zod v4 SDK | Existing runtime emitters using the composed schema or router |
| Optional CRUD input DTO mappers | Revisit `@deriver` or `appframe_gen` after the routing prototype |

## 3. Architecture

Keep the generator in an independent tooling workspace. It reads source files and a backend manifest without importing the application or requiring it to compile. Blood checks the combined handwritten and generated code afterward.

```text
Backend manifest + selected service sources
                  │
                  ▼
1. Read configuration and scan declarations with source locations
                  │
                  ▼
2. Resolve bindings and validate a typed intermediate representation (IR)
                  │
                  ▼
3. Emit deterministic Blood files or compare them with disk (--check)
```

The scanner only needs to recognize the supported declarations. It must distinguish doc comments from text inside strings, ordinary comments, and function bodies. Blood's `pkg/syntax` lexer may help. An official parser could later replace the scanner behind the same IR.

### Composition and route IDs

The first version needs a backend declaration, service bindings, and route declarations. Resolve every route against its binding before emitting either registration or dispatch. Retain source locations so errors can point to both declarations involved in a conflict.

- Sort routes by service namespace and operation ID. Allocate internal `u32` IDs within the backend's reserved range. Handwritten routes stay outside that range. Later CRUD groups need five consecutive IDs each.
- Reject range exhaustion, duplicate operation IDs, duplicate method/path pairs after normalization, and generated name collisions. Keep [`ApiRouter`'s registration checks](appframe/api/router.blood) for conflicts with handwritten routes.
- Adding a route may renumber generated constants. Use symbolic constants in backend code and operation IDs in clients. Gaps are harmless.

### Model registries and exposure

When registry generation is added, record schema membership, query graph membership, and exposed CRUD operations independently. Adding a model to the schema must never implicitly make it reachable through queries or publish an endpoint. Reject a query route whose root is absent from its graph.

Preserve service dependencies and subquery dependencies in the IR. For example, [the invoice schema](examples/invoice-service/db/schema.blood) depends on `user_service` and records `CustomerInvoiceSummary`'s dependency on `invoice`. Service-owned registry output should be independent of which backend mounts the service.

## 4. Worked example

### Backend manifest (`examples/backend-example/appframe.toml`)

```toml
namespace = "backend_example"
generated_id_start = 1000
generated_id_end = 1999

[[services]]
namespace = "invoice_service"
source = "../invoice-service"
database_slot = "business"
```

Resolve `source` relative to the manifest. Scan only explicitly listed services, excluding generated files and tests. Verify the service namespace against its package and the backend's declared dependencies. Write `routes_gen.blood` beside the manifest.

The backend binds `invoice_service` to `business`. Another backend can supply a different slot without modifying the service, mirroring Rust's `DatabaseBinding`. The inclusive ID range leaves the existing health, batch, stream, summary, and CRUD IDs untouched.

### Service declaration (`examples/invoice-service/routes.blood`)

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
/// @transactional
/// Sends a batch of invoices and returns placeholder sent IDs matching the input length.
pub fn send_invoice(invoices: [SendInvoice]) -> Vec<InvoiceSentId> needs { appframe.DbSession } {
    ...
}
```

### Validation and authorization

Use structured `/// @key` lines so the source remains valid Blood. The first prototype supports the example's JSON array handler shape, `pub fn name(items: [In]) -> Vec<Out>`, with an optional `needs { appframe.DbSession }`. Parse the immediately following header, including multiline headers. Leave the handler body untouched so callers can test it directly with a provided session.

- Require one `@route`, one `@operation_id`, and exactly one access policy per route block. Initially support `@public` and `@tenant_permission "…"`. Missing policy is an error.
- Reject unknown, malformed, repeated, conflicting, or unattached directives, including typos such as `@tenant_permisson`. Reject unsupported signatures and failure types. Report the file, line, and reason before writing any output.
- For a tenant policy, derive `require_auth`, `scoped_permissions`, and the call to `authorize_tenant_items` from the same IR value. Check the decoded items before invoking the handler. Keep authentication and session provisioning in the backend's outer dispatch layer.
- Resolve `@transactional` to a nonempty slot from the backend binding. Fail generation if the binding is missing. This flag allows the route to join a transactional batch. The backend provides the matching `ApiTransaction` implementation.

### Output (`routes_gen.blood`)

The first route in the reserved range receives ID `1000`. The generated helper requests the effects used by the handler and the authorization check.

```blood
// @generated by appframe_gen — do not edit manually.
namespace backend_example

pub const ROUTE_SEND_INVOICE: u32 = 1000u32

pub fn register_generated_routes(move router: appframe.ApiRouter) -> appframe.ApiRouter fails { appframe.ApiError } {
    let send_invoice_meta = appframe.json_array_route_meta<invoice_service.SendInvoice, invoice_service.InvoiceSentId>("sendInvoice", true)
        .add_scoped_permission("invoice:send")
        .with_transactional(true)
        .add_database_slot("business")
    appframe.ApiRouter.add_http(move router, ROUTE_SEND_INVOICE, .Post, "/api/invoices/send", move send_invoice_meta)?
}

pub fn dispatch_generated_route(route_id: u32, req: appframe.ApiRequest) -> Option<appframe.ApiResponse> needs {
    appframe.DbSession,
    appframe.QueryAuthorizer,
} fails { appframe.ApiError } {
    if route_id == ROUTE_SEND_INVOICE {
        let invoices = req.json<Vec<invoice_service.SendInvoice>>()?
        appframe.authorize_tenant_items(invoices.view_of(), "invoice:send")?
        return .Some(appframe.ApiResponse.ok_json(invoice_service.send_invoice(invoices.view_of())))
    }
    .None
}
```

In [the backend router](examples/backend-example/router.blood), remove the handwritten `ROUTE_SEND_INVOICE` constant and replace the invoice registration with `register_generated_routes(move r)?`. In `BackendDispatch.handle`, return the response on `.Some` and continue to handwritten routes on `.None`. Propagate dispatch errors with `?` so denied requests cannot fall through.

Later, the invoice service's `schema_gen.blood` will provide `invoice_schema() -> appframe.ServiceSchema` and `invoice_query_graph() -> appframe.QueryGraph`.

## 5. Bootstrapping and workflow

Blood 0.0.26 and 0.0.28 both load the application workspace before running a member's entry point. In a two-member reproduction, a missing generated symbol in the backend caused `blood run appframe_gen` to fail before the generator started. Running the tool from its own workspace or using a prebuilt executable succeeded.

Give `tools/workspace.blood` its own `appframe_gen` member. Keep it out of the application [workspace](workspace.blood) and independent of application packages. The proposed commands below run from the repository root.

```sh
# Build the tool even when application sources reference missing generated files.
(cd tools && blood build appframe_gen.main -o ./appframe_gen_bin)

# Regenerate locally and commit the output with the source change.
./tools/appframe_gen_bin --manifest examples/backend-example/appframe.toml
blood check
blood test
```

Commit `*_gen.blood` inside the receiving package's source tree so a fresh clone works with ordinary Blood commands. Mark each file with a generated header, exclude it from scanning, and keep the compiled tool out of version control.

In CI, build the tool as above and run the following **without regenerating first**. `--check` compares expected output with disk without writing files. It exits nonzero for invalid inputs or missing, stale, or obsolete generator-owned output.

```sh
./tools/appframe_gen_bin --manifest examples/backend-example/appframe.toml --check
blood check
blood test
```

## 6. Non-goals

- Building a full Blood parser or type checker.
- Replacing `@deriver` for single-type generation.
- Introducing a custom `service` layer per route. Runtime layers remain available for concerns such as logging, metrics, and test doubles.
- Implementing schema-first SQL-to-model codegen (`appframe-build`).

## 7. Suggested rollout

1. **Fix the handwritten invoice route first.** Add `.with_transactional(true).add_database_slot("business")` to `send_invoice_meta`. Assert both metadata fields and exercise `sendInvoice` inside a transactional batch. Retain the existing [tenant authorization and SDK tests](examples/backend-example/tests/backend_tests.blood).
2. **Add the `OwnerTenantIds` deriver.** Replace the manual `SendInvoice` implementation and verify that it returns the same tenant IDs.
3. **Build the isolated generator.** Implement the manifest, narrow scanner, validated IR, emitter, and read-only `--check`. Test regeneration with missing output, deterministic repeat runs, stale output detection, malformed policies, unsupported signatures, missing slot bindings, and ID conflicts.
4. **Migrate `sendInvoice` end to end.** Generate registration and dispatch together. Remove their handwritten equivalents and run the same regression tests. Verify that changing the backend slot updates metadata without editing the service.
5. **Expand to CRUD and registries.** Reuse the existing CRUD helpers. Test that schema-only models remain absent from the query graph and router, and that service and subquery dependencies survive generation.
6. **Revisit optional features as needed.** Consider DTO mappers and a parser-backed frontend once their benefits justify the extra complexity.
