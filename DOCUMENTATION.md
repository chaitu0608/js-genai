# js-genai — Project Documentation

This document explains what this repository is, how it is organised, how the
SDK works internally, and how to build, test and use it.

> **Origin and license.** The source code in this repository comes from
> Google's open-source [`googleapis/js-genai`](https://github.com/googleapis/js-genai)
> project (published on npm as `@google/genai`, version 3.6.1 at the time of
> copying). It is distributed under the Apache License 2.0 — see [`LICENSE`](LICENSE).
> The original copyright headers in the source files are kept as the license
> requires. This documentation file is our own addition.

---

## Table of contents

1. [What the SDK does](#1-what-the-sdk-does)
2. [Quick start](#2-quick-start)
3. [Authentication: Gemini API vs Vertex AI](#3-authentication-gemini-api-vs-vertex-ai)
4. [The `GoogleGenAI` client and its modules](#4-the-googlegenai-client-and-its-modules)
5. [Common usage examples](#5-common-usage-examples)
6. [Repository layout](#6-repository-layout)
7. [Internal architecture](#7-internal-architecture)
8. [Package entry points](#8-package-entry-points)
9. [Building](#9-building)
10. [Testing](#10-testing)
11. [Linting, formatting and docs generation](#11-linting-formatting-and-docs-generation)
12. [Dependencies](#12-dependencies)
13. [Contributing workflow for this repo](#13-contributing-workflow-for-this-repo)

---

## 1. What the SDK does

`js-genai` is a TypeScript/JavaScript client library for Google's generative AI
models (the Gemini family, Imagen, Veo, Lyria and others). One client object
gives you access to:

- **Text and multimodal generation** — prompt with text, images, audio, video
  or files and get text (or structured JSON) back, either all at once or as a
  stream.
- **Chat** — multi-turn conversations that keep history for you.
- **Function calling** — let the model call your own functions, including
  *automatic function calling* (AFC) where the SDK runs the loop for you, and
  tools exposed through the Model Context Protocol (MCP).
- **Image, video and music generation** — Imagen image generation/editing/
  upscaling, Veo video generation, Lyria music.
- **Embeddings and token counting** — vectors for search/RAG, plus local and
  remote token counting.
- **Files, caches, batches, tuning, file-search stores** — managing uploaded
  files, context caching, batch jobs, fine-tuning jobs and retrieval stores.
- **Live API** — low-latency, bidirectional real-time sessions over WebSockets
  (voice and video).
- **Interactions** — the newer agent/interactions API surface.

It runs in **Node.js (>= 22)** and in **browsers**, with a separate build for
each.

## 2. Quick start

```bash
npm install            # install dependencies for development
npm run build          # build dist/ (see section 9)
```

Using the library in an app (published package name `@google/genai`):

```ts
import {GoogleGenAI} from '@google/genai';

const ai = new GoogleGenAI({apiKey: process.env.GEMINI_API_KEY});

const response = await ai.models.generateContent({
  model: 'gemini-2.5-flash',
  contents: 'Explain how a rainbow forms in two sentences.',
});

console.log(response.text);
```

## 3. Authentication: Gemini API vs Vertex AI

The client talks to one of two backends. Which one is decided by the options
passed to the constructor (see `src/client.ts`):

| Backend | How to select | Credentials |
|---|---|---|
| **Gemini Developer API** | default (`vertexai` not set / `false`) | `apiKey` (from Google AI Studio) |
| **Vertex AI (Google Cloud)** | `vertexai: true` (or `enterprise: true`) | `project` + `location`, using Google Cloud Application Default Credentials; an API key is also supported |

```ts
// Gemini Developer API
const ai = new GoogleGenAI({apiKey: 'GEMINI_API_KEY'});

// Vertex AI
const ai = new GoogleGenAI({
  vertexai: true,
  project: 'my-gcp-project',
  location: 'us-central1',
});
```

Environment variables are also read in Node.js, so you can configure the
client without passing options:

- `GEMINI_API_KEY` / `GOOGLE_API_KEY`
- `GOOGLE_GENAI_USE_VERTEXAI=true`
- `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION`

Other useful options:

- `apiVersion` — choose e.g. `'v1'` or `'v1alpha'` instead of the default
  version (`src/_api_default_version.ts`).
- `httpOptions` — custom base URL, headers, timeout.

Auth is platform-specific: `src/node/_node_auth.ts` uses
`google-auth-library` (ADC, service accounts), while `src/web/_web_auth.ts`
only supports API keys. **Never ship an API key in browser code you serve to
the public** — use a backend proxy or ephemeral tokens (`ai.authTokens`).

## 4. The `GoogleGenAI` client and its modules

`GoogleGenAI` (`src/client.ts`, extended for Node in `src/node/node_client.ts`
and for browsers in `src/web/web_client.ts`) builds one shared `ApiClient` and
hangs a set of feature modules off it:

| Property | Source file | Purpose |
|---|---|---|
| `ai.models` | `src/models.ts` | `generateContent`, `generateContentStream`, `embedContent`, `generateImages`, `editImage`, `upscaleImage`, `recontextImage`, `segmentImage`, `generateVideos`, `countTokens`, `computeTokens`, `list`/`get`/`update`/`delete` models |
| `ai.chats` | `src/chats.ts` | `create()` returns a `Chat` with `sendMessage` / `sendMessageStream` and managed history |
| `ai.files` | `src/files.ts`, `src/node/node_files.ts` | upload, list, get, download, delete files |
| `ai.caches` | `src/caches.ts` | context caching (create, list, get, update, delete cached content) |
| `ai.batches` | `src/batches.ts` | batch prediction / batch embedding jobs |
| `ai.tunings` | `src/tunings.ts` | supervised fine-tuning jobs |
| `ai.operations` | `src/operations.ts` | polling long-running operations (e.g. video generation) |
| `ai.live` | `src/live.ts`, `src/music.ts` | real-time WebSocket sessions (`ai.live.connect`) and live music |
| `ai.authTokens` | `src/tokens.ts` | create short-lived ephemeral tokens for client-side use |
| `ai.fileSearchStores` | `src/filesearchstores.ts`, `src/documents.ts` | retrieval stores and their documents |
| `ai.interactions` | `src/gaos/` | the Interactions / agents API (lazily created) |

Supporting modules:

- `src/types.ts` — every public request/response type and enum (very large,
  mostly generated).
- `src/pagers.ts` — `Pager` helper so `list()` calls can be iterated with
  `for await`.
- `src/errors.ts` — `ApiError` and related error classes.
- `src/_afc.ts` — automatic function-calling loop.
- `src/mcp/_mcp.ts` — adapts MCP clients into tools (`mcpToTool`).
- `src/_transformers.ts`, `src/_base_transformers.ts` — normalise
  user-friendly inputs (e.g. a plain string) into full API shapes.

## 5. Common usage examples

**Streaming**

```ts
const stream = await ai.models.generateContentStream({
  model: 'gemini-2.5-flash',
  contents: 'Write a short poem about the sea.',
});
for await (const chunk of stream) {
  process.stdout.write(chunk.text ?? '');
}
```

**Chat**

```ts
const chat = ai.chats.create({model: 'gemini-2.5-flash'});
const r1 = await chat.sendMessage({message: 'Hi, my name is Sam.'});
const r2 = await chat.sendMessage({message: 'What is my name?'});
console.log(r2.text);
```

**Structured JSON output**

```ts
import {Type} from '@google/genai';

const res = await ai.models.generateContent({
  model: 'gemini-2.5-flash',
  contents: 'List three fruits with their colours.',
  config: {
    responseMimeType: 'application/json',
    responseSchema: {
      type: Type.ARRAY,
      items: {
        type: Type.OBJECT,
        properties: {name: {type: Type.STRING}, colour: {type: Type.STRING}},
      },
    },
  },
});
console.log(JSON.parse(res.text!));
```

**Function calling**

```ts
const res = await ai.models.generateContent({
  model: 'gemini-2.5-flash',
  contents: 'What is the weather in Paris?',
  config: {
    tools: [{
      functionDeclarations: [{
        name: 'getWeather',
        description: 'Get current weather for a city',
        parametersJsonSchema: {
          type: 'object',
          properties: {city: {type: 'string'}},
          required: ['city'],
        },
      }],
    }],
  },
});
console.log(res.functionCalls);
```

**Uploading a file (Node)**

```ts
const file = await ai.files.upload({file: 'report.pdf'});
const res = await ai.models.generateContent({
  model: 'gemini-2.5-flash',
  contents: [
    {fileData: {fileUri: file.uri, mimeType: file.mimeType}},
    'Summarise this document.',
  ],
});
```

**Embeddings**

```ts
const emb = await ai.models.embedContent({
  model: 'gemini-embedding-001',
  contents: 'Hello world',
});
console.log(emb.embeddings?.[0].values?.length);
```

More than 50 runnable examples live in [`sdk-samples/`](sdk-samples) — see its
own README for how to run them.

## 6. Repository layout

```
.
├── src/                    SDK source (TypeScript)
│   ├── client.ts           GoogleGenAI base client
│   ├── index.ts            main public exports
│   ├── models.ts …         one file per feature module (see section 4)
│   ├── types.ts            public types
│   ├── _api_client.ts      HTTP layer: URLs, headers, retries, streaming
│   ├── converters/         request/response converters per module
│   ├── node/               Node-specific client, auth, uploads, websockets
│   ├── web/                browser-specific client, auth, uploads, websockets
│   ├── cross/              cross-platform fallbacks + SentencePiece tokenizer
│   ├── tokenizer/          local tokenizer entry points (node / web)
│   ├── mcp/                Model Context Protocol integration
│   ├── gaos/               Interactions / agents API client
│   └── vertex_internal/    internal Vertex-only entry point
├── test/
│   ├── unit/               Jasmine unit tests
│   ├── system/             system tests (real API or recorded replays)
│   └── packaging/          checks the built package can be imported
├── tests/data/             test fixtures
├── sdk-samples/            runnable usage examples
├── google_samples/         additional samples
├── docs/                   generated TypeDoc HTML reference
├── api-report/             API Extractor reports (public API snapshot)
├── scripts/                build / docs / release helper scripts
├── patches/                patch-package patches applied at build time
├── node/, web/             package.json shims for the /node and /web subpaths
├── rollup.config.mjs       bundler config producing dist/
├── api-extractor*.json     API Extractor configs (one per entry point)
├── tsconfig.json           TypeScript config
├── eslint.config.mjs, .prettierrc   lint / format configs
├── typedoc.json            docs generator config
├── release-please-*.json, CHANGELOG.md, releases.txt   release tooling
├── codegen_instructions.md guidance for writing code that uses the SDK
└── CONTRIBUTING.md         upstream contribution guide
```

## 7. Internal architecture

### Request flow

```
your code
   │  ai.models.generateContent({...})
   ▼
Feature module (src/models.ts)
   │  1. transformers normalise inputs (_transformers.ts)
   │  2. converters map to Gemini-API or Vertex shape (converters/_models_converters.ts)
   ▼
ApiClient (src/_api_client.ts)
   │  builds URL (_base_url.ts), adds auth headers (Auth impl),
   │  sends via fetch, handles retries (p-retry), parses SSE streams
   ▼
Gemini API  or  Vertex AI endpoint
   │
   ▼  response JSON
Converters map back → typed response (types.ts) → your code
```

### Why converters exist

The Gemini Developer API and Vertex AI accept slightly different JSON for the
same operation. Each module calls a `…ToMldev` or `…ToVertex` converter
depending on `apiClient.isVertexAI()`, so the public TypeScript types stay the
same no matter which backend you use. These converter files are largely
code-generated — avoid hand-editing them unless you know the generator output.

### Platform abstraction

Anything that differs between Node and browsers sits behind a small interface,
with one implementation per platform:

| Concern | Interface | Node | Browser |
|---|---|---|---|
| Auth | `_auth.ts` | `node/_node_auth.ts` | `web/_web_auth.ts` |
| File upload | `_uploader.ts` | `node/_node_uploader.ts` | `web/_browser_uploader.ts` |
| File download | `_downloader.ts` | `node/_node_downloader.ts` | `web/_browser_downloader.ts` |
| WebSocket | `_websocket.ts` | `node/_node_websocket.ts` (`ws`) | `web/_browser_websocket.ts` |
| Tokenizer | — | `node/local_tokenizer.ts` | `web/local_tokenizer.ts` |

`src/cross/` holds versions used by the universal build that throw a helpful
error when a platform-specific feature is unavailable.

### Automatic function calling

When `config.tools` contains callable tools (or MCP clients), `_afc.ts` runs a
loop: call the model → run the requested functions → send the results back →
repeat, until the model returns a final answer or the maximum number of remote
calls is reached (`automaticFunctionCalling.maximumRemoteCalls`).

### Live API

`ai.live.connect()` opens a WebSocket (`_websocket.ts` implementations),
sends a setup message and returns a `Session` that you use to send realtime
input (audio/video/text) while receiving model messages through callbacks.
Converters in `converters/_live_converters.ts` translate messages for each
backend.

### Local tokenizer

`src/cross/sentencepiece/` contains a SentencePiece model parser
(`sentencepiece_model.pb.js` is generated from the `.proto` with
`npm run generate-proto`). It lets you count tokens offline through the
`/tokenizer` entry point.

## 8. Package entry points

Defined in `package.json` → `exports`, produced by Rollup into `dist/`:

| Import path | Built file | Use for |
|---|---|---|
| `@google/genai` | `dist/node/index.mjs` (Node), `dist/web/index.mjs` (browser) | normal use; picks the right build automatically |
| `@google/genai/node` | `dist/node/index.mjs` | force the Node build |
| `@google/genai/web` | `dist/web/index.mjs` | force the browser build |
| `@google/genai/tokenizer` | `dist/tokenizer/node.mjs` | local token counting |
| `@google/genai/vertex_internal` | `dist/vertex_internal/index.js` | internal Vertex helpers |

Both ESM (`.mjs`) and CommonJS (`.cjs`) are produced for Node.

## 9. Building

Requirements: Node.js **22 or newer** and npm.

```bash
npm install
npm run build
```

`npm run build` does the following:

1. `patch-package` — applies fixes in `patches/` to dependencies.
2. `rollup -c` — compiles TypeScript and bundles each entry point into `dist/`.
3. `scripts/build_api_reports.sh` — runs API Extractor to roll up `.d.ts`
   files and compare the public API with `api-report/`.
4. `scripts/ignore_missing_mcp_dep.js` — makes the optional MCP peer
   dependency safe to omit.

If you intentionally change the public API, regenerate the reports with the
`api-extractor:dev:*` scripts and commit the updated files in `api-report/`.

## 10. Testing

| Command | What it runs |
|---|---|
| `npm run unit-test` | compiles with `tsc` and runs Jasmine tests in `test/unit/` — no network needed |
| `npm run system-test` | system tests in `test/system/` against the real API (needs credentials) |
| `npm run test-server-tests` | system tests replayed from recordings in `test/system/recordings/` — no real API calls |
| `npm run test-server-tests:record` | re-records those replays against the real API |
| `npm run coverage-report` | generates a coverage report |

For system tests, set `GEMINI_API_KEY` for the Gemini API, or
`GOOGLE_GENAI_USE_VERTEXAI=true` with `GOOGLE_CLOUD_PROJECT` and
`GOOGLE_CLOUD_LOCATION` for Vertex AI.

## 11. Linting, formatting and docs generation

```bash
npm run lint         # ESLint
npm run lint-fix     # ESLint with auto-fix
npm run format       # Prettier on .ts / .mjs / .json
npm run docs         # TypeDoc → docs/
```

The HTML API reference in `docs/` can be opened directly in a browser
(`docs/index.html`).

## 12. Dependencies

Runtime:

- `google-auth-library` — Google Cloud credentials for Vertex AI (Node).
- `ws` — WebSocket client for the Live API in Node.
- `p-retry` — retry with backoff for HTTP requests.
- `protobufjs` — parsing SentencePiece models for the local tokenizer.

Optional peer dependency:

- `@modelcontextprotocol/sdk` — only needed if you use MCP tools.

Development: TypeScript, Rollup, API Extractor, Jasmine, ESLint/gts,
Prettier, TypeDoc, c8/nyc for coverage.

## 13. Contributing workflow for this repo

1. Create a branch: `git checkout -b feature/my-change`.
2. Make changes in `src/` and add or update tests in `test/unit/`.
3. Run `npm run lint`, `npm run unit-test` and `npm run build`.
4. Commit and open a pull request.

Upstream's own guidelines are in [`CONTRIBUTING.md`](CONTRIBUTING.md); release
history is in [`CHANGELOG.md`](CHANGELOG.md).
