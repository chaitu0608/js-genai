# Google Gen AI SDK (JS/TS) in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [googleapis/js-genai](https://github.com/googleapis/js-genai) by Google · License: Apache-2.0 (see LICENSE).

**Layer:** Brains — The models and frameworks that think: call Gemini, orchestrate flows, run pipelines.

## What it is

A thin, typed client for the Gemini API and Vertex AI. It covers text and multimodal generation, streaming, function calling, structured JSON output, embeddings, file uploads, context caching, image and video generation and the Live (real-time audio/video) API.

## Its job in a swarm

The lowest-level brain. Use it when one agent needs direct, dependency-light access to Gemini — inside a Next.js route, a worker, a CLI or a browser extension.

## Install

```bash
npm install @google/genai
```

## Quick start

```ts
import { GoogleGenAI } from '@google/genai';

const ai = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY });

const res = await ai.models.generateContent({
  model: 'gemini-flash-latest',
  contents: 'Plan three subtasks for researching vector databases.',
});
console.log(res.text);
```

## Wiring it in, step by step

1. Create an API key in Google AI Studio and export GEMINI_API_KEY.
2. Install @google/genai.
3. Call ai.models.generateContent / generateContentStream.
4. Add tools (function declarations) and responseSchema when the agent must act or return JSON.

## Works well with

- **Genkit (AI Flow Kit)** — Open-source framework for AI apps and agents in TypeScript, Go and Python. ([mirror](https://github.com/chaitu0608/ai-flow-kit))
- **Mem0** — A memory layer so agents remember users, decisions and past runs. ([mirror](https://github.com/chaitu0608/mem0))
- **Langfuse** — Open-source tracing for every step, token and dollar of every run. ([mirror](https://github.com/chaitu0608/langfuse))

## Check it is connected

Run `npx github:chaitu0608/agent-stack doctor` — it runs `npm ls -g @google/genai --depth=0` and reports this tool on the Agent Stack dashboard.

## Official documentation

https://googleapis.github.io/js-genai/
