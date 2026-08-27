---
name: SOP problem
about: Report an SOP that failed, misbehaved, or has incorrect effects
title: "<author>/<slug>: "
labels: sop-problem
---

## SOP and version

- SOP: `<author>/<slug>`
- Version / commit SHA run: `<sha or version>`

## Failing step

- Step id: `<step-id>`

## Expected vs. actual

**Expected:**

**Actual:**

## Output (redacted)

Paste the relevant output only. Redact anything that could be PII, a secret,
a token, or an internal identifier before pasting — replace real values with
placeholders (`alice@example.com`, `Acme Corp`,
`https://api.example.com/v1`, `sk-...REDACTED...`).

```
<redacted output here>
```

## Environment

- `opensop` CLI version:
- OS:
- How the SOP was run (`opensop run ...` command, flags used):

## From a discussion?

If this started as a discussion comment, link it here — this issue is now
the canonical thread for the fix.
