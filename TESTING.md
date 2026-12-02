# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **Build and 935 tests passed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| install | PASS | 119s | `npm ci --no-audit --no-fund` |
| build | PASS | 23s | `npm run build 2>&1 \| tail -5` |
| unit-test | PASS | 14s | `npm run unit-test 2>&1 \| tail -25` |

## What this means

`npm ci`, `npm run build` and `npm run unit-test` pass: 935 specs, 0 failures.

## Output

<details><summary>install — PASS</summary>

```text
[36mWriting package typings: ./dist/genai.d.ts[39m
API Extractor completed successfully
API Extractor completed successfully
API Extractor completed successfully
Editing rolled up .d.ts files for optional type dependency...
Processing file: dist/node/node.d.ts
Successfully modified dist/node/node.d.ts
Processing file: dist/web/web.d.ts
Successfully modified dist/web/web.d.ts
Processing file: dist/genai.d.ts
Successfully modified dist/genai.d.ts
Processing file: dist-private/index.d.ts
File not found: ./dist-private/index.d.ts. Skipping.
added 781 packages in 2m
```

</details>

<details><summary>build — PASS</summary>

```text
Successfully modified dist/web/web.d.ts
Processing file: dist/genai.d.ts
Successfully modified dist/genai.d.ts
Processing file: dist-private/index.d.ts
File not found: ./dist-private/index.d.ts. Skipping.
```

</details>

<details><summary>unit-test — PASS</summary>

```text
................[31mHello World
[0m
[34mHello World again
[0m
.[31mHello World
[0m
[34mHello World again
[0m
.....[31mHello World
[0m
....................................................................................................................................................................................
935 specs, 0 failures
Finished in 5.14 seconds
Randomized with seed 51408 (jasmine --random=true --seed=51408)
```

</details>


## Agent Stack guide check

Quick start run: `@google/genai` 3.6.1 installed, `GoogleGenAI.models.generateContent` reached the Gemini API (stopped only at the test key).
