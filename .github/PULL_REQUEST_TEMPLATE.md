## What kind of change is this?

- [ ] New SOP
- [ ] Fix to an existing SOP
- [ ] Other (library docs, templates, tooling)

## Publishing bar

- [ ] SOP lives at `<author>/<slug>/` with `<slug>.sop.json`, `AGENTS.md`,
      `RUNS.md` — no `SOPs/` wrapper
- [ ] `<slug>.sop.json` declares `opensop: "0.7"` and is valid JSON
- [ ] Every step with a real-world effect has an `effects` string
- [ ] Effects in `<slug>.sop.json`, `AGENTS.md`, and (for fixes) the
      discussion text all match exactly
- [ ] `RUNS.md` logs 10 consecutive passing runs at this version, against
      real infrastructure — no example/placeholder rows left in
- [ ] Version bumped correctly: patch = behavior fixed / same I-O, minor =
      new optional input or extra output, major = required input changed,
      output shape changed, or effects changed
- [ ] If this is a fix: the linked issue stays open until this PR merges and
      is announced in the discussion — it does not close from this PR alone

## Hygiene audit

- [ ] No PII (names, emails, phones, addresses, employee IDs)
- [ ] No secrets (keys, tokens, passwords, signed URLs)
- [ ] No internal identifiers (real company/customer names, internal team
      names, `*.internal` URLs)
- [ ] No literal credentials in the `.sop.json` — env-var references only
- [ ] All examples use placeholders (`alice@example.com`, `Acme Corp`,
      `https://api.example.com/v1`, `sk-...REDACTED...`)
- [ ] No raw tool output / logs / stack traces containing any of the above

## Links

- Issue: #
- Discussion:
