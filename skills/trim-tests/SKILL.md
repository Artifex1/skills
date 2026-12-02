---
name: trim-tests
description: Purge a test suite to a coverage-chosen core of about 0.3 lines of test per line of code, every survivor covering lines no other covers.
disable-model-invocation: true
argument-hint: "[coverage floor, default 90%; path or crate, default the full suite]"
---

# Trim tests

This is a **purge**. The user has already decided it: a suite at a ratio near 1:1 costs more to keep green than it catches, and they want it cut to a **core** of about **0.3 lines of test per line of code** while line coverage stays at the **floor** (the argument, else 90%; 80% is still acceptable when the ratio needs it). Expect to delete about two-thirds of the test code and two-thirds or more of the tests. On a 1,650-test Rust suite this pass kept 495 tests, cut test code from 70k to 25k lines, and moved coverage from 92.1% to 89.4%. That size of cut is the target.

Run it straight through. The numbers decide what stays, so there is nothing to ask the user and nothing to soften: a test stays because it covers lines no other kept test covers, and every other test goes, whatever it was meant to guard. Deleting is the job, and `git revert` is the safety net. Report the cut at the end.

The roles below (**check**, **full suite**, **coverage**, **ratio**, **integration**, **findings log**) are bound in `docs/agents/workflow.md`. If that file is missing, set it up with the user from [`dispatch`'s WORKFLOW.md](../dispatch/WORKFLOW.md) first. Commit where **integration** says.

## 1. Measure

Record the baseline:

- **Tests**: the count and the full suite's wall time.
- **Ratio**: test lines over code lines, with the **ratio** command. Test lines are every test file, test folder and helper (`testing.rs`, `tests/common`) plus every inline test module (in Rust, from its `#[cfg(test)] mod` line to its end). Code lines are everything else in the source tree. When the workflow binds no ratio command, write that count as a script in the repo and bind it.
- **Coverage**: line coverage of code lines only, with the **coverage** command. Inline test modules always run, so leave their lines out or the number is inflated.

Done when you have four numbers: test count, wall time, ratio and coverage.

## 2. Cover each test

Measure which code lines each test runs, by itself:

1. Build the suite instrumented for coverage, together with every binary the tests start as a child process (a daemon, the CLI under test): their lines count too.
2. List every test with the runner (`cargo nextest list --message-format json` gives each test's binary and working folder).
3. Run every test alone, in parallel, each writing its profiles into a folder of its own, with a per-process name so child processes keep their own file (`LLVM_PROFILE_FILE=<dir>/<test>/%p-%m.profraw`). Unset anything that makes the runner share a build between tests.
4. Turn each test's profiles into the set of `file:line` it ran (`llvm-profdata merge` then `llvm-cov export -format=lcov` over every instrumented binary), keeping code lines only.
5. Map each listed test to its function in the source with a parser (in Rust, `syn` with `proc-macro2`'s `span-locations`), which also gives its exact line range, attributes and doc comment included. Tests a macro generates have no function of their own: keep them.

Done when every test has a line set and a line range, and you know the coverage of the union of all line sets.

## 3. Choose the core

First take out the tests that go whatever they cover:

- `source-scan-test`: reads the source tree, the docs or the manifests instead of running code (guards on names, wording, layering, file lengths, which tests exist).
- `snapshot-test`: compares stored output (snapshot files and their dependency).
- `text-match-test` whose only assertions are the drawn text of a screen, a footer, a help panel or a key list.

Then pick the core from what is left with a weighted greedy set cover: repeatedly take the test with the most not-yet-covered lines per line of its own length, until the chosen tests cover the floor. Every test in the core then covers lines no earlier pick did.

Estimate the ratio: the core's test lines, plus the helpers they use, over code lines. Above about 0.33, lower the floor a step (88%, then 85%) and pick again.

Done when you have a keep list that reaches the floor and an estimated ratio near 0.3.

## 4. Cut

Delete everything outside the keep list, by the exact line ranges from step 2, never by brace counting (string literals hold braces):

- Each file's deletions go bottom-up, and before any other edit to that file, so the line numbers still hold.
- Whole test files that are cut go with their `mod` declarations.
- Snapshot folders go, and the snapshot library leaves the manifests.

Done when only the core's tests are left in the tree.

## 5. Clean

The cut leaves helpers, fixtures and imports nothing uses. With warnings as errors, loop on the **check** until it is clean:

- Delete each unused item the compiler names (a helper, a constant, a fixture's field and its initialiser, a test-only method in production code), found by its range from the parser. A struct goes with its `impl` blocks.
- Apply the compiler's machine-applicable fixes for unused imports, variables and `mut`.
- Delete each test file and test module left with no test, with its declaration.
- Keep the data files the core still reads: fixtures, fake binaries, sample sources.

Done when the **check** passes with every warning on.

## 6. Verify

Run the **full suite**, then the **coverage** command. If coverage is under the floor, restore from git the cut tests that cover the most missing lines until it is back. Recompute the ratio.

Done when the suite is green, coverage is at or above the floor, and the ratio is near 0.3.

## 7. Rewrite the rules

The suite grows back unless the rules change with it. In the repo's agent instructions (`AGENTS.md`, `CLAUDE.md`), make the test section say:

- Tests stay at about 0.3 lines per line of code, with coverage at the floor.
- A test earns its place by covering logic no other test covers.
- A feature gets one test, at the interface the person or program uses.
- No snapshots, and no tests of layout, wording, key lists or the source.

Delete every mention of the deleted guards and the snapshot review from the docs, the code comments and `docs/agents/workflow.md`, and record the new suite time there.

Commit the purge and the rules together as `trim: purge to <n> tests, ratio <before>→<after>, coverage <before>→<after>`.

## 8. Log

Append one line per class to the **findings log**, so `/qa` can count them:

```
<date> | <class> | should | <scope> | deleted ×<n>
```

The classes are `redundant-test` (outside the core: covered nothing a kept test does not), `source-scan-test`, `snapshot-test` and `text-match-test`.

## Report

Before and after for: test count, wall time, test lines, code lines, ratio, and coverage overall and per crate or package. Then:

- the floor used and why, if it moved;
- the deleted guard files, by name;
- the tests restored in step 6;
- rules that only a deleted guard enforced, which nothing checks now.
