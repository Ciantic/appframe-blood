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
