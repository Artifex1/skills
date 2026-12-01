---
name: trim-tests
description: Cut a test suite back to the tests that catch bugs: delete the hollow and redundant, merge the repetitive, speed up the slow.
disable-model-invocation: true
argument-hint: "[path or module; default the full suite]"
---

# Trim tests

A test earns its place by failing when behaviour breaks. Agents write tests for every change, refactors included, so the suite grows while what it catches stays flat, and each later refactor pays for tests pinned to the old internals. This pass cuts the suite back to the tests that catch bugs and makes the survivors fast. Cut boldly: each area lands as its own commit, so any cut is one revert away, and the report shows what went.

The roles below (**check**, **targeted test**, **full suite**, **mutation**, **integration**, **findings log**, **implementer**, **reviewer**) are bound in `docs/agents/workflow.md`. If that file is missing, set it up with the user from [`dispatch`'s WORKFLOW.md](../dispatch/WORKFLOW.md) first.

## 1. Measure

Pin the scope: the argument, else the full suite. Run it once with the runner's per-test timings and record the baseline: test count, wall time, and the slow tests that make up most of that time. Split the scope into **areas**, one module or group of test files each.

When the workflow binds a **mutation** command, start it now in the background over the scope's source: its kill count is the baseline step 5 compares against. Without one, the pass runs on evidence alone.

Ask once, now, where the trim's commits go (see **integration**), and for permission to commit there.

Done when you have the count, the time, the slow list and the areas.

## 2. Classify

Spawn one read-only reviewer agent per area, in parallel. Each gets its area's source and tests, the slow tests in it, the checks the findings log names in its `corrected` lines, and these rules, verbatim:

> - **Behaviours first.** List the area's behaviours as its public interface exposes them, and the tests that pin each one. A test is judged by what it pins that no other test does.
> - **Cut** a test of one of these classes:
>   - `refactor-echo-test`: tests a piece split out of something whose tests already pin it.
>   - `implementation-coupled-test`: mocks internals, counts calls or reads private state; it breaks on a refactor and survives a behaviour change.
>   - `tautological-test`: its expected value is computed the way the code computes it.
>   - `empty-test`: asserts only that nothing throws, or snapshots everything.
>   - `duplicate-test`: pins exactly what another test pins; keep the one nearest the public interface.
>   - `platform-test`: pins the language or framework (getters, derives, plain serialization).
> - **Merge** example tests that differ only in their data into one table-driven or property test.
> - **Lift** tests of an internal helper to the public interface when one test there pins what several below do.
> - **Speed.** For each slow test, the cheaper way to pin the same behaviour: a shared fixture, a smaller input, fewer fuzz runs in the dev profile, a unit test in place of an end-to-end one.
> - **Keep** regression tests (a test added in a bug-fix commit; check its `git log`), error and edge paths, invariants, tests at interfaces something outside the area depends on, and the correction checks you were given (each stops a mistake that repeated). A regression case may move into a merged table; it stays a case.
> - **Evidence.** Each cut names the test that still pins its behaviour, or the class that says it pins nothing.
> - **Read-only.** Change no file and no git state.
> - **Report**, per action: the test, `cut`, `merge`, `lift` or `speed`, the class or reason, and the evidence. Kept tests go unlisted.

## 3. Confirm

Check each cut's evidence yourself: the named test pins the behaviour, or the class fits. Drop a cut whose evidence doesn't hold. Done when every action left has evidence that holds.

## 4. Cut

Fresh implementer agents, one area each, one after another in the checkout. Each gets its area's confirmed actions and these rules, verbatim:

> - **Tests only.** Apply the listed cuts, merges, lifts and speedups; production code stays as it is.
> - **Every case survives a merge**: each case of the originals is a row in the table.
> - **Expected values** come from the originals, never recomputed the way the code computes them.
> - **Test runs.** The check, then the area's targeted tests, green.
> - **Git.** Leave every git state change to the coordinator.
> - **Report:** what you applied, and what you didn't with why.

Commit each area as `trim: <area>: <n> cut, <n> merged, <n> sped up`.

## 5. Verify

Run the full suite once; one fixer for its failures. Record the new count and wall time.

When the mutation baseline ran, run the mutation command again over the same source. A mutant killed at baseline that survives now marks a cut that pinned something: restore that test, or write a better one at the public interface, and commit it as `trim: restore <test>`.

## 6. Log

Print the classes already in the log with their counts first, and reuse one before the names above. Then append one line per class per area, so `/qa` can count them:

```
<date> | <class> | should | <test file> | deleted ×<n>|merged ×<n>|restored ×<n>
```

## Report

Tests and wall time before and after; the mutation kill count before and after, or that none ran and which tool the stack could bind as **mutation**; cuts, merges and speedups by class with their commits; tests restored. End with:

**Repeats:** each class now at two or more entries since its last `corrected` line, which the next `/qa` corrects (or `/correct` now); or `none`.
