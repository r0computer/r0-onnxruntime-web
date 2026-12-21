# @r0computer/onnxruntime-web

A WebAssembly runtime for ONNX models in the browser: the single-file build with SIMD and threads, and nothing else
(no WebGPU or WebGL back ends, no extra dependencies), so it can be self-hosted and pinned by hash.

r0 uses it to run speech recognition on your device, so your voice never leaves it.

## Install

```sh
npm install @r0computer/onnxruntime-web
```

## Quick start

```js
import * as ort from '@r0computer/onnxruntime-web';

ort.env.wasm.wasmPaths = '/ort/'; // where you serve dist/ort-wasm-simd-threaded.{mjs,wasm}
const session = await ort.InferenceSession.create('/models/model.onnx');
const out = await session.run({ input: new ort.Tensor('float32', data, [1, data.length]) });
```

## API

The standard ONNX runtime web API: `InferenceSession.create`, `session.run`, `Tensor`, and `env.wasm` settings
(`wasmPaths`, `numThreads`, `simd`). Type definitions are in `types.d.ts`.

## Security notes

- Serve the `.wasm` and `.mjs` files from your own origin and pin them by hash (r0 does).
- Threads need cross-origin isolation (COOP and COEP headers); without them the runtime falls back to one thread.

## Licence

MIT (see LICENSE and ThirdPartyNotices.txt). Repackaged by r0, 2026; the code and its copyright notices are unchanged.
