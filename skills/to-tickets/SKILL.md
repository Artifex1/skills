---
description: Break a plan, spec, or the current conversation into tracer-bullet tickets in the tracker, each declaring its blocking edges and where it is verified.
disable-model-invocation: true
name: to-tickets
---
# To Tickets

Break a plan, spec, or conversation into a set of **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

Where a **ticket** lives, how **blocking** is recorded, the **status** values, the **glossary** and the **ADRs** are bound in `docs/agents/workflow.md`. If that file is missing, set it up with the user from [`dispatch`'s WORKFLOW.md](../dispatch/WORKFLOW.md) first.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes a reference (a spec or a ticket) as an argument, fetch it and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests): vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice is sized for one fresh implementer agent to finish well inside a single context window: `/dispatch` gives every ticket its own agent, and a ticket that sprawls rots that agent's context
- Any prefactoring should be done first

</vertical-slice-rules>

Give each ticket its **blocking edges**: the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

Give each ticket a **Verify by:** line: how we know it works. Every test is code each later change reads, runs and keeps green, so a new test is the exception. Most tickets are proven by the existing tests that already run the path, the types, or one command to run once and read (a CLI invocation and its output). Name a new test only when the ticket adds behaviour no test runs, with the seam where it sits (a CLI command's output, a crate's public function, a protocol round-trip). This is where tests get agreed, while the user is present; `/dispatch`'s implementers write one exactly there and nowhere deeper, or none.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each ticket, show:

- **Title**: short descriptive name
- **Blocked by**: which other tickets (if any) must complete first
- **What it delivers**: the end-to-end behaviour this ticket makes work
- **Verify by**: what proves it: existing tests, a command run once, or a new test at a named seam

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Does each **Verify by** that names a new test need one, or do existing tests or a one-off run already prove it?
- Are the blocking edges correct: does each ticket only depend on tickets that genuinely gate it?
- Should any tickets be merged or split further?

Slicing often turns up a decision the plan left open. Ask each one in this step, through the question tool with your recommendation first, and write the answer into its ticket; never settle it quietly in a ticket's wording.

Iterate until the user approves the breakdown.

### 5. Publish the tickets

Publish one ticket per slice to the tracker, in dependency order (blockers first) so each ticket's blocking edges can name real ids. Record blocking the way the workflow file says, and set each ticket's status to `ready-for-agent`. Use the template below for the body.

Work the **frontier**: any ticket whose blockers are all done. For a purely linear chain that means top to bottom.

<ticket-template>

# <id>: <Ticket title>

**What to build:** the end-to-end behaviour this ticket makes work, from the user's perspective, not a layer-by-layer implementation list.

**Verify by:** what proves this works: the existing tests that run it, a command to run once, or a new test and the seam where it sits.

**Blocked by:** the ids/titles of the tickets that gate this one, or "None (can start immediately)".

- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2

</ticket-template>

Avoid specific file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.
