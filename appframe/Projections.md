# Querying into DTOs

Use a DTO when an endpoint has a fixed response shape. A DTO can request its own
columns and relations, or decode a projection that you build by hand.

## Derive a projection

The [invoice example](../examples/invoice-service/tests/authorization_tests.blood)
uses transparent UUID and money types, a nullable invoice number, a generated
total and a collection of line items.

```blood
@derive(std.Json, appframe.Dto)
@appframe.Dto(model: "InvoiceRow")
pub struct InvoiceRowDto {
    pub description: Option<str>,
    pub total_amount: Money,
}

@derive(std.Json, appframe.Dto)
@appframe.Dto(model: "Invoice")
pub struct InvoiceWithRowsDto {
    pub id: InvoiceId,
    pub number: Option<str>,
    pub total_amount: Money,
    @appframe.Dto(relation: true)
    pub rows: Vec<InvoiceRowDto>,
}
```

Register both models in the endpoint's graph. Use the model name in the attribute
and the projected column or relation name for each field. Mark each relation
explicitly so a nullable column or an array column remains a scalar selection.

| Relation cardinality | DTO field type | When no child matches |
| --- | --- | --- |
| `Many` | `Vec<ChildDto>` | Empty vector |
| `OptionalOne` | `Option<ChildDto>` | `.None` |
| `One` | `ChildDto` | Cardinality error |

```blood
let graph = invoice_query_graph()
let base = Invoice.query().order_by([Invoice.fields().created_at__order.asc()]).limit(20u32)
let query = graph.project<Invoice.Column, InvoiceWithRowsDto>(move base)?
let plan = graph.authorize(query, .Sqlite)?
let invoices = plan.execute_into<InvoiceWithRowsDto>()?
```

`execute_into<T: Dto>()` uses generated code to construct each DTO directly from
database cells. The executor fetches all relation batches in the same read
session, groups child row indices by join key, then decodes the matching rows
in query order. It never encodes a projected row or a stitched DTO as JSON.
Join keys use typed tuple components for hashing and equality.

`std.Json` is optional on wrappers, models and DTOs. The example derives it
for responses and the explicit JSON fallback below. `@derive(appframe.DbType)`
generates `FromDbValue` and `ToDbParam` from the wrapper's single field.
Database validation is independent of custom wire decoders. Place any custom
database invariants in the field's database codec.

Typed filters and mutations pass in-memory values directly to the binder.
`SqlParam.value` still uses the `std.json.Value` container. Constructing that
value does not invoke a JSON writer or parser. A `Vec<u8>` column is a blob.
Other vector columns use `FromDbValue` for their elements. SQLite arrays and
JSON columns use JSON text as their storage format.

The deriver requires a non-generic, non-linear struct with at least one scalar
field. It rejects nested relation wrappers and cycles through annotated relation
fields. A model name is a string, so the compiler cannot verify it against the
endpoint's graph. Keep DTOs finite and small. The descriptor expands the whole
tree before the planner checks the route's depth limit. Hand-written `Dto`
implementations must also avoid recursion.

Projection keeps root filters, ordering and paging. It rejects a query with an
existing selection or includes. The graph checks model names, column names,
relation targets and cardinalities before SQL runs. The planner supplies hidden
join keys and enforces depth limits. Authorization checks the full tree. Use
`graph.plan` only for trusted, unscoped access.

## Decode a custom projection

For per-parent ordering, filtering or paging, build the projection explicitly.
The native decoder checks that the plan exposes every DTO column and matches
its relation tree before executing SQL. Hidden keys cannot satisfy DTO fields.

```blood
let query = graph.parse<Invoice.Column>(r#"{
    "select":["id","number","total_amount"],
    "include":{"rows":{"select":["description","total_amount"],
                       "order_by":["total_amount desc"],"limit":2}}
}"#)?
let invoices = graph.authorize(query, .Sqlite)?.execute_into<InvoiceWithRowsDto>()?
```

## JSON fallback

For a result type that implements only `std.Json`, use
`plan.execute_json_into<T>()` on a trusted or authorized plan. If you already
have a `ProjectedRow`, call `row.decode<T>()?`. These paths encode each stitched
JSON value and decode it through `std.Json`. Derived JSON decoders ignore extra
fields and treat both a missing optional field and an explicit null as `.None`.
Use `execute_typed<Invoice.Select>()` when you need to distinguish those cases.

Both collection APIs report the zero-based root row index for DTO field
decoding errors. The JSON path also reports the JSON byte offset.
