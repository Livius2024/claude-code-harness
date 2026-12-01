# Review instructions

Claude Code's `/code-review` (from 2.1.333) and Anthropic's Code Review service read this file from the default branch. Codex reads `AGENTS.md`. Both engines must flag the same things, so the rules live in one place: `AGENTS.md` → `## Code Review Rules`.

## What Important means here

Report as **Important** exactly the findings that section marks **P0** or **P1**. Everything else is a Nit at most.

## Cap the nits

Report at most three Nits per review.

## Do not report

- Anything CI already enforces: lint, formatting, type errors, `scripts/check_done.py`, `scripts/check_acceptance.py`.
- Lockfiles and generated files.

## Always check

- Read `AGENTS.md` → `## Code Review Rules` and apply every P0/P1 rule there to this diff.
- Behaviour claims need a `file:line` citation, not an inference from a name.
