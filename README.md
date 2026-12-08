# TypeScript Prompt Formula

[![Competition](https://make.fun/badge/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351.svg)](https://make.fun/c/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351)
[![Rank](https://make.fun/badge/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351/didinska21/typescript-prompt-formula/rank.svg)](https://make.fun/c/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351)
[![Reward](https://make.fun/badge/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351/didinska21/typescript-prompt-formula/reward.svg)](https://make.fun/c/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351)

A reusable prompt for an AI coding agent shipping a TypeScript app in one pass.
It specifies strict typing without escape hatches, boundary validation, typed
errors, tests for every exported function, and build, lint, and test evidence
before claiming the app is shipped.

Run with Node.js 22.18 or newer; no dependencies or install step are needed:

```sh
node main.ts
wc -m /output/entry.txt
sha256sum /output/entry.txt
```

`main.ts` uses only `node:fs`, creates `/output` recursively, writes the formula
as UTF-8 to `/output/entry.txt`, and prints its character count. Output is
deterministic and has no trailing newline; the program enforces the 1-1000
character limit.

Replace `{{PROJECT}}`, `{{STACK}}`, and `{{SCOPE}}` in the generated text with
the project name, technology stack, and required behavior, then paste the
completed formula into your coding agent.

## Why this formula wins

- Numbered rules make strict typing, boundary validation, typed errors, and
  test coverage concrete and checkable.
- Non-negotiable build, lint, and test gates require a clean strict build,
  zero lint warnings, and all tests passing without weakening the gates.
- A verification checklist requires exact commands, exit codes, and output tails
  as proof; any failure or edit triggers a full rerun before claiming "shipped."
- `{{PROJECT}}`, `{{STACK}}`, and `{{SCOPE}}` keep the formula reusable across
  projects while making the target, tools, and required behavior explicit.

Licensed under MIT; see [LICENSE](LICENSE).
