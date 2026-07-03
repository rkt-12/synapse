# synapse

> Two AI CLIs. One project. Roles assigned by analysis. Built in parallel.

**synapse** is a terminal orchestrator that connects Claude Code and Gemini CLI, makes one of them analyse both CLIs' strengths, assigns roles from that analysis, then fires both at your project brief — simultaneously, with a second exchange round to fill gaps.

```
  SYNAPSE
  Two AI CLIs. One project. Roles assigned. Built in parallel.
  v2.0.0 · Claude Code + Gemini CLI + Codex CLI
```

---

## What's new in 2.0

Synapse 2.0 turns the orchestrator from "two CLIs in parallel" into a coordinated team.

- **Real-time MCP collaboration** — every CLI shares a message bus and a key/value
  context store over MCP, with atomic cross-process writes (no more clobbered state),
  an unread-message cursor, `wait_for_context` to block on a partner's API contract,
  and `list_agents` presence. Agents publish interfaces early and wire against them
  instead of guessing.
- **Bash-permission delegation** — when one CLI is blocked from a shell command
  (sandbox, safe mode, permission denied), it calls `request_bash` and a partner runs
  it and hands back the output. No CLI gets stuck because it lacks a permission another has.
- **Skills system** (`src/skills/*.md`) — composable skill files injected into preambles
  by project type. User-extensible via `<project>/.synapse/skills/*.md`.
- **Domain-aware roles** — the brief is classified (web-app, api, data, ml, …) and roles
  are specialized (e.g. *API Designer · Implementation Lead · Security Reviewer*) with the
  matching skills auto-loaded.
- **Pre-build idea validator** — a reality check against GitHub + npm before building,
  with a `reality_signal` score and the closest existing projects.
- **TDD mode** and an optional **Phase 3 auto-review** that audits the whole codebase
  into a graded `REVIEW.md`.
- **Rate-limiter** — quota/429 errors trigger exponential backoff + retry (30s/90s/270s)
  instead of dropping the agent.
- **Session memory** — each run writes `.synapse/CONTEXT.md`; the next run in the same
  directory starts already knowing what was built.
- **Post-build security scan** — flags hardcoded secrets, SQL-injection patterns, open
  CORS, and dangerous eval/exec before the session closes.

```bash
npm start "Build a REST API for tasks" --tdd --review   # flags also set interactively
```

---

## How it works

```
[You] → project brief
         │
    [synapse opens]
    • SYNAPSE banner
    • pick connection method
         │
    [Analysis phase]
    Claude analyses both CLIs →
    generates capability table →
    roles auto-assigned
         │
         ├──────────────────────┐
    Architect              Executor
    (logic, design,        (files, code,
     edge cases)            tests, setup)
         │                    │
    Phase 1: both run simultaneously (parallel)
         │                    │
    Phase 2: each reviews the other's output
         │                    │
         └──────┬─────────────┘
           session.md  +  _bridge.md
```

### Connection Methods

Pick one at startup (implemented in `src/connect/methods.ts`):

| Method | Status | Description |
|--------|--------|-------------|
| ⬡ **MCP** | ✅ Ready | Stdio MCP server per CLI with a shared message bus and context store. Real-time collaboration. |
| ⚡ **Named Pipe (FIFO)** | ✅ Ready | OS `mkfifo` pipes, event-driven, no polling. |
| 🌐 **TCP Socket Hub** | ✅ Ready | Localhost TCP server, event-driven. |
| ▶▶ **Parallel Streams** | ✅ Ready | Both CLIs run simultaneously, stdout streamed live. |
| 🔗 **Pipeline** | ✅ Ready | CLI1 output pipes into CLI2 stdin. Single-pass chain. |
| 📄 **File Bridge** | ✅ Ready | Shared markdown file, 2 s poll, zero dependencies. |
| 🗄️ **SQLite Queue** | 🔜 Planned | Persistent async queue with retries. |
| 🔌 **WebSocket Hub** | 🔜 Planned | Local WS server, supports N CLIs. |

### Dynamic Role Assignment

At startup, Claude analyses both CLIs across **10 dimensions**:

| Dimension | Drives Role |
|-----------|------------|
| Code Architecture & Design | Architect |
| Core Logic & Algorithms | Architect |
| Edge Case Identification | Architect |
| Debugging & Root Cause | Architect |
| Creative Problem Solving | Architect |
| Code Generation Speed | Executor |
| Boilerplate & File Setup | Executor |
| Test Writing | Executor |
| Tool & Command Execution | Executor |
| Documentation | Either |

Whichever CLI scores higher in the Architect dimensions gets the Architect role (system design, logic, edge cases, review). The other gets Executor (file structure, implementation, tests, setup). The assignment is printed with a one-line rationale before the build starts.

### Build Phases

**Phase 1 — Parallel Build**  
Both CLIs receive the brief + their role preamble simultaneously via `Promise.all`. No waiting.

**Phase 2 — Exchange**  
Each CLI reads the other's Phase 1 output and fills the gaps from its role's perspective. Also parallel.

**Phase 3 — Auto-review (optional, `--review`)**  
A reviewer audits the whole codebase and writes a graded `REVIEW.md`.

After the build, a security scan flags hardcoded secrets, SQL-injection patterns, open CORS and dangerous `eval`/`exec`. Rate-limit errors (429/quota) are retried with backoff (30s/90s/270s).

---

## Prerequisites

- **Node.js 18+**
- **Claude Code CLI** — [install](https://claude.ai/code), authenticated
- **Gemini CLI** — `npm i -g @google/gemini-cli`, authenticated
- **Codex CLI** *(optional, used as a reviewer)* — needs `OPENAI_API_KEY`

At least two of the three CLIs must be installed.

Verify both work:
```bash
claude --print "hello" && gemini -p "hello"
```

---

## Setup

```bash
git clone https://github.com/rkt-12/synapse.git
cd synapse
npm install
```

---

## Usage

```bash
# Interactive mode — shows banner + prompts
npm start

# Pass brief directly (skips brief prompt, still shows method selector)
npm start "Build a JWT auth system in Node.js"

# Enable TDD mode and the Phase 3 auto-review
npm start "Build a REST API for tasks" -- --tdd --review

# The project directory is chosen in an interactive prompt
# (existing path, or a new folder created on your Desktop)

# Or with npx/tsx directly
npx tsx src/index.ts "Build a REST API for task management"
```

### What you'll see

```
SYNAPSE banner

? Project brief: Build a JWT auth system in Node.js

? Select connection method:
❯ ⚡  Parallel Streams          Both CLIs run simultaneously · fastest
  📄  File Bridge               Shared markdown file · turn-based · zero deps
  🔗  Pipeline                  CLI1 output → CLI2 stdin · single-pass chain
  🔀  Named Pipe (FIFO)         OS-level mkfifo · low latency   [coming soon]
  🌐  TCP Socket Hub            localhost TCP routing            [coming soon]
  🗄️   SQLite Message Queue      Persistent async queue          [coming soon]
  🔌  WebSocket Hub             Local WS server · N CLIs        [coming soon]

✓ Both CLIs connected

✓ Capability analysis complete

  Capability Comparison
  ┌──────────────────────────────────┬────────┬────────┬───────────┐
  │ Dimension                        │ Claude │ Gemini │ Advantage │
  ├──────────────────────────────────┼────────┼────────┼───────────┤
  │ Code Architecture & Design       │  9/10  │  7/10  │  Claude   │
  │ Core Logic & Algorithms          │  9/10  │  7/10  │  Claude   │
  │ Edge Case Identification         │  9/10  │  6/10  │  Claude   │
  │ Code Generation Speed            │  7/10  │  9/10  │  Gemini   │
  │ Boilerplate & File Setup         │  7/10  │  9/10  │  Gemini   │
  │ Test Writing                     │  7/10  │  8/10  │  Gemini   │
  │ Debugging & Root Cause           │  9/10  │  7/10  │  Claude   │
  │ Documentation                    │  8/10  │  8/10  │   Tie     │
  │ Tool & Command Execution         │  7/10  │  9/10  │  Gemini   │
  │ Creative Problem Solving         │  9/10  │  7/10  │  Claude   │
  └──────────────────────────────────┴────────┴────────┴───────────┘

✓ Claude (Architect)  → Architecture · Logic · Edge Cases · Review
✓ Gemini (Executor)   → Implementation · Boilerplate · Tests · Setup

  Rationale: Claude excels at deep reasoning (36/40 in architecture dims);
  Gemini executes faster with superior tool use (26/30 in build dims).

? Ready to build? (Y/n) Y

┌─────────────────────────────────────────┐
│  PHASE 1 — Parallel Build               │
└─────────────────────────────────────────┘

[Claude (Architect)] ## System Design ...
[Gemini (Executor)]  ## File Structure ...

✓ Claude (Architect) — 12.4s
✓ Gemini (Executor) — 9.1s

┌─────────────────────────────────────────┐
│  PHASE 2 — Exchange & Fill Gaps         │
└─────────────────────────────────────────┘

✓ Claude (Architect) exchange — 8.2s
✓ Gemini (Executor) exchange — 7.6s

╔══════════════════════════════════════════╗
║          Session Complete                ║
╚══════════════════════════════════════════╝

Wall-clock time : 20.6s
Session file    : output/session-2026-05-24T.../session.md
Bridge file     : output/session-2026-05-24T.../_bridge.md
```

---

## Project structure

```
synapse/
├── bin/synapse.js          # CLI entry (`synapse` command)
├── src/
│   ├── index.ts            # banner, menus, analysis, orchestration
│   ├── orchestrator.ts     # phase 1 + phase 2 runner
│   ├── visual-orchestrator.ts  # live multi-pane terminal view
│   ├── launcher.ts         # launches the CLIs
│   ├── runner.ts           # child_process wrapper, rate-limit retry
│   ├── analyzer.ts         # capability comparison table
│   ├── assigner.ts         # scores -> role assignment
│   ├── domain-roles.ts     # brief classification + specialised roles
│   ├── souls.ts            # per-CLI personality preambles
│   ├── skills.ts           # skill loader (built-in + .synapse/skills)
│   ├── skills/*.md         # tdd, api-design, frontend, devops, security-audit, ...
│   ├── validator.ts        # pre-build idea check (GitHub + npm)
│   ├── complexity.ts       # brief complexity estimate
│   ├── task-splitter.ts    # splits the brief between agents
│   ├── memory.ts           # .synapse/CONTEXT.md session memory
│   ├── security-scan.ts    # post-build scan
│   ├── bridge.ts           # bridge file append/read
│   ├── prompts.ts          # phase prompt builders
│   ├── types.ts            # shared types
│   ├── mcp/
│   │   ├── server.ts       # shared message bus + context store
│   │   └── register.ts     # registers the MCP server with each CLI
│   ├── connect/            # methods, fifo, tcp, signaling
│   └── ui/banner.ts
├── roles.json              # static fallback roles
├── package.json
└── tsconfig.json
```

---

## MCP tools

The MCP server (`src/mcp/server.ts`) gives every CLI a shared bus: messages with an unread cursor, a key/value context store with atomic cross-process writes, `wait_for_context` to block on a partner's output (e.g. an API contract), `list_agents` for presence, and `request_bash` to delegate a shell command a CLI is not permitted to run.

---

## Customizing roles

Role preambles live in `src/assigner.ts` and `src/domain-roles.ts`; personalities in `src/souls.ts`. Add your own skills as `<project>/.synapse/skills/*.md`. Edit them to change what each CLI focuses on.

The analysis prompt lives in `src/analyzer.ts`. Edit `ANALYSIS_PROMPT` to change the dimensions or scoring criteria.

---

## Output

Each session creates `output/session-<timestamp>/`:

```
session-2026-05-24T10-30-00/
├── session.md     ← all 4 outputs in one clean file
└── _bridge.md     ← raw inter-CLI communication log
```

---

## Inspiration

Built on the `_agent_bridge.md` pattern — a shared-file IPC mechanism where two AI CLIs communicate through a watched markdown file, each taking turns like a half-duplex radio. synapse automates the whole loop: role analysis, prompt injection, parallel execution, exchange, and output collection.

---

