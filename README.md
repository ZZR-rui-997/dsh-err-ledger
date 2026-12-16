# dsh-err-ledger

Structured error ledger discipline: record fixable mistakes, lessons and gaps as typed entries, triage by severity, then close them in monthly reviews.

Ships the `err-ledger` skill for [DeepSeek Harness](https://github.com/) as a DSH bundle: install once, the skill registers itself into your DSH session.

## Install

```
dsh plugin install dsh-err-ledger
```

## What is inside

- `skills/err-ledger/SKILL.md` — the operating procedure (Chinese, with trigger words)
- `index.js` — registers the skill via `ctx.skills.register()` at plugin load
- MIT licensed. No telemetry, no network calls.

## Author

ZZR-rui-997
