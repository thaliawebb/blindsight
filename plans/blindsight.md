# Plan: Blindsight: total autonomy

| | |
|---|---|
| Part of | Ultima Ratio |
| Model | **Fable only** |
| When | Day 5 (last: it uses everything) |
| Depends on | Lodestar; Rosemary; Kestrel; Wintermute; Red Summer; RA9; Matelda and HK-47; Overloade; Redwall. |
| Feeds | Ab Initio (an autonomous match mode). |

> **Design waiting for Fable.** This plan sets scope, inputs, outputs and what counts as done. The design itself is Fable's job at Kickoff; nothing below decides it.

## Summary
Full self-driving and self-scoring: the robot plays the whole match on its own, from AUTO through TELEOP, with drivers only as a safety backstop.

## Scope
- Whole-match control loop: sense, decide (Overloade), plan (RA9/Wintermute), drive, score (Matelda/HK-47)
- Recovery from failures: lost pose, missed pieces, collisions, stale data
- Safe handover to drivers and an instant disable at any time
- Full-match Redwall simulations against scripted and adversarial opponents
- Logging of every decision via Spitwire

**Not in scope:** The strategy model itself (Overloade); Individual capabilities owned by other projects

## Phases
### Design (Fable)
- [ ] Overall architecture and how it composes the other projects
- [ ] Failure and handover design
- [ ] Whether autonomous TELEOP play is legal under the 2027 manual

### Build (Fable)
- [ ] Implementation
- [ ] Full-match Redwall runs
- [ ] Failure-injection runs

## Done when
In Redwall it plays full matches, scores, stays legal, recovers from injected failures and hands over to drivers instantly; real-field testing follows in build season.

## Open questions for Kickoff
- Are fully autonomous actions in TELEOP allowed by the 2027 manual, and what driver control must remain?
- Is it a match mode used at events, or practice and demonstration only?


## Review (by reviewer agents)
Three fresh reviewer agents, none of them the author: **correctness**, **spec** (matches Lodestar, tests are real), **rules and privacy**. Findings must name a concrete failure. The author fixes, reviewers recheck, at most two rounds; anything still disputed goes to Thalia as a decision. One reviewer is Fable. A fourth reviewer checks failure behaviour only (sensor dropout, brownout, CAN loss).
Thalia gives the final yes or no to merge; nothing is pushed to `main` without it.

## Rules
See [RULES.md](../RULES.md) (recheck against the 2027 manual at Kickoff). G402: no driver input in AUTO. G403: never fully cross the center line in AUTO. TELEOP autonomy must be checked against the 2027 manual.
No student names, emails or driving data in code, commits, logs or test fixtures.

## Agent brief
Work on a branch in this repo. Read Lodestar first (from day 2). Build must pass, Rosetta's tests must pass (from day 2), Crucible must be green (from day 4). Report what is done, what is not, and what the reviewers found.
