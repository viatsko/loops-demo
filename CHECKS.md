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
