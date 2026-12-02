---
name: trim-tests
description: Purge a test suite to a coverage-chosen core of about 0.3 lines of test per line of code, every survivor covering lines no other covers and checking what it runs.
disable-model-invocation: true
argument-hint: "[coverage floor, default the workflow's; path or package, default the full suite]"
---

# Trim tests

This is a **purge**. Every test is code the next change reads, runs and keeps green; a suite near 1:1 spends more on that than it catches. Cut it to a **core** of about the ratio the **coverage** role sets (0.3 lines of test per line of code when none is bound) while line coverage stays at the **floor** (the argument, else the workflow's, else 90%; never under 80%). On a 1,650-test suite at 0.9 this pass kept 495 tests, cut test code from 70k to 25k lines, and moved coverage from 92.1% to 89.4%.

The numbers decide what stays: a test stays because it covers lines no other kept test covers and checks what it runs. Every other test goes, whatever it was meant to guard. `git revert` is the safety net.

The roles below (**check**, **full suite**, **coverage**, **integration**, **findings log**) are bound in `docs/agents/workflow.md`. If that file is missing, set it up with the user from [`dispatch`'s WORKFLOW.md](../dispatch/WORKFLOW.md) first.

Ask once, now, recommending the configured **integration**: where the purge is committed (the current branch, a new branch or a worktree), and whether it ends in a PR. Then run straight through to the report.

## 1. Measure

Record the baseline:

- **Tests**: the count and the full suite's wall time.
- **Ratio**: test lines over code lines. Test lines are every test file, test folder and test helper (`tests/common`, `conftest.py`, `test/utils`) plus every test block inside a source file (Rust's `#[cfg(test)] mod`, from its line to its end). Code lines are everything else in the source tree. Write the count as a small script once, and bind it under **coverage** so the next run reuses it.
- **Coverage**: line coverage of code lines only, with the **coverage** command. Inline test blocks always run, so leave their lines out or the number is inflated.

When the ratio is at or under the target and coverage at or above the floor, run only step 3's first cut, then steps 4 to 8. When baseline coverage is under the floor, the floor becomes the baseline.

Done when you have four numbers: test count, wall time, ratio and coverage.

## 2. Cover each test

Measure which code lines each test runs, by itself. Write the scripts this needs in the scratchpad, not the repo.

1. **Instrument** the build for line coverage, together with every program the tests start as a child process (a daemon, the CLI under test): their lines count too.
2. **List** every test with the runner, with what it takes to run it alone (Rust: `cargo nextest list --message-format json` gives each test's binary and working folder; pytest: `--collect-only -q`; Foundry: `forge test --list --json`).
3. **Run** every test alone, in parallel, each writing its coverage into a folder of its own, one file per process so child processes keep theirs (Rust: `LLVM_PROFILE_FILE=<dir>/<test>/%p-%m.profraw`, with nothing that shares a build between tests). A runner that records per-test contexts in one run does the same job (coverage.py's `--cov-context=test`).
4. **Reduce** each test's output to the set of `file:line` it ran, code lines only. LCOV is the common format (Rust: `llvm-profdata merge`, then `llvm-cov export -format=lcov` over every instrumented binary).
5. **Locate** each test in the source with a parser of the language, never by brace or indent counting (string literals hold braces): its exact line range, attributes and doc comment included (Rust: `syn` with `proc-macro2`'s `span-locations`; Python: `ast`; TypeScript: the compiler API; Solidity: `solc`'s AST). Tests a macro or a parameter table generates have no range of their own: keep them.

A test whose solo run fails, times out or leaves no coverage has no line set: keep it and list it in the report.

Done when every test has a line set and a line range, and you know the coverage of the union of all line sets.

## 3. Choose the core

First take out the tests that go whatever they cover:

- `source-scan-test`: reads the source tree, the docs or the manifests instead of running code (guards on names, wording, layering, file lengths, which tests exist).
- `snapshot-test`: compares stored output (snapshot files and their dependency).
- `text-match-test`: its only assertions are the drawn text of a screen, a footer, a help panel or a key list.
- `empty-test`: asserts nothing beyond not crashing, or only that a result exists (`is_ok`, `toBeDefined`, not null).

Then pick the core from what is left with a weighted greedy set cover: repeatedly take the test with the most not-yet-covered lines per line of its own length, until the chosen tests cover the floor. Every test in the core then covers lines no earlier pick did.

**Vet the core.** The cover favours short tests that run much and check little. Spawn read-only reviewer agents, one per package or test folder, in parallel, each with its share of the core and these rules, verbatim:

> - **Earns its place**: the test checks the values its code computes, at an interface something uses, so it fails when that behaviour breaks.
> - **Flag** a test that doesn't: `tautological-test` (expected value computed the way the code computes it), `implementation-coupled-test` (mocks internals, counts calls, reads private state), or a test whose assertions check far less than it runs.
> - **Read-only.** Change no file and no git state.
> - **Report** each flagged test with its class and one line of evidence.

Drop every flagged test and pick again from the rest, the flagged ones excluded.

Estimate the ratio: the core's test lines, plus the helpers they use, over code lines. More than a tenth above the target: lower the floor a step (88%, then 85%) and pick again.

Done when you have a vetted keep list that reaches the floor and an estimated ratio near the target.

## 4. Cut

Delete everything outside the keep list, by the exact line ranges from step 2:

- Each file's deletions go bottom-up, and before any other edit to that file, so the line numbers still hold.
- Whole test files that are cut go with their module declarations and imports.
- Snapshot folders go, and the snapshot library leaves the manifests.

Done when only the core's tests are left in the tree.

## 5. Clean

The cut leaves helpers, fixtures and imports nothing uses. With unused-code warnings as errors (Rust: `-D warnings`; TypeScript: `noUnusedLocals`; Python: `ruff` `F401`, `F841`), loop on the **check** until it is clean:

- Delete each unused item it names (a helper, a constant, a fixture's field and its initialiser, a test-only method in production code), by its range from the parser. A type goes with its methods and impls.
- Apply the tool's automatic fixes for unused imports and variables.
- Delete each test file and test module left with no test, with its declaration.
- Keep the data files the core still reads: fixtures, fake binaries, sample inputs.

Done when the **check** passes with those warnings on.

## 6. Verify

Run the **full suite**, then the **coverage** command. If coverage is under the floor, restore from git the cut tests that cover the most missing lines, with the helpers they need, until it is back. Recompute the ratio.

Done when the suite is green, coverage is at or above the floor, and the ratio is near the target.

## 7. Rewrite the rules

The suite grows back unless the rules change with it. In the repo's agent instructions (`AGENTS.md`, `CLAUDE.md`), make the test section say:

- Every test is a cost: code each later change reads, runs and keeps green. The default for a change is no new test.
- A test earns its place by running behaviour no other test runs, at the interface a person or program uses, and checking its result.
- A bug fix or refactor adds none: a test written to reproduce a bug is deleted after the fix unless it runs code no other test runs.
- A test that breaks while behaviour stays the same is pinned to internals: delete it, don't fix it.
- No snapshots, and no tests of layout, wording, key lists or the source.

Delete every mention of the deleted guards and the snapshot review from the docs, the code comments and `docs/agents/workflow.md`, and record the new suite time there.

Commit the purge and the rules together as `trim: purge to <n> tests, ratio <before>→<after>, coverage <before>→<after>`.

## 8. Log

Append one line per class to the **findings log**, so `/qa` can count them:

```
<date> | <class> | should | <scope> | deleted ×<n>
```

The classes are `redundant-test` (outside the core: covered nothing a kept test does not) and every class from step 3.

A deleted source-scan guard may be the check a `corrected` line in the log names. For each, append a line that reopens its class, so the next `/qa` corrects it again at a level the build enforces:

```
<date> | <class> | reopened | <deleted guard> | trim-tests deleted the check
```

## Report

Before and after for: test count, wall time, test lines, code lines, ratio, and coverage overall and per package. Then:

- the floor used and why, if it moved;
- the tests the vetting dropped, by class;
- the tests kept because they had no line set;
- the deleted guard files, by name, and the classes reopened;
- the tests restored in step 6.
