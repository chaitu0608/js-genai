---
name: js-genai
description: Use Google Gen AI SDK (JS/TS) (The official TypeScript/JavaScript SDK for Gemini and Vertex AI.) when the task needs the brains layer of an agent swarm. Covers install, quick start and wiring.
---

# Google Gen AI SDK (JS/TS)

Written by Chaitanya Dhamdhere for Agent Stack. Upstream: https://github.com/googleapis/js-genai (Apache-2.0).

## When to use

The lowest-level brain. Use it when one agent needs direct, dependency-light access to Gemini — inside a Next.js route, a worker, a CLI or a browser extension.

## Install

```bash
npm install @google/genai
```

## Minimal working example

```ts
import { GoogleGenAI } from '@google/genai';

const ai = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY });

const res = await ai.models.generateContent({
  model: 'gemini-flash-latest',
  contents: 'Plan three subtasks for researching vector databases.',
});
console.log(res.text);
```

## Steps

1. Create an API key in Google AI Studio and export GEMINI_API_KEY.
2. Install @google/genai.
3. Call ai.models.generateContent / generateContentStream.
4. Add tools (function declarations) and responseSchema when the agent must act or return JSON.

## Rules

- Check the official docs before relying on an API detail: https://googleapis.github.io/js-genai/
- Ask the user before any action that sends, deploys, deletes or spends money.
- Keep secrets in environment variables, never in code or commits.
