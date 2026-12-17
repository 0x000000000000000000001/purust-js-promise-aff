# purust-js-promise-aff

Native Purust port of [`purescript-js-promise-aff`](https://github.com/purescript-contrib/purescript-js-promise-aff), providing interop between `Effect.Aff` and `Promise` via `purust-js-promise` and `purust-aff`.

## Installation

Add `js-promise-aff` to your package dependencies and point `extraPackages` to this checkout in `spago.yaml`:

```yaml
workspace:
  extraPackages:
    js-promise-aff:
      path: ../purust-js-promise-aff
```

## Rust tests

Run the test suite with:

```sh
./bin/test
```

Pass `-c` (`./bin/test -c`) to clear `.spago` and `.cache` before fetching
dependencies, or set `PURUST_BIN=/path/to/purust` to select a specific compiler
binary.

## Documentation

Module documentation is [published on Pursuit](https://pursuit.purescript.org/packages/purescript-js-promise-aff).
