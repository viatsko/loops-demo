# CODE.md

This file simulates the implementation commits without publishing executable
code. The real point of the demo is the loop state, not a toy parser.

## Iteration 2 - lexer

Implemented behavior:

- skip whitespace
- read integer literals
- read `+`
- reject syntax not described in `SPEC.md`

## Iteration 4 - evaluator

Implemented behavior:

- parse a chain of integer additions
- return the numeric sum
- stop on any token outside the spec

## Iteration 6 - CLI

Implemented behavior:

- accept an expression from command arguments
- print the evaluated result
- print a clear error for syntax outside `SPEC.md`
