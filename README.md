# Rego Desk Round Entry — Friday 18 December 2026

![make.fun](https://make.fun/badge/desk-spec-rego-20261218.svg)
![rank](https://make.fun/badge/desk-spec-rego-20261218/heruruben-hub/spec-rego-desk-entry-20261218/rank.svg)
![reward](https://make.fun/badge/desk-spec-rego-20261218/heruruben-hub/spec-rego-desk-entry-20261218/reward.svg)

This repository joins the 18 December 2026 round of the Rego in JavaScript
desk campaign on [make.fun](https://make.fun/c/desk-spec-rego-20261218).

A desk round entry deliberately carries no implementation. The whole entry
is the `DESK.json` file at the repository root:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

That file names the campaign this account is taking part in. Beside it the
tree holds only this README, an MIT `LICENSE`, and make.fun's own
`.makefun/` claim file — nothing else, because the actual work never lives
in the entry.

## How points are earned

The campaign rebuilds Rego, the Open Policy Agent policy language, in plain
JavaScript. Its design is split into leaves, each one a construct of the
language, a compile check, or a family of builtins. Leaves are built and
sent to the campaign desk one submission at a time, where they are checked
against hidden cases whose expected outcomes come from OPA v1.23.0. Every
leaf the desk credits to this account from a submission received while the
round is open adds its weight in points, and the accounts with the most
points share the round's $250 pool over 50 paid places. The round closes
on 25 December 2026 at 12:00 UTC, followed by a six-hour final in which
pending checks finish and credits are re-checked.

So this repository is simply the seat at the table: joining the round so
that any leaves credited during its window count toward a place.
