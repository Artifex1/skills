# Workflow

The binding between the ticket-flow skills (`to-tickets`, `dispatch`, `inbox`, `qa`, `correct`, `trim-tests`, `grill`, `improve-codebase-architecture`) and one repo. The skills name **roles**; this file says where each role lives here and which commands run. Copy it to `docs/agents/workflow.md` and replace every example with this repo's answer.

## Tracker

- **Ticket**: where one ticket lives and what its id is.
  _Local:_ `.scratch/<feature>/issues/<NN>-<slug>.md`, id `<NN>`, one folder per feature. _Jira:_ one issue per ticket in project `KEY`, one epic per feature, through the Atlassian MCP tools.
- **Blocking**: how a ticket names the tickets that gate it.
  _Local:_ a `Blocked by:` line. _Jira:_ "is blocked by" links.
- **Status**: how a ticket's status is recorded, and the value for each role: `ready-for-agent` (fully specified), `ready-for-human` (needs the user), `done`.
  _Local:_ a `Status:` line. _Jira:_ the workflow states.
- **Open decision**: how a ticket shows it has a decision waiting on the user, so `inbox` can find it. The decision lines themselves always sit in the ticket's `## Decisions` section.
  _Local:_ an unchecked `- [ ] yours:` line is the marker; search the ticket folders for it. _Jira:_ a `decision-pending` label, removed when no open line remains.
- **Findings log**: append-only, one line per confirmed QA finding, readable in full so classes can be counted.
  _Local:_ `.scratch/qa/findings.md`. _Notion:_ a database with columns date, class, severity, location, outcome.

## Docs

- **Map**: the one-page architecture map. Keep it in the repo, next to the code: the rule that a change updates it in the same commit, and the user's review of its diff, both depend on that.
  _Default:_ `docs/architecture.md`.
- **Glossary**: _default_ `GLOSSARY.md`.
- **ADRs**: _default_ `docs/adr/`.

## Commands

- **Check**: the cheapest command that sees the whole change set. _e.g._ `cargo check`, `tsc --noEmit`.
- **Targeted test**: tests of one area. _e.g._ `cargo test -p <crate> <filter>`, `vitest run <path>`.
- **Full suite**: _e.g._ `cargo test --workspace`, `pnpm test`.
- **Mutation** (optional): mutation testing over a diff, for `dispatch`'s implementers. It runs on every ticket, so leave it unbound when the stack has no tool or it runs too long. _e.g._ `cargo mutants --in-diff <diff>`, `npx stryker run --incremental`, `mutmut`, `forge test --mutate <file>`, `slither-mutate`.
- **Coverage**: line coverage of the full suite, and the floor the suite keeps, for `trim-tests`. _e.g._ `cargo llvm-cov nextest --workspace --summary-only`, `pytest --cov`, `vitest run --coverage`; floor 90%.

## Git

- **Integration**: where a run's commits go by default, and whether a run ends in a PR.
  _e.g._ the current branch, no PR; or a branch `dispatch/<feature>` per run, pushed, with a PR opened at the end (`gh pr create`).

## Agents

One entry per provider the repo can run. With a single provider, list just that one.

- **Implementer**: model and effort for `dispatch`'s implementers and the fixers. _e.g._ Claude: `sonnet`, or `opus` at `medium`. Codex: `terra` or `sol`.
- **Reviewer**: model and effort for `qa`'s lenses and the decision panel. _e.g._ Claude: `opus`. Codex: `sol`.
- **Headless**: the command that runs the provider's reviewer with a prompt and no session, so the other provider can consult it. _e.g._ Claude: `claude -p --model opus "<prompt>"`. Codex: `codex exec -m sol "<prompt>"`.

The **outside reviewer** is the reviewer of a provider other than the one running the main thread, run through its headless command: a coordinator on Claude consults `sol`, one on Codex consults `opus`. It exists only when a second provider is listed.
