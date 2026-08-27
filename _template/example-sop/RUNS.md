# Verification log — `<author>/<slug>`

Every run of this SOP against real infrastructure gets a row. Nothing
publishes below 10 consecutive passing rows at the same version. A failing row
breaks the streak — the count restarts at zero after a fix ships, even if
earlier rows passed.

"Verified" means a maintainer ran it 10 times. "Proven" means someone other
than the author reported it worked — see the library README.

| # | Date | Version | Outcome | Notes |
|---|---|---|---|---|
| 1 | 2026-01-15 | 0.1.0 | pass | EXAMPLE ROW — delete before publishing. Ran against api.example.com sandbox, target_email=alice@example.com. |
