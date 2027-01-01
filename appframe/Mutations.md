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

For models deriving both `std.Json` and `appframe.Table`, declare a group of authenticated routes once. Each field uses the generated `.Crud` companion to carry the model, column and input types at compile time. No instance of the group is needed.

```blood
@derive(appframe.CrudRouter)
@appframe.CrudRouter(slot: "business")
pub struct InvoiceRoutes {
    @appframe.CrudRouter(path: "/api/invoices")
    invoices: invoice_service.Invoice.Crud,
}
```

Build with `InvoiceRoutes.router(graph)?`. In your authenticated `ApiDispatch` layer, call `InvoiceRoutes.dispatch(route_id, req, graph)?` after handling custom routes. Provide the same query graph, a database session, query and mutation authorizers, clock and random services. Unknown IDs fail with `ApiError.NotFound`.

- The field name becomes the operation prefix, such as `invoices.query` or `invoices.patch`. Renaming a field changes SDK operation names.
- Fields receive ID ranges 100–104, 200–204 and so on in declaration order. Reserve these ranges when adding custom routes. Reordering fields changes internal IDs.
- The slot defaults to `"db"`. Use the same slot in `dispatch_with_batch` so transactional batches use the correct session.
- The derived routes use scoped write permissions and describe mutation bodies as arrays of JSON values. Runtime decoding uses the generated input types. For custom IDs, global write permissions or explicit input schemas, use `add_crud_routes` and `crud_try_dispatch` directly.

See the [backend router](../examples/backend-example/router.blood) and its [authentication and session wiring](../examples/backend-example/auth.blood).
