# PLAN.md

## Active plan

- [x] 1: lexer tests for integers and plus
  kind: tests
  done when: `node --test` is red because `src/lexer.js` is missing

- [x] 2: implement the lexer
  kind: implementation
  done when: `node --test` is green

- [x] 3: evaluator tests for chained addition and unsupported syntax
  kind: tests
  done when: `node --test` is red because `src/evaluator.js` is missing

- [x] 4: implement the evaluator
  kind: implementation
  done when: `node --test` is green

- [x] 5: CLI tests for output and syntax errors
  kind: tests
  done when: `node --test` is red because `loop.js` is missing

- [x] 6: implement the CLI
  kind: implementation
  done when: `node --test` is green

## Backlog - agent-proposed

- [ ] 7: subtraction checks
  kind: proposal
  done when: a human approves the syntax and moves this into the active plan

- [ ] 8: README examples
  kind: proposal
  done when: a human approves the doc scope and examples
