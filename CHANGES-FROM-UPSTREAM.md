# Changes from upstream

This repository is a copy of **[googleapis/js-genai](https://github.com/googleapis/js-genai)**, taken at upstream commit [`1a4805f4c1ad`](https://github.com/googleapis/js-genai/commit/1a4805f4c1adc265fc5cf4a41418400d97364771) (2026-12-01). It is maintained by Chaitanya Dhamdhere for [Agent Stack](https://github.com/chaitu0608/agent-stack). The original LICENSE and every copyright notice are kept.

Everything that differs from that commit is listed below. This list was generated from a file-by-file comparison: **1,019 files are identical to upstream**.

## Modified (2)

| File | Change |
|---|---|
| `CONTRIBUTING.md` | Replaced: contributions to the tool itself go upstream. |
| `README.md` | A short header was added at the top (maintainer, upstream link, license). The upstream README follows unchanged. |

## Added (7)

| File | Purpose |
|---|---|
| `.claude/skills/js-genai/SKILL.md` | Claude Code skill for using this tool (written for Agent Stack). |
| `.github/CODEOWNERS` | Maintainer of this copy. |
| `.github/workflows/secret-scan.yml` | Report-only gitleaks secret scan on push and weekly. |
| `AGENT-STACK.md` | How this tool fits an agent swarm: install, quick start, wiring (written for Agent Stack). |
| `CHANGES-FROM-UPSTREAM.md` | This file. |
| `DOCUMENTATION.md` | Project documentation: structure, internals, build, test and usage. |
| `TESTING.md` | Results of running this repository's own build and tests. |

## Removed (10)

Only the upstream owners' own project setup was left out: their CI and release workflows (which need their secrets and accounts), issue and pull-request templates, funding and code-owner files, and their code of conduct and security contacts. No source code, tests or documentation of the tool were removed.

| Path | Files |
|---|---|
| `.github/release-please.yml` | 1 |
| `.github/workflows` | 9 |

## Verify it yourself

```bash
git clone https://github.com/googleapis/js-genai.git upstream && git -C upstream checkout 1a4805f4c1adc265fc5cf4a41418400d97364771
diff -rq --exclude=.git upstream .
```
