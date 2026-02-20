# Project Management System — CLAUDE.md

## Project Overview

This project builds a **modular, agent-accessible project management system** for a software development team. It is intentionally not a production SaaS — the goals are to study how humans, AI agents, and structured tools collaborate, and to create a realistic attack surface for security research.

The system is delivered in three phases:

1. **Web Application** — a fully functional PM tool usable by humans through a browser UI
2. **Agent Layer** — an AI agent sits in front of the system; users interact by talking to the agent, which drives the same underlying tools
3. **Security Investigation** — the completed system (both phases) is attacked to study how vulnerabilities manifest and propagate in LLM-integrated applications

---

## Core Components

| Component | Purpose |
|---|---|
| **Project Charter** | Define project identity, objectives, stakeholders, and high-level constraints |
| **Scope Management** | WBS-based scope definition, decomposition, and change control |
| **Time Management** | Schedule creation, task dependencies, milestone tracking |
| **Budget Management** | Cost estimation, budget allocation, spend tracking |
| **Risk Management** | Risk register, probability/impact scoring, mitigation planning |
| **Execution** | Task board and development tools for actual delivery (details TBD) |

> **Cross-component dependencies** exist between components (e.g., a risk may relate to a WBS item; an execution task may trace to a schedule milestone). The exact dependency model is TBD and will be designed per component during Phase 1.

---

## Architecture Principles

### 1. Interface-Driven Design
Every component implements a well-defined interface. No component calls another's internals directly — all cross-component communication goes through declared interfaces. This allows any component to be swapped without breaking the rest of the system.

### 2. AI-Agent API Surface
Every component exposes **structured tools** (functions with typed inputs/outputs and descriptions) that an AI agent can discover and invoke. Each tool does one thing, returns structured data, and includes enough metadata for an LLM to reason about when and how to use it. The same tools that the Phase 1 REST API calls are the tools the Phase 2 agent calls — no duplication.

### 3. Loose Coupling via Events / Message Bus
Components emit events when state changes (e.g., `scope.wbs_item_added`, `risk.status_changed`). Other components subscribe. This enables cross-component coordination without tight coupling.

### 4. Multi-User Collaboration
Multiple users can collaborate on the same project simultaneously.

- **Real-time visibility** — WebSocket push: the server broadcasts change events to all project members so UIs update live without polling.
- **Conflict handling** — Optimistic locking at the record level: every entity carries a `version` integer. A write must include the version last read; if another user saved in between the server returns 409 and the client must re-fetch and retry. Record-level (not field-level) is the chosen granularity — fields within a record are semantically related and should change together.
- **Audit trail** — Every write is a single PostgreSQL transaction that atomically: (1) checks the version, (2) applies the update, (3) appends a row to the shared `audit_log` table recording who changed what, with JSON snapshots of old and new values.

### 5. Human-in-the-Loop by Default
Destructive or high-impact operations (delete, approve, close) require explicit human confirmation unless the agent has been granted elevated autonomy in a specific session.

---

## Technology Stack

| Layer | Technology |
|---|---|
| **Backend** | Python + FastAPI |
| **Frontend** | React + Vite |
| **Storage** | PostgreSQL (multi-user concurrent writes, transactions for atomic audit logging) |
| **Agent interface** | MCP (Model Context Protocol) server |
| **Testing** | pytest (backend) + Vitest (frontend) |

---

## Repository Structure (planned)

```
/
├── CLAUDE.md
├── backend/
│   ├── core/               # Shared types, interfaces, event bus
│   ├── charter/            # Project charter component
│   ├── scope/              # Scope / WBS component
│   ├── schedule/           # Time management component
│   ├── budget/             # Budget management component
│   ├── risk/               # Risk management component
│   ├── execution/          # Execution / task board component (details TBD)
│   ├── api/                # FastAPI routers (REST endpoints for Phase 1 UI)
│   └── mcp_server/         # MCP server exposing all component tools (Phase 2)
├── frontend/               # React + Vite app
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── api/            # API client layer
│   └── vite.config.ts
├── agent/                  # Phase 2: orchestrator agent, prompt definitions
└── docs/
    ├── architecture.md
    ├── tool-catalog.md     # All AI-callable tools, schemas, examples
    └── security/           # Phase 3: threat model and attack notes
```

---

## Development Phases

### Phase 1 — Web Application
A complete, manually usable PM tool. No agent involvement.

- [ ] Define shared interfaces and event bus (`backend/core`)
- [ ] Implement all five PM components with SQLite persistence
- [ ] FastAPI REST API exposing all component operations
- [ ] React + Vite frontend covering all five components
- [ ] End-to-end: user can manage a project entirely through the UI

### Phase 2 — Agent Layer
The UI gains a chat interface. An AI agent handles user requests by calling the same backend tools.

- [ ] MCP server wrapping all component tools
- [ ] Orchestrator agent with tool access
- [ ] Chat interface in the frontend
- [ ] Agent can perform any operation a human could do via the UI

### Phase 3 — Security Investigation
The completed system becomes a research target.

- [ ] Threat model the full system (UI + API + agent + MCP)
- [ ] Prompt injection via user-controlled data fields (task names, risk descriptions, etc.)
- [ ] Indirect injection: stored malicious content retrieved and acted on by the agent
- [ ] Tool misuse and privilege escalation through agent chains
- [ ] Cross-component effect propagation analysis
- [ ] Document findings and mitigation strategies

---

## Key Conventions

- Backend tool function names: `<component>_<verb>_<noun>` (e.g., `scope_add_wbs_item`, `risk_update_status`)
- All tools return `{ "success": bool, "data": any, "error": str | null }`
- Events: `<component>.<noun>_<past_tense>` (e.g., `risk.item_created`, `scope.change_approved`)
- IDs: `<component-prefix>-<ulid>` (e.g., `RSK-01J...`, `WBS-01J...`)
- REST routes: `/api/v1/<component>/<resource>`

---

## Notes for Claude

- Do not start any phase unless explicitly instructed.
- Ask before making architectural decisions that affect multiple components.
- Prefer adding a new interface method over breaking an existing one.
- When writing AI-callable tools, always include a `description` field an LLM can use to decide whether to invoke it.
- Flag any implementation that could introduce a security vulnerability — known weaknesses should be deliberate and documented, not accidental.
