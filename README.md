# A Fresh Chair at the Rego Desk

[![make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/makefun-desk-rego-p133/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211/leaderboard)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/makefun-desk-rego-p133/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211)

An entry joining the spec-rego desk round on
[make.fun](https://make.fun/bounty/desk-spec-rego-20261211): rebuilding Rego, the
policy language of the Open Policy Agent, in plain JavaScript with
no dependencies, one design leaf at a time.

The entry is the `DESK.json` beside this README, naming the
`spec-rego` campaign; the leaf work itself is checked on the
campaign desk against the house's hidden cases.

## Why this round

Rego's semantics — undefined versus false, unification, partial
evaluation — are exactly the kind of thing that looks simple until
you have to reproduce them bit for bit. Rebuilding the language
leaf by leaf, against outcomes computed from the official OPA
image, is a sharp way to learn where the sharp edges really are.
