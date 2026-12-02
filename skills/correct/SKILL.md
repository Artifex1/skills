---
name: correct
description: Make a repeating mistake impossible, fixing each class that repeats in the findings log at the highest level that works.
disable-model-invocation: true
---

# Correct

The agents in this repo see only the files they open, copy the nearest example, and take the shortest path that compiles. When a class of mistake repeats in the findings log, change the repo so the next agent cannot make it again. `/qa` runs this for its repeats at the end of every pass; type `/correct` to run it by hand. Adapted from pstack's `correct`.

The **findings log**, **check** and **targeted test** roles are bound in `docs/agents/workflow.md`. If that file is missing, set it up with the user from [`dispatch`'s WORKFLOW.md](../dispatch/WORKFLOW.md) first.

## 1. Pick the classes

A class **repeats** when the findings log holds two or more entries for it since its last `corrected` line, or ever when it has none. Take every class that repeats, and read the code behind its entries until you can describe the mistake's shape in one sentence.

A class that repeats after a correction is the stronger signal: the earlier check missed. Find out why (its path is gone, it scans too narrowly, the mistake took a new route), then move up a level or widen the check.

## 2. Fix each at the highest level that works

1. **Architecture**: one owner per piece of state, one supported way per task; hide internals so the wrong import fails to compile; delete the old way an agent would copy.
2. **Types**: make the bad state unwritable.
3. **A check the build enforces, whose error names the fix**: a crate or package boundary, private visibility, a dependency rule, or a linter rule (Clippy's `disallowed-methods` and `disallowed-types`, ESLint's `no-restricted-imports`, a Semgrep rule run by the check). Write it as an allowlist that names where the thing may happen ("only `tile/ui/` builds a `Button`"), so a new route to the mistake fails too. Fix or explicitly allow the existing occurrences. The build and the linter hold these rules; a test that reads the source would be one more test to keep green, so the test suite holds behaviour only.
4. **A behaviour test**, one, at the public interface, covering code no other test covers.
5. **AGENTS.md or docs**, last, and only for judgement calls: nothing fails when an agent skips them.

Done for a class when its level is chosen and you can say why each higher level doesn't work.

## 3. Prove

Every new check must fail on a real past mistake from the log: reintroduce it, watch the check fail with an error that names the fix, revert. Run the check, and the targeted test when the level is a behaviour test. Ask once for permission to commit, then commit one class per commit.

## 4. Mark

Append to the findings log, with the `missed` field for a class that repeated after a correction:

```
<date> | <class> | corrected | <level> | <check path, commit or ticket> | missed: <why the earlier check missed>
```

## Report

Each class: its entry count, the level chosen and why higher levels didn't work, the proof that its check fails on the past mistake, and why an earlier check missed it.
