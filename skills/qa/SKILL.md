---
name: qa
description: QA pass over a commit range, hunting bugs, code quality, layered debt, performance and hollow tests; fresh fixers fix what is confirmed, and mistakes that repeat get corrected.
disable-model-invocation: true
argument-hint: <commit range, e.g. main~8..main>
---

# QA

This pass is the quality gate for everything the implementers build. Hunt real defects in a commit range, prove them, fix them, and log them so repeating mistakes get corrected at the root.

The roles below (**ticket**, **map**, **findings log**, **check**, **targeted test**, **full suite**, **integration**, **implementer**, **reviewer**) are bound in `docs/agents/workflow.md`. If that file is missing, set it up with the user from [`dispatch`'s WORKFLOW.md](../dispatch/WORKFLOW.md) first.

## 1. Scope

Pin the range: the argument, else everything since the last commit whose message starts with `qa:`. Read `git log --oneline <range>`, `git diff --stat <range>`, and the tickets the commits name, including the debt their implementers noted under `## Debt seen`: those are leads for the hunt. Done when you can state the range's intent in two sentences.

Ask once, now, where the fixes and corrections this pass makes are committed (see **integration**), and for permission to commit them there.

## 2. Hunt

Spawn one read-only reviewer agent per lens, in parallel. Each gets the range, the tickets, its lens, and the severity scale.

- **Correctness**: bugs, the ticket's intent missed, error and edge paths, concurrency, data loss. Look past the diff: callers, wire formats, on-disk data and public surfaces the change also moves.
- **Quality and performance**: the code must read as if designed with this requirement from the start. Flag the *layers* a patch leaves behind: shims, flags for an old path, the old way kept beside the new, duplicate paths, TODOs, workarounds where a restructure was due. Flag the opposite too: speculative generality, abstractions and options nothing needs. Also duplication, shallow modules, dead code, needless work or allocation on hot paths, and blocking calls on a UI thread or async runtime.
- **Tests**: every test is a cost each later change pays, so each test the range adds or changes must earn its place: it runs behaviour no other test runs, at an interface something uses, and fails when that behaviour breaks. Start from `git diff --numstat <range>`: test lines added against code lines added; more than about one line of test per three of code is where to look first. Flag `tautological-test` (expected value computed the way the code computes it), `implementation-coupled-test` (mocks internals, counts calls, reads private state), `empty-test` (asserts nothing that matters), `redundant-test` (another test already runs the same behaviour; name it), `snapshot-test`, `text-match-test` (layout, wording, key lists, footers) and `source-scan-test` (reads the source or docs). Flag too a test the range fixed after a change that kept behaviour the same, and a test a bug fix or refactor added that runs nothing new. Each is deleted, not patched.
- **Map**: does the map still describe the system after this range? A structural change missing from it is a finding. So is a doc line that copies a fact the code owns (a key list, a field list, a count): the fix points to the command or file that holds it, instead of updating the copy.

Severity: **blocker** = the intended case is wrong; **should** = a real bug, or debt a future change will pay for; **nit** = everything else, including other paths, rare cases and small costs. Report a nit only when fixing it leaves the code better; style a formatter or linter could enforce is not a finding.

Finding format: `[severity] file:line: claim. Evidence: <file:line chain, failing command, or script output>. Fix: <the proper fix>`. When a finding rests on one fact that cheap code can settle, run the real code and paste the output.

## 3. Confirm

Check every finding yourself against the code. Drop what doesn't hold, and what costs more to fix than it will ever save; downgrade anything mislabelled. What survives is fixed or ticketed. Done when each finding is confirmed with evidence or dropped.

## 4. Fix

Blockers and shoulds go to fresh implementer agents, one area of the code each, one after another in the checkout under review. Brief them with the implementer rules of `/dispatch`, copied verbatim from its "Per ticket" section ([SKILL.md](../dispatch/SKILL.md)); a fixer cannot load `/dispatch` itself, so the rules travel in the brief. The fix is the proper one, held to the finding's scope: restructure what the finding touches rather than patch around it, and nothing beyond. A fix that needs groundwork beyond the finding becomes a ticket instead.

Then one **sweep** agent takes every nit in one brief, with the same rules: each fix stays local (one function or file, no interface a caller depends on changes). A nit that turns out bigger comes back in its report, and you decide it: a ticket when it is a real should, else drop it.

Then the full suite once; one fixer for its failures. A second review round runs only while a blocker is open, and only over the code that changed. Two rounds at most. Commit as `qa: <range>: <summary>`.

## 5. Log

A **class** is a short reusable name for the kind of mistake (`tautological-test`, `old-path-kept`, `blocking-io-on-ui-thread`); it is only useful if it recurs under one name. Print the classes already in the log with their counts first, and pick each finding's class from that list; coin a new one only when none fits. Then append each confirmed finding:

```
<date> | <class> | <severity> | <file:line> | fixed|deleted|ticketed
```

## 6. Correct

Take every class that repeats: two or more entries since its last `corrected` line, or ever when it has none. For each, one after another, spawn a fresh reviewer agent with the class, its log entries, the path to [`correct`'s SKILL.md](../correct/SKILL.md), and these rules, verbatim:

> - **Method.** Follow that file's steps 1 to 3 for this class alone.
> - **Architecture.** When the highest level that works is architecture, stop and report the change it needs instead of making it.
> - **Git.** Leave every git state change to the coordinator.
> - **Report:** the level and why each higher one doesn't work, the check with the proof that it fails on a past mistake, and for a class that repeated after a correction, why the earlier check missed.

Commit each class as `qa: correct <class>`. An architecture correction becomes a ticket instead (the `/to-tickets` template, status `ready-for-agent`). Either way, append the class's `corrected` line as `correct`'s step 4 says, naming the check, commit or ticket.

## Report

The range, findings by severity with their outcomes, tests deleted, tickets written, the suite result, test and code lines the range adds before and after the pass (`git diff --numstat`), and the classes corrected with their level and check or ticket.
