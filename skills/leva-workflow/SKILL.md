---
name: LEVA Workflow
description: LEVA (List → Execute → Validate → Adjust) is a lightweight, tool-agnostic workflow for structured human-LLM collaboration using external state: inspectable task files in tasks/ (index.md + task-{id}.md) that survive across sessions and are confirmed by validation, not conversational confidence. Use when asked to create a plan or tasks (write task files), execute a task/phase/range/parallel batch, mark tasks done, or adjust tasks.
---

# LEVA Workflow

**LEVA** (**L**ist → **E**xecute → **V**alidate → **A**djust) is a lightweight, tool-agnostic execution workflow for structured human-LLM collaboration using external state, not a framework, autonomous agent system, or specification standard. It treats AI-assisted development as state management: state lives in inspectable, human/model-readable Markdown (`tasks/index.md`, `task-{id}.md`) independent of a single conversation.

The loop is iterative, not linear. Execute yields an *optimistic* state; Validate confirms or corrects it against reality outside the model (tests, runtime checks, static analysis, manual inspection); Adjust reconciles intent, output, and actual behavior, then loops back.

| Step | Who | Meaning |
| ---- | ---- | ---- |
| **L**: List | AI + human | Break work into small explicit units in `tasks/`; scoped clarity, not rigid planning |
| **E**: Execute | AI | One scoped task at a time, bounded context, no unrelated work |
| **V**: Validate | Human | Verify results outside the model and confirm state |
| **A**: Adjust | Human commands, AI applies | Reconcile state: confirm, reopen/fix, refine remaining tasks, loop |

Good for multi-step development, iterative features, debugging, refactoring, token-constrained and long-running sessions.

All task state lives in `tasks/` at the project root; filled examples: `references/example-task.md` (review state) and `references/example-superseded-task.md` (superseded state). The example assumes a `docs/prd.md` spec, which is optional. Never keep plans or tasks only in chat.

## Before LEVA: spec and discussion

Start from a spec, PRD, app idea with features, or discussion of stack, architecture, data model, and features.

- Discuss, clarify, propose. Do **not** create files in `tasks/` yet.
- Start List only when the human explicitly asks to create a plan or tasks ("create a plan", "create tasks", "split this into tasks", "create the task breakdown", "make tasks from this spec"); writing them as files in `tasks/` is the default result.

## Files

### `tasks/index.md`

- Left checkbox per task: `- [ ]` undone, `- [x]` done. Superseded entries carry no checkbox.
- Undone tasks first under `## Undone`, grouped by phase (`### Phase 1: Foundation`) or area if no phases; done tasks below under `## Done`, under their phase/area heading; superseded tasks last under `## Superseded`.
- Keep phases in order; append new tasks at the bottom of their phase.
- Compact entries link the detail file; omit area tag (area stays in detail file):
  - undone: ``- [ ] [T003](task-003.md) Add CRUD API · high · dep T002 · par T005 *``: priority is always present (`high`/`medium`/`low`), `· dep Txxx` lists pending dependencies, and `· par Txxx` lists parallel-safe undone tasks (omit when none). A trailing ` *` (space then asterisk, without `·`) marks that every `Breakdown` and `Acceptance criteria` box is checked and the task is in `review` awaiting human validation, including when some or all `Manual validation` items were converted to automated tests (plain list items, no checkbox); omit it while breakdown/acceptance work remains or after the task is done;
  - done: ``- [x] [T001](done/task-001.md) Project scaffold``: checkbox, link, title only; drop all markers including `*`.
  - superseded: ``- [T010](superseded/task-010.md) Harden backup path creation and durability - skipped, superseded by T019``: no checkbox, link to the moved detail file, title, then the reason and superseding task.
- Blank line between every heading and its list.
- Header info (all optional except short intro): intro; optional `Docs:` links to specs/architecture (omit if none); `**Progress:**` counts (done/total, review, undone) over active tasks, excluding superseded tasks; short `## How to use` with commands + marker legend (including trailing `*` for tasks whose breakdown and acceptance are complete and awaiting human validation, including when manual validation was converted to automated tests); `## Execute map`: a compact `text` code block of remaining undone tasks, one line per chain/group: use `→` for dependency chains, `←` for joins (`T024 → T029 ← T028`), `·` to group independent tasks on one line, and `!` for blocked tasks (add a `! = blocked (Txxx)` note below the block; `*` is reserved for ready-for-manual-validation markers on undone index entries). Task IDs only, no titles/labels; repeat IDs on separate lines for branches if needed. Keep updated on every add/start/complete/adjust/un-complete.

````markdown
# Implementation Tasks

Short description of the plan.

Docs: [Architecture](../docs/architecture.md) · [PRD](../docs/prd.md)   <!-- optional: omit if no docs -->

**Progress:** 1 / 5 completed · 0 in review · 4 undone

## How to use

- Run work with `do task 3`, `do phase 1`, `do task 1-5`, or `do tasks 4 and 5 in parallel`.
- Markers: `high` / `medium` / `low` = priority · `dep` = finish those tasks first · `par` = safe to run alongside that task · `*` = breakdown and acceptance criteria complete, awaiting human validation (trailing marker on undone entry, also when manual validation items were converted to automated tests).
- A task is complete only after human validation; details live in `task-{id}.md`, `done/`, or `superseded/`.

## Execute map

```text
T002 → T003 → T004
T003 → T005
```

## Undone

### Phase 1: Foundation

- [ ] [T002](task-002.md) Configure SQLite database · high *

### Phase 2: Core features

- [ ] [T003](task-003.md) Add bookmark CRUD API · high · dep T002
- [ ] [T004](task-004.md) Add settings page · medium · dep T003 · par T005
- [ ] [T005](task-005.md) Add import/export CLI · low · dep T003 · par T004

## Done

### Phase 1: Foundation

- [x] [T001](done/task-001.md) Project scaffold

## Superseded

- [T010](superseded/task-010.md) Harden backup path creation and durability - skipped, superseded by T019
- [T013](superseded/task-013.md) Preflight free disk space and durable backup - skipped, superseded by T019
````

### `tasks/task-{id}.md`, `tasks/done/task-{id}.md`, and `tasks/superseded/task-{id}.md`

One detail file per task; zero-padded 3-digit ID (`task-001.md`, shown `T001`).

- Next ID after highest `task-*.md` across `tasks/`, `tasks/done/`, and `tasks/superseded/`; never reuse/renumber. Create `tasks/done/` and `tasks/superseded/` when needed.
- Undone at `tasks/task-{id}.md`; done moved to `tasks/done/task-{id}.md`; superseded moved to `tasks/superseded/task-{id}.md`.
- `Status`: `planned` | `in-progress` | `review` | `done` | `superseded`. `Priority`: `high` | `medium` | `low` (default `medium`); explicit human requests override.
- `Parallel with`: IDs safe to run alongside this task, or `-`. List another task only if: both undone; neither `Depends on`/`Blocks` the other (directly or transitively); `Files` paths don't overlap (including shared dirs/lockfiles); no shared exclusive runtime resources (ports, databases, dev servers). Keep symmetric (T003 lists T004 ⇔ T004 lists T003).
- Include `Phase` and `Area` in meta so files stay self-contained after moving to `tasks/done/` or `tasks/superseded/`.
- Superseded detail files keep the original metadata table with `Status: superseded`, keep their sections intact, record `Superseded by Txxx: <reason>.` in `Notes`, and are never executed or ticked.
- Metadata is a 4-column table at the top of each detail file with two Field/Value pairs per row: Phase/Area, Status/Priority, Depends on/Blocks, Parallel with/Spec. Keep that field order and use `-` for empty values.
- Order by ID unless dependency; suggested order: phase → priority (`high` → `medium` → `low`) → ID.
- Tick breakdown/acceptance boxes only when done and verified.
- `Manual validation` has two forms: actual human checks use checkboxes (`- [ ] ...`) and are only ticked by the human; checks convertible to unit or integration tests are written as plain list items (`- ...`) without a checkbox, with a note naming the test and path and stating that the automated test runs during Execute.
- Keep `Breakdown` (how AI executes) separate from `Acceptance criteria` (how completion is judged); don't repeat wording.
- Size: fit one execute session and one validation pass; split if `Breakdown` > ~6–8 items or multiple independent deliverables.
- Blank line after every heading before its list/table/paragraph.

````markdown
# T001: Short task title

| Field | Value | Field | Value |
| --- | --- | --- | --- |
| **Phase** | 1 - Foundation | **Area** | foundation |
| **Status** | planned | **Priority** | medium |
| **Depends on** | - | **Blocks** | T002 |
| **Parallel with** | T004, T005 | **Spec** | [PRD §1](../docs/prd.md#foundation) |

## Goal

What the task delivers and why, in one or two sentences.

## Context

Decisions, constraints, patterns, gotchas. Optional for trivial tasks.

## Breakdown

- [ ] Ordered implementation step
- [ ] Ordered implementation step

## Out of scope

- Work deliberately not part of this task. Optional.

## Files

| Path | Action |
| --- | --- |
| `path/to/file` | create / update / remove |

## Acceptance criteria

- [ ] Verifiable outcome (how completion is judged)

## Verification

```bash
# automated commands and expected result
command that proves the task works
```

## Manual validation

- [ ] Human check: what to open/run and what should be seen.
- Convertible check: <what to verify> (converted to unit/integration test `<test name>` in `<path>`; automated, no manual checkbox).

## Notes

- Deviations, decisions, blockers. Optional.

## Outcome

- What actually changed, verification results, pending items.
````

Always include `Goal`, `Breakdown`, `Acceptance criteria`, `Verification`, `Manual validation`; add `Context`, `Out of scope`, `Files`, `Notes`, `Outcome` when useful. `Spec` is optional. Convertible `Manual validation` items are plain list items without checkboxes; human-only items keep checkboxes. Filled example: `references/example-task.md` (review state, after Execute and before human validation).

## The LEVA loop

### L: List (create tasks)

Triggered only when the human asks to split the spec/plan into tasks.

1. Create `tasks/` if missing.
2. Break into multiple atomic tasks; on a first breakdown from a PRD/app specs group by phase (e.g. `Phase 1: Foundation`, `Phase 2: Core features`, `Phase 3: Polish`) with multiple tasks per phase.
3. For each task allocate the next ID and write `tasks/task-001.md`: start with the 4-column metadata table and set `Status` to `planned`; fill `Phase`, `Area`, `Priority`, `Depends on`/`Blocks`, `Parallel with`, and `Spec`. Then add `Goal`, `Breakdown`, `Acceptance criteria`, `Verification`, `Manual validation`, plus `Context`, `Out of scope`, `Files`, `Notes`, and `Outcome` as applicable.
4. Add each task as a compact unchecked line in `tasks/index.md` under `## Undone` and its phase heading, in ID order: `- [ ] [T00X](task-00X.md) Title · <priority>` plus `· dep T00Y` for pending dependencies, `· par T00Z` for undone parallel tasks, and a trailing ` *` (space then asterisk, no `·`) once every `Breakdown` and `Acceptance criteria` box is checked and the task awaits human validation (including when all `Manual validation` items are converted to automated tests); omit it for new planned tasks.
5. Update `## Execute map` per the format above; report the breakdown and stop, noting parallel tasks (e.g. "T004 and T005 can run in parallel"). Do not implement until asked.

### E: Execute (AI, on command)

Execute only the requested scope:

- **"do task 1"** (`T001`, `task-001`) → that task.
- **"do phase 1"** → all undone tasks under Phase 1, ID order.
- **"do task 1-5"** → T001–T005, ID order, skipping done.
- **"do tasks 1, 3 and 4 in parallel"** → run concurrently (subagents if available) only if every listed task appears in the others' `Parallel with`; otherwise explain why and run sequentially in ID order. Use priority order when asked "by priority".
- Otherwise run sequentially one at a time; never parallelize unless asked.
- Never execute tasks under `tasks/superseded/`; if a requested task is superseded, report it and skip it.
- Warn before proceeding if a requested task depends on an unfinished task.

Per task:

1. Set `Status: in-progress`.
2. Work through `Breakdown`; tick each item as completed.
3. Run `Verification`; tick `Acceptance criteria` only when passing.
4. Update the detail file: `Files` if touched files differ, `Notes` for deviations, `Outcome` with changes, results, pending items. Do not tick `Manual validation` checkboxes (human's). For plain-list `Manual validation` items converted to unit/integration tests, run the automated tests during Execute, record the test name and pass result in `Outcome`, and keep the item as a plain list item without a checkbox.
5. Set `Status: review` and report; leave unchecked in `index.md`; ensure the line ends with trailing ` *` whenever all `Breakdown` and `Acceptance criteria` boxes are checked and the task awaits human validation, including when all `Manual validation` items were converted to automated tests; only human validation completes it.
6. Stop at the end of the requested scope.

### V: Validate (human, then AI records it)

Human manually checks/tests and accepts. When they say the task is done (e.g. "mark task 1 done"):

1. Tick confirmed human `Manual validation` checkboxes (if any; converted plain-list items are already covered by automated tests) and set `Status: done`. Remove its ID from every other task's `Parallel with` and drop now-empty `par` markers from their index lines.
2. Move `tasks/task-001.md` → `tasks/done/task-001.md`.
3. In `index.md`: change `- [ ]` to `- [x]`, update link to `done/task-001.md`, drop all markers including trailing `*` (keep checkbox/link/title), move under `## Done` in its phase/area heading, keep order. Remove empty undone phase headings.
4. Update other tasks' `dep`/`par` markers and trailing `*` when their readiness for human validation changes (all `Breakdown` and `Acceptance criteria` checked and human acceptance still pending, whether `Manual validation` has unchecked checkboxes or converted plain-list automated tests), `**Progress:**`, and `## Execute map` (remove completed task; undone only).

To un-complete: reverse these changes, recalculate `Parallel with`, restore trailing ` *` if all `Breakdown` and `Acceptance criteria` boxes are checked and human validation or acceptance is still pending (including tasks whose `Manual validation` items were converted to automated tests), and restore under `## Undone`.

### A: Adjust (human command, AI applies)

When the human reports fixes/changes after checking/testing:

1. Apply the change and update the detail file (`Breakdown`, `Acceptance criteria`, `Files`, `Out of scope`, `Manual validation`, etc.). Log the human command and change in `Notes` or adjustment history in `Outcome`.
2. New scope → new task with the next ID in the right phase/index section instead of overloading the current task.
3. Keep unchecked; set `Status: in-progress` (or `review` once verified) → Execute → Validate again.
4. Plan changes → add/remove/reorder/regroup tasks in both `index.md` and detail files; recalculate `Priority`, `Parallel with`, index markers (`· high`/`medium`/`low`, `· dep`, `· par`, trailing `*` for tasks whose breakdown and acceptance are complete and awaiting human validation, including converted-test manual validation), and `## Execute map`.
5. Keep `index.md` and detail files in sync.

### Supersede a task (human command, AI applies)

When the human says a task is skipped, obsolete, duplicate, or replaced by another task (for example, "supersede task 10 with task 19"):

1. Set the task's metadata `Status` to `superseded` and add `Superseded by T019: <reason>.` to `Notes`. Do not execute it.
2. Move `tasks/task-{id}.md` to `tasks/superseded/task-{id}.md`.
3. In `index.md`, remove the task from `## Undone` (or `## Done` if a completed task is being retired) and add a no-checkbox entry under `## Superseded` in ID order: `- [T010](superseded/task-010.md) Harden backup path creation and durability - skipped, superseded by T019`.
4. Remove the superseded ID from every other task's `Parallel with` and drop now-empty `par` markers. Redirect `Depends on`/`Blocks` from the superseded task to the superseding task when the work moved there, or remove them when nothing replaces it. Keep `Depends on`/`Blocks` symmetric.
5. Recalculate `Priority`, index markers (including trailing `*` for tasks awaiting human validation, including converted-test manual validation), `**Progress:**` (exclude superseded tasks from total, undone, and review counts), and `## Execute map` (remove the superseded task and rewire chains to the superseding task where applicable).
6. Confirm no undone entry or execute map line references the superseded task, and report the updated `## Superseded` entry and dependency chain.

To un-supersede: reverse these changes, restore the detail file under `tasks/`, recalculate `Parallel with` and dependency links, and restore the index entry under `## Undone`.
