# Project setup playbook

Bootstrap order for a project. Work top-down: constraints before prose;
prose only for what constraints cannot catch.

## 1. Inventory

Answer three questions before writing anything:

- What checks already exist (lint, types, tests, CI gates)?
- What are the project's categorical constraints (zero dependencies, dual
  runtime, hot-path allocations, banned APIs)? These are facts about the
  domain, and they decide which tools apply.
- Is there ONE command that runs every local check? If not, write one: a
  small script that chains the existing gates and exits non-zero on the
  first failure. Verification is the entrypoint: an agent needs a single
  command to close its own loop.

## 2. Encode the constraints

Categorical constraints belong in code, in the strongest available form.

Typical CPython project:

- `ruff` with line-length fixed, rules at least `E,F,B,UP` plus `ERA`
  (flags commented-out code); extend per project as failures teach.
- A strict type checker (`mypy --strict` or pyright strict).
- `pytest`, plus `hypothesis` for property tests.
- CI running the one command on every push.

Constraint projects (zero-dep, dual-runtime, embedded): stock linters
usually cannot express the real invariant, for example "valid Jython 2.7
AND CPython 3 at once". Write a small bespoke guard script instead: regex
or AST checks that fail on the specific forbidden pattern, chained into the
one command. `tools/preflight.py` in SwissArmyRename is the pattern: it
rejects Python-3-only syntax, stale paths, and non-allowlisted imports, and
byte-compiles everything.

Comment policy: fail the build on justification comments. `ERA001` catches
commented-out code; a ten-line grep gate catches the rest. Allowlist
shebangs, tool pragmas (`# noqa`, `# type: ignore`), and engine-quirk
facts.

## 3. Tests

- One regression test per fixed bug, named after the failure.
- Promote recurring input-shaped bugs into property tests (`hypothesis`
  under CPython; a seeded-random hand-rolled generator when dependencies
  are banned; `tests/test_property_tests.py` in SwissArmyRename is the
  pattern).
- Test behavior, not implementation. Delete tests that only assert mocks.
- Guard against vacuity: a property that generates zero cases must fail
  loudly, not pass.

## 4. AGENTS.md

Only what checks cannot catch. Skeleton:

```
# <project>
<one line: what this is>

## Run all checks
<the one command, and what it chains>

## Hard constraints
- <constraint>: <which check enforces it, or "by review" if none yet>

## Corrections become checks
When you fix a mistake here (yours or a reviewer's), add or strengthen a
check (a lint rule, type, guard pattern, property, or regression test)
instead of adding prose, then remove the existing bad instances so the
pattern cannot be copied.
```

A constraint whose line says "by review" is a debt marker: it is next in
line to become a check.

## 5. Garden

- After every correction, ask which check got stronger. If the answer is
  "none", the correction is not done.
- Audit agent-facing prose periodically: restates code → delete;
  enforceable → convert to a check, then delete; irreducible judgment →
  keep only if short.
- Measure the right things: what fails, what reverts, what takes long to
  review, not how many rules exist.
