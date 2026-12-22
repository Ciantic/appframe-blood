Always run `blood guide list` first to see all available topics, because this is
using experimental language Blood, which is not yet stable.

This is a Blood package (`package.blood` + `.blood` files).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

## Goals

`appframe` is an overarching library with features such as:

- Defining schema models in Blood structs, which can represent tables, individual subqueries, or views
- Defining foreign keys and relations on each model in type-safe ways
- Supporting navigation properties on relations
- Defining service schemas as collections of tables, queries, views, etc. to build the full schema for a service
