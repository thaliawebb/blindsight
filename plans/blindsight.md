# Plan: Blindsight

| | |
|---|---|
| Part of | Ultima Ratio |
| Model | **Fable only** |
| When | Day 5 |
| Depends on | To be set once the goal is written down. |
| Feeds | To be set. |

> **Design waiting for Fable.** This plan sets scope, inputs, outputs and what counts as done. The design itself is Fable's job at Kickoff; nothing below decides it.

## Summary
**The goal isn't written down anywhere yet** (the board's model list only says "no well-known way to do it"). This plan is a skeleton until Thalia states the goal.

## Scope
- To be written once the goal is known

## Phases
### Before Kickoff
- [ ] Thalia writes the one-sentence goal

### Design (Fable)
- [ ] Approach

### Build (Fable)
- [ ] Implementation and Redwall tests

## Done when
To be set with the goal.

## Open questions for Kickoff
- What is Blindsight for?


## Review (by reviewer agents)
Three fresh reviewer agents, none of them the author: **correctness**, **spec** (matches Lodestar, tests are real), **rules and privacy**. Findings must name a concrete failure. The author fixes, reviewers recheck, at most two rounds; anything still disputed goes to Thalia as a decision. One reviewer is Fable.
Thalia gives the final yes or no to merge; nothing is pushed to `main` without it.

## Rules
See [RULES.md](../RULES.md) (recheck against the 2027 manual at Kickoff).
No student names, emails or driving data in code, commits, logs or test fixtures.

## Agent brief
Work on a branch in this repo. Read Lodestar first (from day 2). Build must pass, Rosetta's tests must pass (from day 2), Crucible must be green (from day 4). Report what is done, what is not, and what the reviewers found.
