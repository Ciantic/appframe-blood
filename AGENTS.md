Always run `blood guide list` first to see all available topics, because this is
using experimental language Blood, which is not yet stable.

This is a Blood package (`package.blood` + `.blood` files).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

## TypeScript SDK

Whenever a change could affect `sdk-ts`, always regenerate the SDK from the
example backend and run both the TypeScript checks and SDK tests. This includes
changes to the generator, backend routes or schemas, and SDK runtime.

From the repository root, run `pnpm --dir sdk-ts typecheck` and
`pnpm --dir sdk-ts test`. Both commands automatically regenerate
`sdk-ts/src/generated/` using `blood run backend_example.main -- --sdk-ts`.

## Roadmap

See [ROADMAP.md](ROADMAP.md) for the `appframe` architecture and progress (adapted from `/home/jarppa/projects/rust/app-frame/`).
