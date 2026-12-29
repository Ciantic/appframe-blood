# Todo queries

Run `blood run` from this directory. The server starts with an empty in-memory SQLite database. Create a Todo, then request only the titles of unfinished tasks.

```sh
curl -H 'Content-Type: application/json' -d '{"title":"Try Blood"}' http://127.0.0.1:8080/todos
curl -G http://127.0.0.1:8080/todos/query \
  --data-urlencode 'q={"select":["title"],"filters":{"done":false},"order_by":["id desc"],"limit":10}'
```

Send the same query as a JSON-RPC text frame to `ws://127.0.0.1:8080/ws`. The `q` parameter is a string.

```json
{"jsonrpc":"2.0","id":1,"method":"query_todos","params":{"q":"{\"select\":[\"title\"],\"filters\":{\"done\":false},\"order_by\":[\"id desc\"],\"limit\":10}"}}
```

HTTP returns `[{"title":"Try Blood"}]`. WebSocket returns the same array in `result`. Both accept JSON or Base64-encoded JSON in `q`. Omitting `q` selects all columns and defaults to 50 rows. Use `offset` and `limit` to page through results, up to 1,000 rows per request. The original `GET /todos` and `list_todos` operations still return the full list.

Sort by `id`, `title`, or `done`. Filter by equality on any column, by membership with `id__any`, or by `title__neq` and `title__like`. Invalid queries return HTTP 400 or a JSON-RPC error.

This demo has one public list. Its `TodoReadAccess` layer grants global `todos:read` access. Replace it with a policy based on authenticated request state before serving private data. Writes have no permission checks.
