# Loops Demo: starter loop you can publish

Companion demo for the talk **From Prompt Engineering to Loop Engineering** —
slides: https://viatsko.github.io/loops-deck/
(source: https://github.com/viatsko/loops-deck)

This is the markdown-only version of slides 11 onward. The repository history
is the demo: starter state first, then one simulated loop iteration per
commit, then the proposal-only backlog refill.

The published `viatsko/loops-demo` repository is intentionally committed as a
story: starter state first, then one commit per loop iteration, then the
proposal-only backlog refill. Read it with:

```bash
git log --reverse --oneline
git show <commit>
```

What it demonstrates:

- `SPEC.md` owns the target and non-goals.
- `PLAN.md` is the active queue; one checkbox is one iteration.
- `PROGRESS.md` is append-only memory between fresh agent runs.
- `AGENTS.md` holds local commands and guardrails.
- test and implementation phases are separate commits.
- checker receipts are markdown, not hidden terminal output.
- backlog refill is proposal-only and lands under a labeled backlog.
- `.github/workflows/loop.yml` shows where a scheduled `codex exec` loop would run.

To make it real, replace the simulated commits with an actual scheduled agent
that reads the same markdown files and opens a pull request.
