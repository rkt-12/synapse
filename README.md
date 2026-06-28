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

