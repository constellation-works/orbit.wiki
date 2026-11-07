# Orbit User Guide

**Orbit** is the engineering framework for AI coding agents. It brings the disciplines that keep code maintainable — tasks, decision records, structured audit, conflict-aware parallel execution — into the agent-driven workflow without making them expensive.

Orbit sits *above* your agent CLIs (Claude Code, Codex CLI, Gemini CLI, or any OpenAI-compatible endpoint). Agents still do the coding; Orbit makes sure every change is intentional, reviewable, and traceable months later.

---

## Why Orbit Exists

Without Orbit, an engineer prompting agents repeatedly ends up with:

- No durable record of *why* a change was made
- No acceptance criteria, so validation is ad-hoc
- Merge conflicts when two agents edit the same files
- No way to reconstruct the decision process six months later
- Audit gaps that make incidents painful to investigate

Orbit enforces the good habits by default while making them cheap:

- Every piece of work starts as a **Task**
- Decisions that need a human are raised as **decision requests** and answered on the record
- Every tool call and provider exchange is recorded in a queryable **Audit Log**
- Parallel agent runs are isolated in git **worktrees** with file-level **locks**
- A local **search index** over tasks and frictions lets agents find past work instead of grepping

The result: you can safely run multiple agents against the same codebase in parallel and still ship clean, auditable code.

---

## Core Concepts

| Concept | What it is | Why it matters |
|---------|------------|----------------|
| **Task** | Durable intent record (an ID like `PREFIX-00042`, using the prefix you chose at `orbit init`) with description, acceptance criteria, plan, execution summary, review record, and artifacts | Survives sessions, branches, and time. Every commit carries the task ID. |
| **Friction** | Captured operational pain with tags and resolution status | Makes self-reported tooling friction first-class so the team can systematically remove it. |
| **Decision request** | A question Orbit raises when held work needs a human answer (`orbit decision`) | Work waits visibly for you instead of guessing or stalling silently. |
| **Audit Log** | Append-only, structured events for every tool call, provider I/O, and state transition | Queryable history with agent identity attached. |
| **Worktree + Locks** | Each `run ship` execution gets its own git worktree; file locks are reserved before agents start | Prevents two agents from editing the same files and producing unresolvable merge conflicts. |

---

## Installation

### Recommended: npm

You need macOS or Linux (x64 or arm64; on Windows, use WSL2), Node 18 or newer, and at least one signed-in agent CLI. Install the GitHub CLI (`gh`) and sign in if you want pull requests.

```bash
npm install -g @orbit-tools/cli
orbit init
orbit --version
```

To upgrade later, run `orbit update --check` to see what is new, then `npm install -g @orbit-tools/cli@latest`.

### Agent plugin (limited surface)

To give a single agent Orbit's MCP tools and skills without installing the CLI on your `PATH`, install the plugin. For Claude Code:

```bash
/plugin marketplace add constellation-works/orbit
/plugin install orbit
```

Codex and Cursor setup is in the [install guide](https://orbit-cli.com/getting-started/install/#install-as-an-agent-plugin).

**Plugin vs CLI differences** (important):

- The dashboard (`orbit web serve`) and cross-agent workspace setup still need the CLI install above
- The plugin launches a pinned version of the CLI rather than the one on your `PATH`

Use the **CLI** for real engineering work.

---

## First-Time Setup (Human Walkthrough)

### 1. Global initialization

```bash
orbit init
```

`orbit init` asks for a machine name and a task-ID prefix, detects your agent CLIs and links Orbit's skills into them. It creates `~/.orbit/` — the **canonical home** for:
- All task bundles (`~/.orbit/tasks/workspaces/<id>/`)
- Global skills
- The audit and run database (`orbit.db`)
- Cross-workspace configuration

You only run this once per machine (or after deleting `~/.orbit`).

### 2. Per-workspace initialization

From **inside the repository** where you want to use Orbit:

```bash
orbit workspace init --mcp
```

What this does:
- Creates `.orbit/` at the repo root (your workspace-local state)
- Registers the Orbit MCP server with your local agent CLIs (Claude Code, Codex, Gemini)
- Offers to install the headless browser kit when the repository has a web UI (`orbit config browser-kit install` does it later)

**Important files created**:
- `.orbit/config.yaml` — contains the stable `workspace_id`
- `.orbit/resources/` — workspace-local activity, job and policy definitions (customizable)
- `.orbit/state/` — worktrees, logs and run state for this workspace

Add `--ship-mode local` to skip pull requests. Review and commit the checkout files `workspace init` lists, including MCP client files, before the first ship.

### 3. Verify everything works

```bash
orbit workspace show
orbit doctor
orbit task list
```

You should see your workspace registered, a passing health check and an empty task list. Your agent can also do all of this: ask it to "set up Orbit for this repo" and the bundled `orbit-setup` skill takes it from there.

---

## The Task Lifecycle

```
proposed ──approve──▶ backlog ──start──▶ in-progress ──(work)──▶ review ──approve──▶ done
     │                                    │
     │                                    └── reject ──▶ rejected
     │
     └── reject ──▶ rejected
```

**States** (visible in `orbit task list --status` and `orbit task show`):

- **proposed** — Task exists but has not been approved for work
- **backlog** — Approved, ready to be picked up
- **in-progress** — An agent or human has started execution
- **review** — Work complete; awaiting review and merge
- **done** — Accepted and closed
- **blocked** — Temporarily paused (waiting on a dependency or decision)
- **someday** — Wanted but not actionable yet; agents skip it
- **rejected** / **archived** — Terminal states

### Creating a task (two ways)

**Via CLI (precise):**
```bash
TASK_ID=$(orbit task add \
  --title "Add rate limiting to the auth endpoint" \
  --description "..." \
  --complexity medium \
  --acceptance-criteria "Returns 429 on > 100 req/min per IP" \
  --acceptance-criteria "...")
```

**Via agent (recommended for complex work):**
Just say to your agent:
> "Create an Orbit task for adding rate limiting to the auth endpoint. Include clear acceptance criteria."

The agent will call `orbit.task.add` through MCP.

### Typical human flow for a task

```bash
# 1. See what's proposed or in backlog
orbit task list --status proposed,backlog

# 2. Inspect a task in detail (this is your primary debugging tool)
orbit task show <ID>

# 3. Approve it for work (proposed -> backlog)
orbit task update <ID> --approve

# 4. (Optional) Mark it started
orbit task update <ID> --status in-progress

# 5. Launch the dashboard to watch execution live
orbit web serve
```

---

## Shipping Work: `orbit run ship`

This is the **primary workflow** for getting tasks implemented by agents.

```bash
# Ship everything ready in the backlog (auto mode)
orbit run ship

# Ship specific tasks
orbit run ship <ID> <ID>

# Local mode (no PRs, just worktree + merge locally)
orbit run ship --mode local
```

**What `run ship` actually does** (the gated pipeline):

1. Discovers eligible tasks (backlog or explicitly passed)
2. For each task, reserves **file locks** on its declared `context_files`
3. If any lock conflicts with another active run → the run is rejected *before* agents start (no wasted work, no merge hell later)
4. Each approved task gets its own **git worktree** under `.orbit/state/worktrees/`
5. The task's assigned **Job** (a workflow pipeline) is executed:
   - Agent is spawned (via `backend: cli` by default)
   - Agent receives the full task context via MCP tools
   - Agent edits code inside its private worktree
   - On success, the changes are collected
6. In `--mode pr` (the default unless the workspace is set to local): a PR is opened against the base branch with the task ID in the title/body
7. In `--mode local`: changes are merged into your current branch (use with caution)

**Inspect what happened:**
```bash
orbit run history --limit 20
orbit run show <run-id>
orbit run events <run-id>
orbit run logs <run-id>
orbit run trace <run-id>
```

---

## The Web Dashboard

```bash
orbit web serve
```

Opens a local web UI (default port 7878) showing:

- Live task backlog with status
- Per-crew and per-model scorecards (also `orbit agents scorecard`)
- Real-time audit log as agents work
- Active locks and run history

This is the best way to monitor parallel agent fleets.

---

## Operational Friction

**Frictions** capture things that hurt when using Orbit:

```bash
orbit friction add --title "MCP tool discovery is slow on first run" --tag mcp,performance
orbit friction resolve <friction-id>
orbit friction stats
```

These surfaces exist so that recurring pain becomes visible data instead of Slack messages that disappear.

---

## Sandboxing & Parallel Execution

- Agents run in isolated git worktrees; on Linux, executors can also run under a Bubblewrap sandbox. `orbit doctor providers` shows each executor's configured sandbox and its readiness.
- File locks (`orbit task locks`) are the real safety net for parallel `run ship` — they fail fast on overlap instead of producing merge conflicts later.

---

## Command Groups

`orbit --help` groups the commands by what you do with them:

| Group | Commands |
|---|---|
| Setup | `init`, `workspace`, `config`, `host`, `plugin`, `migrate`, `update` |
| Work | `task`, `friction`, `search` |
| Operate | `run`, `job`, `script`, `notice`, `tool`, `gc` |
| Observe | `attention`, `audit`, `log`, `doctor` |
| Analytics | `agents`, `codebase` |
| Scheduler | `clock`, `routine`, `auto-task`, `automation` |
| Services | `mcp`, `web` |
| Advanced | `application`, `decision`, `evolution`, `experiment`, `lease`, `resident`, `visual` |

This layout starts with Orbit 0.46.0, which also moves two commands: `orbit crew ladder` is now `orbit agents ladder`, and `orbit browser-kit {status,install,verify,remove}` is now `orbit config browser-kit {status,install,verify,remove}`. The old paths still work for now, as hidden aliases that print a warning. `orbit sweep` is hidden from help and keeps working. On an older release, use the old paths.

Run `orbit <command> --help` for any command's options.

---

## Where State Lives

```
<repo>/.orbit/                   # workspace-local, gitignored (safe to delete → clean slate)
├── config.yaml                  # workspace identity (workspace_id)
├── config.toml                  # local config overrides
├── auto_tasks/                  # auto-task definitions
├── routines/                    # routine definitions
├── frictions/                   # friction tag taxonomy (tags.yaml)
├── resources/                   # workspace-local activities, executors, jobs, policies
└── state/
    ├── audit/
    ├── job-runs/                # per-run metadata + step traces
    ├── logs/                    # captured agent stdout/stderr
    └── worktrees/               # live git worktrees for agent runs

~/.orbit/                        # global (machine-level, survives repo moves)
├── orbit.db                     # audit, runs, routines, frictions
├── tasks/workspaces/<workspace-id>/<task-id>/   # canonical task bundles
├── skills/                      # SKILL.md files (routable via MCP)
└── config.toml                  # global settings
```

Deleting a workspace's `.orbit/` does not delete its task bundles or the audit database in `~/.orbit`. See the [scoping reference](https://orbit-cli.com/reference/scoping/#where-state-lives) for the full rules.

---

## Common Command Cheat Sheet

```bash
# Daily
orbit task list --status backlog,in-progress,review
orbit task show <ID>
orbit run history --limit 20
orbit web serve

# Search
orbit search "the thing about rate limiting"

# Audit & debugging
orbit audit list --since 1h --limit 50
orbit run show <run-id> --json
orbit run trace <run-id>

# Maintenance
orbit doctor
orbit skill doctor
orbit config browser-kit status
orbit agents ladder
```

Full reference: `orbit <subcommand> --help` for every command, and the [CLI reference](https://orbit-cli.com/reference/cli/).

---

## Getting Help Inside Your Agent

Once `orbit workspace init --mcp` has been run, your agents have access to the full `orbit.*` tool surface. Just ask in natural language:

> "Use orbit to find past tasks about token validation and create a task for adding logging."

The `orbit` skill routes the request to the correct `orbit.*` tool.

---

## Current Status

Orbit is under active development and pre-1.0: breaking changes ship in minor releases. See the [releases page](https://github.com/constellation-works/orbit/releases) for what changed and the [documentation](https://orbit-cli.com) for guides, concepts and the full CLI reference.

---

*This wiki page is the recommended starting point for human users. The README in the repo is intentionally short; the full guides and reference live at [orbit-cli.com](https://orbit-cli.com).*
