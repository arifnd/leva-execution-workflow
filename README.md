# LEVA Execution Workflow

![Workflow](./workflow.png)

A lightweight execution workflow for structured human-LLM collaboration using external state.

LEVA is not a framework, an autonomous agent system, or a specification standard. It is a lightweight, tool-agnostic workflow that helps structure iterative collaboration between humans and LLMs within an execution context and constraints.

Rather than attempting to replace developer workflows with rigid automation, LEVA focuses on creating a simple, easy-to-learn execution structure that supports a variety of working styles with AI tools.

## Table of Contents

- [Install as an Agent Skill](#install-as-an-agent-skill)
  - [Global install (all projects)](#global-install-all-projects)
  - [Project install (shared with contributors)](#project-install-shared-with-contributors)
  - [Shared directory](#shared-directory)
  - [HTTP catalog (remote distribution)](#http-catalog-remote-distribution)
  - [Usage](#usage)
- [Why LEVA Exists](#why-leva-exists)
  - [Core Idea](#core-idea)
  - [Key Principle](#key-principle)
  - [Workflow Overview](#workflow-overview)
  - [Core Stages](#core-stages)
  - [State Model](#state-model)
  - [Workflow Evolution](#workflow-evolution)
  - [Example Use Case](#example-use-case)
  - [Reconciliation](#reconciliation)
  - [When LEVA Works Well](#when-leva-works-well)
  - [When LEVA Is Less Suitable](#when-leva-is-less-suitable)
  - [Relationship to Spec-Driven Development](#relationship-to-spec-driven-development)
  - [Philosophy](#philosophy)
  - [License](#license)

## Install as an Agent Skill

The workflow is packaged as a portable [Agent Skill](https://opencode.ai/docs/skills/) so AI coding agents can load the full LEVA rules on demand.

> **Note:** The Agent Skill is only a static packaging of LEVA's rules for agents. It is not LEVA itself and does not make the workflow dynamic, autonomous, or tool-specific. The LEVA concept remains a lightweight, tool-agnostic workflow between humans and LLMs. You can use LEVA without installing the skill.

```text
skills/
├── index.json                     # HTTP catalog for remote distribution
└── leva-workflow/
    ├── SKILL.md                   # Skill instructions (ID: leva-workflow)
    └── references/
        ├── example-task.md        # Filled task file example
        └── example-superseded-task.md  # Superseded task example
```

Works with any agent that reads `SKILL.md` skills: OpenCode, Claude Code, and other tools that scan `.opencode/skills`, `.claude/skills`, or `.agents/skills`.

### Global install (all projects)

```sh
git clone https://github.com/arifnd/leva-execution-workflow.git
mkdir -p ~/.config/opencode/skills
cp -R leva-execution-workflow/skills/leva-workflow ~/.config/opencode/skills/
```

For Claude Code or other compatible agents, copy the same folder to `~/.claude/skills/` or `~/.agents/skills/`.

### Project install (shared with contributors)

Commit the skill into the repository so every agent session picks it up automatically:

```sh
mkdir -p .opencode/skills
cp -R /path/to/leva-execution-workflow/skills/leva-workflow .opencode/skills/
```

### Shared directory

Keep one copy on disk (for example a team repo or synced folder) and register it in `opencode.json` / `opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["~/shared/opencode-skills"]
}
```

The directory must contain `leva-workflow/SKILL.md`. Relative paths resolve from the active working directory; `~/` and absolute paths also work. Entries are merged across configs.

### HTTP catalog (remote distribution)

Host this repository (or just the `skills/` directory) on any static host, then add the catalog base URL:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["https://example.com/opencode/skills/"]
}
```

OpenCode fetches `<base-url>/index.json` and downloads each file from `<base-url>/leva-workflow/<file>`. Bump `version` in `skills/index.json` whenever skill files change so clients refresh their cache.

This repository publishes `skills/` to GitHub Pages automatically on every change via [`.github/workflows/pages.yml`](.github/workflows/pages.yml). One-time setup by a repository admin: open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["https://arifnd.github.io/leva-execution-workflow/"]
}
```

The raw GitHub URL works as a fallback with no hosting setup:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["https://raw.githubusercontent.com/arifnd/leva-execution-workflow/main/skills/"]
}
```

### Usage

Once installed, the agent advertises the skill automatically and loads it when relevant, or you can reference it explicitly:

```text
@leva-workflow create tasks from this spec
@leva-workflow do task 1
@leva-workflow mark task 1 done
@leva-workflow adjust task 2: use the existing auth middleware
@leva-workflow supersede task 10 with task 19
```

Common requests: "create a plan/tasks", "do task 3", "do phase 1", "do tasks 4 and 5 in parallel", "mark task 1 done", "adjust task 2", "supersede task 10 with task 19". The skill writes and maintains `tasks/index.md`, `tasks/task-{id}.md`, `tasks/done/`, and `tasks/superseded/` at the project root; see [`skills/leva-workflow/SKILL.md`](skills/leva-workflow/SKILL.md) for the full rules, [`example-task.md`](skills/leva-workflow/references/example-task.md) for a filled task, and [`example-superseded-task.md`](skills/leva-workflow/references/example-superseded-task.md) for a superseded task.

# Why LEVA Exists

As LLMs become increasingly integrated into software development workflows, many developers encounter recurring problems with long-running AI-assisted tasks:

- too many prompts
- context overload
- hidden conversation states
- inconsistent execution continuity
- blind trust in the resulting output

In practice, adding more context often reduces execution quality rather than improving it.

These problems typically result in:

- noisy or unfocused output
- difficulty resuming between sessions
- inconsistent multi-step execution
- reduced traceability
- inefficient token usage

LEVA emerged from iterative experiments in real-world development workflows as an attempt to structure these interactions more explicitly.

## Core Idea

LEVA approaches AI-assisted development as a state management problem, not just a prompting problem.

Instead of relying on large prompts or rigid specification systems, LEVA externalizes execution state into lightweight artifacts like Markdown files.

The workflow is built around a simple iterative loop:

> **List → Execute → Validate → Adjust**

This creates a lightweight execution cycle where state becomes:

- inspectable
- progressable
- human-readable
- model-readable
- independent of a single conversation session

## Key Principle

> LEVA does not improve the model. It structures how humans manage execution, context, and validation while collaborating with LLMs.

## Workflow Overview

LEVA is not strictly linear.

It works more like a state-based execution loop:

```mermaid
flowchart TD
    A[List] --> B[Execute]
    B --> C[Optimistic State Update]
    C --> D[Validate]
    D --> E["Adjust<br/>State Reconciliation"]
    E --> B
```


## Core Stages

### 1. List

Break problems into smaller, explicit execution units.

Examples:

- API routes
- models
- validation rules
- tests
- refactoring tasks

Tasks are stored in lightweight external artifacts such as:

- `tasks/index.md`
- `apis.md`
- `tests.md`

The goal is not rigid planning, but scoped execution clarity.

Example:

```
Create route structure from existing models and store it in apis.md
```

### 2. Execute

Execute one scoped task at a time.

Principles:

- minimize active context
- avoid unrelated tasks
- keep execution bounded
- reduce context noise

Example:

```
Implement only User Management routes from apis.md
```

LEVA intentionally favors smaller iterative execution over large multi-feature prompts.

### 3. Validate

Execution results must be validated outside the model.

Validation may include:

- automated tests
- runtime verification
- static analysis
- manual inspection

Examples:

- `pytest`
- `php artisan test`
- API verification
- CLI execution checks

This step grounds correctness in system reality rather than conversational confidence.

### 4. Adjust

Update workflow state based on validation results.

Possible actions:

- confirm completed tasks
- reopen failed tasks
- refine remaining task structures
- correct optimistic execution assumptions

Example:

```
Continue Schedule Management routes after fixing validation failures
```
This creates iterative state reconciliation between:

- intended execution
- generated output
- actual system behavior

## State Model

LEVA uses a lightweight hybrid state model.

### Optimistic State

Immediately after execution:

- tasks may temporarily be marked as completed
- execution continues quickly
- correctness is assumed provisionally

### Confirmed State

After validation:

- task status is verified
- failed execution is corrected
- state is synchronized with reality

This enables fast iteration without fully sacrificing correctness.

## Workflow Evolution

LEVA did not begin as a complete system design.

The workflow evolved iteratively through repeated experimentation:

```mermaid
flowchart LR
    A["Single<br/>Prompts"]
        --> B["Artifact-Based<br/>Context"]

    B --> C["Scoped<br/>Execution"]

    C --> D["tasks/index.md"]

    D --> E["Explicit<br/>Execution State"]

    E --> F["Validation-Driven<br/>Reconciliation"]
```

Many workflow rules emerged from practical failures during real AI-assisted development sessions.

For example:

```
Do not read files in tasks/done/
```

This rule emerged after observing that tasks completed in the past could pollute the active execution context and reduce focus on output.

## Example Use Case

A typical iterative workflow may include:

### Task Breakdown

- `models.md`
- `apis.md`
- `tests.md`
- `tasks/index.md`

### Sequential Execution

- implement model layer
- implement API layer
- generate tests
- refactor incrementally

### Validation

- run automated tests
- inspect runtime behavior
- verify API outputs


## Reconciliation

- update task status
- reopen failed tasks
- adjust remaining execution plan

## When LEVA Works Well

LEVA is particularly useful for:

- multi-step development tasks
- iterative feature development
- AI-assisted debugging
- refactoring workflows
- token-constrained environments
- long-running development sessions

## When LEVA Is Less Suitable

LEVA is not designed for:

- one-shot prompting
- fully autonomous systems
- highly exploratory brainstorming
- zero-overhead interactions
- rigid specification enforcement

## Relationship to Spec-Driven Development

LEVA does not reject structured planning.

However, it intentionally avoids highly rigid specification-driven workflows.

Developers work differently:

- iteratively
- conversationally
- incrementally
- experimentally

LEVA aims to provide lightweight execution structure without forcing a single style of thinking or development.

The goal is not to replace human workflows, but to support them.

## Philosophy

LEVA is based on a simple observation:

> The quality of AI-assisted development depends not only on model capability, but also on how humans structure execution, context, and state management.

## License

MIT