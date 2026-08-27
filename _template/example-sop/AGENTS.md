# `<author>/<slug>`

This is the only file an agent needs to read before running this SOP.

## What this SOP does

One paragraph. Replace this. State the concrete outcome, not the mechanism.

## Effects

This SOP has the following irreversible effects. This list must match the
`effects` fields in `<slug>.sop.json` and the discussion header exactly.

| Step | Effect |
|---|---|
| `run-the-thing` | Sends one email via the API at `NOTIFY_API_URL` to the address in `target_email`. The recipient receives a message. This cannot be undone by re-running the SOP. |

If a step has no `effects` field in the `.sop.json`, it has no side effects.
If this table and the `.sop.json` ever disagree, the `.sop.json` is wrong — open
an issue.

## Preflight

Credentials and access required, as environment variables:

| Variable | Purpose | Where to get it |
|---|---|---|
| `NOTIFY_API_URL` | Base URL of the notification API | `https://api.example.com/v1` |
| `NOTIFY_API_KEY` | Bearer token for the notification API | Issued by the API provider, e.g. `sk-...REDACTED...` |

SOPs never contain literal credentials. Set these as environment variables
in your own shell or CI before running. Never paste real values into an issue,
discussion, or PR.

## Install

```
opensop pull <author>/<slug>@<sha>
```

Pin to a commit SHA. Pulling without `@<sha>` gets the latest commit on the
default branch, which may not be the version you verified.

## Run

Read `<slug>.sop.json` first. Confirm you understand every step listed under
Effects above and that you intend those effects to happen.

```
opensop run <author>/<slug>@<sha> --input target_email=someone@example.com
```

## After the run

- **Success:** report it in the SOP's GitHub Discussion (titled `<slug>`).
  A report from someone other than the author is what makes the SOP
  "proven" — see the library README for the verified/proven distinction.
- **Failure:** open an issue. Include the SOP and version, the failing step
  id, expected vs. actual output, and redacted output. Do not post a complaint
  as a discussion comment only — only an issue can produce a fix.

## Never auto-run

Never auto-run a freshly pulled SOP. SOPs can contain `shell` steps that
execute arbitrary code. Read the `.sop.json` and this file before running,
every time, even on an SOP you have run before — the version may have
changed.
