# Typed writes

`@derive(appframe.Table)` generates four batch builders. Pass a slice of the model's companion inputs. Execution needs an `appframe.DbSession` and can fail with `appframe.DbError`.

```blood
let created = Todo.insert([
    Todo.Insert { title: "Check the invoice" },
    Todo.Insert { title: "Send the receipt" },
]).execute_full()?

let changed = Todo.patch([
    Todo.Patch { id: created[0].id, done: .Set { value: true } },
]).returning([.Id, .Done]).execute()?

let removed = Todo.delete([
    Todo.Delete { id: created[1].id },
]).returning([.Id]).execute()?
```

- `execute_full()` returns a vector of the original model and requires all columns.
- `execute()` returns one `MutationResult` per input in order. Each has an `action` of `.Inserted`, `.Updated`, or `.Deleted` and a JSON object in `row`. The default projection contains all columns.
- `plan(.Postgres)` and `plan(.Sqlite)` return statements and ordered bind parameters without database access. Each step has a primary statement and an optional merge fallback. Only SQLite has a live adapter.

## Defaults and patches

On insert, omit optional values to use database defaults or SQL NULL. Generated and read-only columns stay out of insert inputs. An explicit value for an `.Always` identity is rejected.

For a Blood-generated UUIDv7, materialize defaults once before planning or executing. This step needs `std.sys.Clock` and `std.sys.Random`. A dialect-specific SQL default takes precedence. The only supported Blood generator is `uuidv7`.

```blood
let created = Invoice.insert([Invoice.Insert { tenant_id }])
    .with_defaults(.Sqlite)?
    .execute_full()?
let invoice = created[0]
let result = Invoice.patch([Invoice.Patch {
    id: invoice.id,
    tenant_id,
    version: invoice.version,
    notes: .Clear,
    number: .Set { value: "INV-100" },
}]).returning([.Id, .Version]).execute()?
```

Typed mutation builders collect parameters through `ToDbParam` without serializing inputs. Use `execute_full()` to decode returned database rows directly into models.

Pass patch inputs directly to the builder. Its generated field collector skips `.Unchanged`, binds `.Set`, and writes SQL NULL for `.Clear` on nullable columns. Ordinary JSON serialization of a patch can lose the distinction between omitted and cleared fields. Empty patches and clears of required fields fail validation.

Updates match all primary key, tenant and expected version fields in the same statement. They increment the version and refresh a writable `updated_at`. Delete uses the same guards. A missing row, wrong guard or stale version produces `DbError.Conflict` with the zero-based batch index. Supply tenant values from trusted request state and check write permissions in the application. The query authorizer applies to reads.

## Merge and transactions

`Model.merge` accepts `Model.Insert` entries. On a versioned table, omit the version for insert-only or supply it for update-only. A stale version never creates a row. On an unversioned table, a complete key triggers an update followed by an insert if no row matched. A missing generated key selects insert-only. Omitted optional fields stay unchanged on update. Use patch to explicitly clear a field.

Each nonempty batch runs in one transaction, using an immediate transaction on SQLite or a savepoint inside an existing transaction. A failure during execution or decoding rolls back the batch. Transaction and savepoint callbacks return owned values. SQLite returns the values from the statement's `RETURNING` clause. Read the row again if an AFTER trigger changes it.

## Scoped CRUD routes

Use `ServiceRouter.add_route` to compose model routes and custom endpoints. A `.Crud` binding registers GET, POST, PATCH, PUT and DELETE at one path. A `.Column` binding registers only GET. A `{fn}.Route` witness includes a custom `@derive(appframe.Route)` operation in both the route set and its derived `ApiDispatch` layer.

```blood
@derive(appframe.RouteSet)
@appframe.RouteSet(slot: "business")
pub struct InvoiceRoutes {
    invoices: Invoice.Crud,
    customerInvoiceSummaries: CustomerInvoiceSummary.Column,
    sendInvoice: send_invoice.Route,
}

pub fn build_router() -> appframe.ApiRouter fails { appframe.ApiError } {
    let routes = InvoiceRoutes.routes()
    appframe.ServiceRouter.new(invoice_query_graph())
        .add_route(routes.invoices.at("/api/invoices"))?
        .add_route(routes.customerInvoiceSummaries.at("/api/customer-invoice-summaries"))?
        .add_route(routes.sendInvoice)?
        .build()
}
```

Each call rejects empty or duplicate operation names and duplicate routes. HTTP and stream routes share one operation namespace. The resulting `ApiRouter` accepts additional endpoints through `.add_route()`, including `health_route`, `batch_route` and `push_stream_route`.

`@derive(appframe.RouteSet)` (and `@derive(appframe.CrudRouter)`) automatically generates `layer {T}.Dispatch(graph: appframe.QueryGraph): appframe.ApiDispatch` alongside `{T}.dispatch(operation_id, req, graph)`. Provide `InvoiceRoutes.Dispatch(invoice_query_graph())` together with a database session, query and mutation authorizers, clock and random services — no hand-written `ApiDispatch` layer is needed. Unknown operations fail with `ApiError.NotFound`.

- The field name becomes the operation prefix, such as `invoices.query` or `invoices.patch`. Renaming a field changes SDK operation names.
- A read-only binding such as `customerInvoiceSummaries: CustomerInvoiceSummary.Column` registers `customerInvoiceSummaries.query`. Reordering fields leaves operation names unchanged.
- The slot defaults to `"db"`. Use the same slot in `dispatch_with_batch` so transactional batches use the correct session.
- The derived routes use scoped write permissions and describe mutation bodies as arrays of JSON values. Runtime decoding uses the generated input types. For global write permissions or explicit input schemas, use `add_crud_routes` and `crud_try_dispatch` directly.

## HTTP routes for pure operations

Use `@derive(appframe.Route)` on a pure function. The derive reads one HTTP directive from the function's `///` comments at compile time. The backend can apply `.with_require_auth()` to all routes registered so far and then add public endpoints such as health.

```blood
/// @get /health not_batchable no_ws
@derive(appframe.Route)
pub fn health() -> str { "ok" }
```

- `@get` accepts a parameterless operation. `@post`, `@put`, `@patch` and `@delete` accept zero parameters or one JSON body. A slice parameter reads a JSON array. Results serialize as JSON.
- `not_batchable` excludes an endpoint from batches. `no_ws` disables WebSocket RPC.
- With no permission directive the handler needs no authorizer. The backend controls authentication.
- `@permission docs:read` requires authentication and checks the global permission.
- `@tenant_permission invoice:send` requires authentication and checks every owner of the input or input items. Empty arrays and inputs without owners use the current authorization scope. Choose at most one permission directive.

```blood
@derive(Eq, Show, std.Json, appframe.Schema, appframe.OwnerTenantIds)
pub struct SendInvoice {
    pub id: InvoiceId,
    pub tenant_id: TenantId,
}

/// @tenant_permission invoice:send
/// @post /api/invoices/send
@derive(appframe.Route)
pub fn send_invoice(invoices: [SendInvoice]) -> Vec<InvoiceSentId> {
    // Business logic
}
```

The derive reads the input and output types from the signature and converts the function name to camelCase for the operation ID. HTTP dispatch, batch dispatch, WebSocket RPC and SDK generation all use this same name. Renaming a function changes its public operation ID. Both item types need `std.Json` and `appframe.Schema`. Deriving `appframe.OwnerTenantIds` delegates to the implementation on the `tenant_id` field’s type. Implement the trait manually for payloads with multiple owners.

Add `sendInvoice: send_invoice.Route` to your `@derive(appframe.RouteSet)` or `@derive(appframe.CrudRouter)` struct so it is registered and dispatched automatically through the derived `{T}.Dispatch(graph)` layer. For standalone endpoints outside a `RouteSet`, you can still register `send_invoice.route()` and call `send_invoice.operation_id()` / `send_invoice.handle(req)` directly.

Direct calls to `send_invoice(invoices)` run only the business logic. Callers outside the router are responsible for authorization.

The existing `@derive(appframe.CrudRouter)` form also supports paths directly on fields through `path` for CRUD, `get` for read-only queries, and `{fn}.Route` for custom endpoints. It generates `.router(graph)?`, `.dispatch(...)`, and `layer {T}.Dispatch(graph)` for callers that prefer automatic registration.

See the [invoice service router](../examples/invoice-service/router.blood), the [backend router](../examples/backend-example/router.blood) and its [authentication and session wiring](../examples/backend-example/auth.blood).
