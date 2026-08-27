# Contributing

Three kinds of contribution: reporting a problem, fixing one, authoring a new
SOP. All three ship as PRs against `<author>/<slug>/` directories at the
repo root — there is no `SOPs/` wrapper.

## Reporting a problem

1. Open an issue using the sop-problem template. Include the SOP and
   version, the failing step id, expected vs. actual output, and redacted
   output — no real credentials, tokens, or personal data in the report.
2. If you raised it in the discussion first, the maintainers convert it to an
   issue and link back. A discussion comment alone never produces a fix —
   only an issue does.

## Fixing a problem

1. Patch the SOP.
2. Run it 10 times against real infrastructure. Log every run in `RUNS.md`.
3. Verify the streak: 10 consecutive passes at the same version, no failures
   in between. A failure resets the count to zero.
4. Bump the version (see Semver below) in `<slug>.sop.json`.
5. Update the discussion text to match the new version and effects.
6. Announce the fix in the discussion.
7. Close the issue. Last. Never before the announcement.

## Authoring a new SOP

1. Copy `_template/<slug>/` to `<your-author>/<your-slug>/`.
2. Write `<slug>.sop.json`: `opensop: "0.7"`, valid `steps`, an `effects`
   string on every step that touches the world outside the process.
3. Write `AGENTS.md`: what it does, effects (must match the `.sop.json`
   exactly), preflight env vars, install command, run command, what to do
   after a run, and the never-auto-run warning.
4. Run it 10 times against real infrastructure before opening the PR. Log
   every run in `RUNS.md`. Delete the example row.
5. Open the PR. A maintainer opens the canonical GitHub Discussion, titled
   with the SOP slug, at merge.

## The rules

1. **One discussion per SOP.** Created at publish, titled with the slug.
   All sharing and reporting happens there.
2. **Effects are declared three times, identically:** in the `.sop.json`, in
   `AGENTS.md`, in the discussion header. Anything sent, spent, published, or
   otherwise irreversible counts.
3. **10 consecutive passing runs, logged in `RUNS.md`, before anything
   publishes.** No exceptions for small changes.
4. **Only an issue produces a fix.** Convert complaints to issues; link back.
5. **Fix order is fixed:** patch → run 10x → verify → bump version → update
   discussion text → announce → close issue. The issue closes last.
6. **Published versions are immutable.** Never edit one; bump it.
   - **patch** — behavior fixed, same inputs/outputs.
   - **minor** — new optional input, or an extra output.
   - **major** — a required input changed, the output shape changed, or the
     effects changed.
7. **Contributors are named.** "Verified" = maintainers ran it 10 times.
   "Proven" = someone other than the author reported it worked. Never blur
   the two.
8. **No PII, no secrets, no internal identifiers, anywhere** — commit
   messages, PR descriptions, discussion posts, RUNS.md notes, example
   inputs. Use `alice@example.com`, `Acme Corp`,
   `https://api.example.com/v1`, `sk-...REDACTED...`. Credentials in SOPs
   are env-var references only, never literal values.
