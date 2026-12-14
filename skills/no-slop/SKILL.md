---
name: no-slop
description: Anti-slop engineering method from Lauren Tan's "All Code Is Slop" talk and prompt library. Use when writing, reviewing, fixing, or refactoring code; when the same mistake gets corrected twice; when deciding where to spend quality effort; when setting up or auditing a project's lint, types, tests, or agent-facing prose; when verifying work; and whenever the user mentions slop, guardrails, lint rules, the trust pyramid, gardening the codebase, or poteto.
---

# No Slop

Slop is a systems problem, not a prompting problem. An agent copies what the
codebase already contains, so the codebase is the agent's memory: every
workaround, comment-justified hack, and quiet anti-pattern gets replayed by
the next agent. The fix is never a better sentence. The fix is an environment
where the wrong thing is hard to write and the right thing is the easy thing.

## The pyramid

Spend quality effort top-down. Higher layers are deterministic, cheap per
token, and cannot be argued with; lower layers depend on judgment and rot.

1. **Codebase**: architecture, API shape, types, module boundaries. Make the
   easy thing the right thing; make illegal states unrepresentable.
2. **Constraints in code**: lint rules, compilers, type checkers, tests.
   Deterministic and reproducible; the agent cannot talk its way around them.
3. **Verification**: run the thing; produce an artifact that proves it works.
4. **Prose**: AGENTS.md, rules, skills, comments. Only for judgment calls
   nothing else can decide. Least reliable layer; use it last and least.

## The correction loop

Every correction, yours or the user's, resolves to one environment change:

```
mistake → can it be made impossible or deterministic?
  yes → lint rule / type / API redesign / test,
        then delete the existing bad instances
  no  → one short prose rule (last resort)
```

Delete existing instances every time: a guardrail plus one surviving example
teaches the next agent that the workaround works.

If the same correction happens twice, stop correcting and change the
environment: fix the API, add the type, write the check. Micromanaging
agents means you will be correcting forever.

## Weeds

Three weeds spread because agents copy them. Pull them on sight.

**Justifying comments.** A comment explaining why a shortcut is acceptable
is an escape hatch, and the next agent will reuse it. If code needs
explaining, the fix is a better name or a test. Keep only comments stating
facts that cannot be derived from code (engine quirks, external contracts).
When a workaround is genuinely necessary, its guard lives in code (an
assertion, a test, a lint rule), not in prose.

**Quick fixes.** A bandaid is not a one-off: agents copy it and the pattern
spreads. When the root cause fix is more invasive, prefer the root cause.
Invasiveness is cheap; repetition compounds.

**Nuanced APIs.** Anything that takes nuance to use well breeds slop
(`useEffect` is the canonical example). Ban it, or wrap it in an API that
makes the wrong usage impossible.

**Em dashes.** The em dash is the loudest typographic tell of machine
prose, and it spreads by imitation like every other weed. A period, a
comma, or a colon carries the pause. Never use one: not in docs, not in
comments, not in commit messages, not in UI strings.

## Verification is the entrypoint

An agent that cannot run its own work cannot be trusted with autonomy.
Before anything else, a project needs one command that runs every check, so
any agent can close its own loop.

- Verify empirically: run the code instead of reasoning about it. Produce an
  artifact (test output, a screenshot, a log) that proves 1) the work is
  correct, 2) it matches the intent, 3) it is easier to review than the diff.
- Test behavior, not implementation. Watch for vacuously true tests: an
  empty fixture, over-mocking, or a property loop over zero cases passes
  while checking nothing.
- Every bug fixed becomes a regression test; where a whole class of inputs
  exists, promote it to a property test.
- Layer verification: constraints first, empirical tests second, formal
  methods only where invariants are load-bearing (state machines, concurrency,
  determinism).

## Prose budget

Rules grow from observed failures, not from foresight. Start with no
AGENTS.md; each recurring failure earns one short rule until it can be
promoted into a check. Audit agent-facing prose periodically: anything that
restates code gets deleted; anything enforceable becomes a lint rule, type,
or test and then gets deleted; only irreducible judgment calls survive.

To apply this to a project, follow the bootstrap in
[references/setup.md](references/setup.md). For vocabulary that compresses
intent into one word (optimistic UI, coyote time, liveness, vacuously true,
...), see [references/vocabulary.md](references/vocabulary.md).

## Name your principles

When one of these rules shaped a decision, say which rule and what it
changed. A silent rule is a rule nobody can correct.
