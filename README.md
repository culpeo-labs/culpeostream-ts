# culpeostream-ts

TypeScript implementation of [CulpeoStream](https://github.com/culpeo-labs/culpeostream-spec) for browsers and Node.js.

## Packages

| Package | Description |
|---------|-------------|
| `culpeostream` | Core protocol types, frame codec, session state machine |
| `culpeostream-client` | Browser + Node.js client with `@culpeo/async-ws` |
| `culpeostream-server` | Node.js server with `ws` + `@culpeo/async-ws` |
| `culpeostream-wasm` | WebAssembly-accelerated parser/serializer (Emscripten) |
| `culpeostream-http2` | HTTP/2 transport (Node.js `http2` module) |

## Getting Started

```ts
import { CulpeoStreamClient } from 'culpeostream-client';

const client = new CulpeoStreamClient('wss://example.com/culpeo');
await client.connect();
```

## Building

```bash
npm ci
npm test
```

## WASM

The WASM parser/serializer is pre-built. To rebuild from source (requires Emscripten):

```bash
source /path/to/emsdk/emsdk_env.sh
make -C packages/culpeostream-wasm wasm
```

The C++ sources are vendored in `packages/culpeostream-wasm/cpp-src/` (sourced from [culpeostream-cpp](https://github.com/culpeo-labs/culpeostream-cpp)).

## Specification

See [culpeo-labs/culpeostream-spec](https://github.com/culpeo-labs/culpeostream-spec).
