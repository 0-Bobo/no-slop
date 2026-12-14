# Voice: before / after

Pairs show the edit, not just the rule. Left is how it slipped out; right is
how it ships.

## 1. README intro

Before:

> Triage is a powerful, comprehensive binary analysis platform that leverages
> cutting-edge automation to seamlessly streamline your CTF workflow. Whether
> you're a seasoned competitor or just starting your journey, Triage empowers
> you to solve challenges faster than ever before.

After:

> Triage is a local binary-analysis workbench for CTF reverse engineering and
> pwn. Point it at a binary; it classifies the target, picks a strategy, and
> writes the pwntools script.

## 2. Feature bullet

Before:

> The status dashboard provides robust, real-time visibility into your tool
> ecosystem, ensuring you're always in the loop about what's available.

After:

> The status endpoint reports which of pwntools, angr, z3, Unicorn, and
> Triton are importable, and caches the probe per process. `Refresh`
> re-probes.

## 3. Commit message

Before:

> This commit introduces some important improvements to the solver execution
> path in order to significantly enhance reliability and overall performance.

After:

> route execute_solver through the sandbox runner; solver scripts no longer
> touch the web process env

## 4. Comment on a workaround

Before:

> Note: we temporarily fall back to whole-file parsing here because the
> lief version bundled on some systems has issues; this should be fine for
> now and can be revisited later if needed.

After:

> lief <1.0 raises on corrupted section tables; fall back to whole-file
> parsing (see test_parse_fallback).

## 5. Docs sentence about a limitation

Before:

> It's worth noting that while the decompiler is a crucial part of the
> platform, it is currently somewhat experimental, so results may vary
> depending on the input binary.

After:

> The decompiler is experimental. Expect correct output on simple x86-64
> functions, noise beyond that; `make coverage-strat` excludes it.

## 6. Release note

Before:

> In this release, we're excited to ship a host of new features and
> improvements that enhance the overall experience, including a brand-new
> test suite!

After:

> Test suite reorganized: three 200KB test files split into focused packages
> (autopwn, pcap, crypto); 4,089 tests; coverage gate at 100%.
