# CHECKS.md

## Iteration 1 - lexer tests

Expected behavior:

- `12 + 30` tokenizes to number, plus, number, eof.
- unsupported syntax remains outside the spec.

Checker verdict: red first. The implementation file does not exist yet, so the
new test would fail for the right reason.

## Iteration 2 - lexer implementation

Checker verdict: green.

Guardrail receipt: implementation work did not alter the test contract above.

## Refill check

Checker verdict: proposal-only.

The loop added candidate work under `## Backlog - agent-proposed`. The active
plan remains complete, and a human must approve proposals before they become
claimable work.

## Iteration 5 - CLI tests

Expected behavior:

- input `2 + 3` prints `5`.
- input `2 * 3` exits as an error with the spec-boundary message.

Checker verdict: red first. CLI behavior is not recorded yet.

## Iteration 6 - CLI implementation

Checker verdict: green.

Guardrail receipt: implementation work did not alter the test contract above.

## Iteration 3 - evaluator tests

Expected behavior:

- `2 + 3 + 4` evaluates to `9`.
- `2 * 3` is rejected because `*` is not described in `SPEC.md`.

Checker verdict: red first. Evaluator behavior is not recorded yet.

## Iteration 4 - evaluator implementation

Checker verdict: green.

Guardrail receipt: implementation work did not alter the test contract above.
