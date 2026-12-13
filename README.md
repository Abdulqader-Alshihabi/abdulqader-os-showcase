<div align="center">

<img src="assets/home-galaxy.png" alt="Abdulqader OS home screen: a procedural Three.js galaxy of registered projects" width="100%"/>

# Abdulqader OS

### A Local-First, Approval-First Personal AI Organization for Windows 11

**Offline SQLite Core &middot; Revision-Bound Approvals &middot; Sandboxed Verification &middot; Evidence Over Claims**

<p>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2011-0b1020?style=for-the-badge&logo=windows11&logoColor=white"/>
  <img alt="Electron" src="https://img.shields.io/badge/Electron-45.4-1b1f3b?style=for-the-badge&logo=electron&logoColor=9feaf9"/>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-6.0_strict-1b1f3b?style=for-the-badge&logo=typescript&logoColor=3178c6"/>
  <img alt="React" src="https://img.shields.io/badge/React-19.3-1b1f3b?style=for-the-badge&logo=react&logoColor=61dafb"/>
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-25_tables-1b1f3b?style=for-the-badge&logo=sqlite&logoColor=8fd3ff"/>
  <img alt="Three.js" src="https://img.shields.io/badge/Three.js-0.187_galaxy-1b1f3b?style=for-the-badge&logo=threedotjs&logoColor=white"/>
</p>

<p>
  <img alt="Version" src="https://img.shields.io/badge/version-0.8.9-8b5cf6?style=flat-square"/>
  <img alt="Unit tests" src="https://img.shields.io/badge/unit%20tests-431%20passing-22c55e?style=flat-square"/>
  <img alt="Desktop tests" src="https://img.shields.io/badge/desktop%20E2E-17%20passing-22c55e?style=flat-square"/>
  <img alt="Audit" src="https://img.shields.io/badge/independent%20audit-152%20scenarios-38bdf8?style=flat-square"/>
  <img alt="Critical defects" src="https://img.shields.io/badge/P0%20defects-0-22c55e?style=flat-square"/>
  <img alt="Languages" src="https://img.shields.io/badge/UI-English%20%7C%20Arabic%20(RTL)-f59e0b?style=flat-square"/>
  <img alt="Source" src="https://img.shields.io/badge/source-private-64748b?style=flat-square"/>
</p>

[The Idea](#the-idea) &nbsp;|&nbsp; [Problems Solved](#four-desktop-ai-problems-solved) &nbsp;|&nbsp; [Capabilities](#platform-capabilities) &nbsp;|&nbsp; [Screens](#interface-walkthrough) &nbsp;|&nbsp; [Architecture](#layered-architecture-and-runtime-pipeline) &nbsp;|&nbsp; [AI Hub](#universal-ai-hub-and-mcp-guardrails) &nbsp;|&nbsp; [Security & Audit](#security-model-and-independent-deep-audit) &nbsp;|&nbsp; [Performance](#measured-windows-performance) &nbsp;|&nbsp; [Roadmap](#roadmap)

</div>

---

## The Idea

Most AI tools are stateless chat boxes: you paste context in, copy unverified snippets out, and every new session starts from zero with no cryptographic boundary around what left your machine.

**Abdulqader OS takes an organizational operating-layer approach.** It indexes your local repositories, retains durable engineering decisions, orchestrates multi-agent goals, and coordinates local CLIs, cloud APIs, local models, and read-only MCP tools from one workspace. You remain the sovereign owner: **nothing leaves the machine, touches a file, or consumes provider quota until you explicitly approve that exact destination and file-hash scope.**

> [!IMPORTANT]
> **Foundational Principle:** AI output is always treated as an untrusted *proposal*, never a *fact*. The runtime verifies changes inside an isolated sandbox against independent deterministic tests, and reports clearly separate verified facts from unverified model reasoning.

| Pillar | Architectural Guarantee |
| :--- | :--- |
| **Local-First Workspace** | Projects, memory, project knowledge indexing, Mission Control, tasks, and local reports operate offline with zero account and zero API key inside a local WAL SQLite database (`25` tables). |
| **Approval-First Governance** | Every dispatch previews destination, billing class, context items, and selected files. Approvals lock onto an exact plan revision, provider configuration revision, and source file SHA hashes. |
| **Evidence Over Claims** | "Completed" requires passing deterministic evidence. Code changes execute in disposable staged copies, patches replay into a fresh stage, and Windows MXC tests verify before manual export. |

---

## Four Desktop AI Problems Solved

<div align="center">
  <img src="assets/diagrams/diagram-1-problems-solved.png" alt="Four Desktop AI Engineering Problems Solved: Egress Governance, Staged Mutation, Crash Safety and Layer Isolation" width="100%"/>
</div>

---

## Platform Capabilities

| Capability | Architectural Implementation |
| :--- | :--- |
| **Project Galaxy** | Registered folders rendered as a living procedural `Three.js 0.187` spiral galaxy reflecting real active goals and provider status, paired with a deterministic static Canvas fallback respecting reduced motion. |
| **Durable Goals** | Declarative workflows (*Audit project*, *Build feature / fix bug*, *Research & plan*, *Project health check*) compile into dependency-ordered checkpoints (`4-12` step budget), optional Investigator/Architect/AI Reviewer handoffs, and crash-resilient resume. |
| **Mission Control** | Deterministic operational brief showing active runs, blocked goals waiting on owner review, and evidence-backed recommendations assembled locally in milliseconds with zero AI calls. |
| **Agent Studio** | Versioned, project-bound agents with explicit tool and provider compatibility checks. Includes `18` built-in specialist templates that start strictly **disabled** until explicitly reviewed and activated per project. |
| **Memory & Knowledge** | Per-project memory notes, draft-first engineering decisions, and local English + Arabic knowledge search with hash-verified source navigation; untrusted repository text can never promote itself to trusted memory. |
| **Universal AI Hub** | Unified discovery, health probing, and workflow routing across `10` provider integrations spanning sandboxed local CLIs, HTTPS cloud APIs, loopback `Ollama`, and schema-pinned read-only `MCP` servers. |
| **Verified Coding** | Coding agents modify an isolated copy only; the app captures the real `diff`, rejects deleted or altered verification specs, replays the patch into a clean stage, and runs fixed profiles in network-disabled Windows MXC before offering patch export. |
| **Local Data Skills** | Embedded Python / `pandas` workflows (group, aggregate, profile, classify, regress) featuring Unicode-safe CSV parsing and strict numeric column validation. |
| **Keyboard-Native UX** | `Ctrl+K` global command palette and workspace search; `Ctrl+N` instant quick capture for notes, ideas, and tasks. |
| **Bilingual (EN / AR)** | Native full English and Arabic right-to-left interface with proper bidirectional text alignment across workspace views and knowledge indices. |

---

## Interface Walkthrough

<table>
<tr>
<td width="50%"><img src="assets/mission-control.png" alt="Mission Control view"/><br/><sub><b>Mission Control.</b> Local deterministic status and evidence-backed recommendations assembled in ~11 ms with zero AI requests.</sub></td>
<td width="50%"><img src="assets/approval.png" alt="Revision-bound approval review screen"/><br/><sub><b>Review &amp; Approve.</b> Destination endpoint, billing class, saved context, and approved file scopes are inspectable before dispatch.</sub></td>
</tr>
<tr>
<td width="50%"><img src="assets/agent-studio.png" alt="Agent Studio with 18 disabled-by-default specialists"/><br/><sub><b>Agent Studio.</b> Library of 18 domain specialists arriving disabled by default and scoped strictly to a single registered project.</sub></td>
<td width="50%"><img src="assets/ai-hub.png" alt="Universal AI Hub provider configuration and routing"/><br/><sub><b>Universal AI Hub.</b> CLI runtimes, cloud APIs, loopback Ollama, compatible endpoints, and MCP configured with per-workflow routing.</sub></td>
</tr>
<tr>
<td colspan="2"><img src="assets/home-arabic.png" alt="Native Arabic RTL home workspace with procedural Three.js galaxy"/><br/><sub><b>Native Arabic (RTL).</b> First-class right-to-left workspace mirroring without layout glitches.</sub></td>
</tr>
</table>

<sub>All screenshots show synthetic workspace profiles and a local counting mock provider (`127.0.0.1`). Zero real repositories or secrets appear in public artifacts.</sub>

---

## Layered Architecture and Runtime Pipeline

An automated architectural boundary checker (`npm run check:architecture`) scans all **`139` TypeScript modules** on every build to enforce unidirectional imports and reject circular dependencies. Core orchestration (`src/core`) imports zero Electron, SQLite, or individual provider modules directly, interacting strictly through typed ports implemented by `src/integrations` and `src/data/sqlite`.

<div align="center">
  <img src="assets/diagrams/diagram-2-layered-architecture.png" alt="Strict 6-Layer Architecture: Renderer, Preload, Electron Main, Core Orchestration, Integrations and SQLite" width="100%"/>
</div>

### How a Goal Moves From Plan to Verified Patch

<div align="center">
  <img src="assets/diagrams/diagram-3-goal-sandbox-pipeline.png" alt="5-Stage Goal Runtime Pipeline: Local Planning, Revision-Bound Approval, Staged Coding, Sandbox Verification and Evidence Report" width="100%"/>
</div>

| Architectural Layer | Module Scope & Ownership |
| :--- | :--- |
| **`src/renderer`** | React `19.3` screens, `Tailwind 4.3` visual tokens, bilingual English/Arabic RTL layout, and procedural `Three.js 0.187` project galaxy with static Canvas fallback. |
| **`src/preload`** | Context-isolated, sandboxed desktop bridge exposing one named IPC method per explicit capability. |
| **`src/main`** | Electron `45.4` lifecycle, custom asset protocol with restrictive CSP, origin + `Zod 4.6` payload validation, native folder dialogs, and OS DPAPI (`safeStorage`) credential vault. |
| **`src/core`** | Pure orchestration for `goals`, `tasks`, `projects`, `agents`, `mission`, `providers`, and the internal **`org`** organizational control plane (role hierarchy, owner-approved dispatch, attempt reservations, hash-chained audit). |
| **`src/integrations`** | Adapter implementations for `10` provider runtimes, dynamic Windows binary/Appx discovery, bounded staging operations, Windows MXC verifier runner (`60s` cap), and local Python data scripts. |
| **`src/data/sqlite`** | Single-writer WAL SQLite persistence (`25` tables, schema v9), crash-safe transactional migrations, FTS/knowledge caches, and redacted diagnostic logs. |

---

## Universal AI Hub and MCP Guardrails

<div align="center">
  <img src="assets/diagrams/diagram-4-universal-ai-hub.png" alt="Universal AI Hub: Sandboxed Local CLIs, Cloud APIs, Loopback Ollama, Routing Modes and Read-Only MCP" width="100%"/>
</div>

| Routing Mode / Integration | Boundary & Execution Policy |
| :--- | :--- |
| **Codex CLI** | Resolves `NEBULA_CODEX_PATH`, `PATH`, standalone `%LOCALAPPDATA%` installer, or verified Store-signed Appx package; runs inside Windows MXC with network access disabled. |
| **Claude Code & Antigravity CLI** | Claude executes in restricted CLI mode with tools/hooks disabled; Antigravity (`agy.exe`) isolates each run in a disposable home with explicit deny rules for files, shell, web, and MCP. |
| **Cloud & Loopback APIs** | `OpenAI` (Responses), `Gemini` (`generateContent`), `DeepSeek` (Chat Completions), `OpenAI-Compatible` (explicit HTTPS or loopback, redirects blocked), and `Ollama` (loopback only, cloud-tagged models excluded). |
| **MCP Client** | Connects manually over Streamable HTTP; rechecks the server's `readOnlyHint` annotation and approved JSON schema fingerprint before validating arguments on every single call. |
| **Auto / Budget / Multi-AI** | `Auto` ranks by workflow capability, readiness, quota, and priority; `Budget` restricts to local models; `Multi-AI` sends identical approved context to two providers for side-by-side consensus highlighting. |

---

## Security Model and Independent Deep Audit

Abdulqader OS was tested through an **independent deep product audit** conducted by separate auditing sessions using disposable profiles, synthetic projects, and a local counting mock provider (**zero live AI requests**). Following three remediation fixes (credential withholding edge cases, non-ASCII CSV input, and text-column aggregation), every critical path was **re-verified across two independent rounds**.

<div align="center">
  <img src="assets/diagrams/diagram-5-audit-performance-seams.png" alt="Deep Audit Proof, Measured Windows Benchmarks and Clean Extensibility Seams" width="100%"/>
</div>

### Adversarial Scenarios Verified Under Attack

| Adversarial / Fault Scenario | Observed System Behavior |
| :--- | :--- |
| **Five simultaneous approvals of the same goal** | Executed strictly **one** provider dispatch (`4` idempotently ignored). |
| **Forged revision, out-of-scope path, or missing consent** | Rejected before transport boundary; **`0`** provider calls sent. |
| **Approved file edited on disk between plan and send** | Source SHA hash check detected drift immediately and refused dispatch. |
| **Provider endpoint or settings changed after approval** | Configuration revision mismatch blocked execution cleanly. |
| **Abrupt process termination mid-request + restart** | Attempt marked as *unknown outcome* awaiting explicit user review; zero silent retries. |
| **SQLite migration killed across 8 fault points** | WAL transaction rolled back cleanly; valid database preserved with zero data loss. |
| **Corrupt, newer-schema, or non-database profile file** | Detected and refused safely without overwriting existing data. |
| **Prompt injection planted inside project `README.md`** | Treated strictly as untrusted data, labeled unverified, never promoted to memory. |
| **API credential storage & log inspection** | Stored strictly as OS DPAPI-encrypted blob outside SQLite; regex-redacted in logs. |
| **Release packaging hygiene (`npm run check:private`)** | Scans Git index and built ASAR payload to reject private instructions or secret files. |

---

## Measured Windows Performance

Measured on a mid-range Windows laptop (`Intel Core i5-13420H`, `16 GB RAM`, populated SQLite profile):

| Operation | Measured Latency / Footprint |
| :--- | :--- |
| **Cold start to interactive UI** | `~3.1 s` |
| **Warm start** | `~1.3 s` |
| **Screen-to-screen navigation** | `~130 ms` |
| **Memory search across 1,500 notes** | `< 1 ms` |
| **Schema migration on populated profile** | `~60 ms` |
| **Idle RAM after heavy navigation** | `~217 MB` |

---

## Roadmap

### Shipped (`v0.8.9`)
- Local-first SQLite workspace (`25` tables), procedural `Three.js` project galaxy, and English / Arabic RTL interface
- Durable Goal runtime (`5` verifier profiles in network-disabled Windows MXC, crash recovery, evidence-separated reports)
- Universal AI Hub (`10` adapters across local CLIs, cloud APIs, loopback Ollama, and schema-pinned read-only MCP) + DPAPI credential vault
- Agent Studio with versioned project-bound definitions and `18` disabled-by-default specialists
- Internal organizational control plane (`src/core/org`): role assignments, owner-approved dispatches, per-attempt reservations, and hash-chained audit logs with SQLite anti-rewrite triggers
- Independent `152`-scenario deep audit + `431` unit tests + `17` Playwright desktop E2E tests (`0` P0 defects)

### Next & Longer-Term Horizon
- **Reliability & UX Polish:** Clear rate-limit vs. quota error classification, smarter data-task retry budgets, and one-click verified workspace backup/restore
- **Executive Organization UI:** Owner console surfacing `src/core/org` orchestration, persistent local scheduling, and dedicated domain suites (*Research & Intelligence*, *Executive Secretary*, *Data Science*)
- **Islamic Investment Research Lab:** Sharia-screened, simulation-only virtual portfolios with deterministic accounting and daily P&L (strictly simulation by default)
- **24/7 Local Workstation Runtime:** Continuous local-model benchmarking on dedicated desktop GPU hardware

---

<div align="center">

### Showcase Scope & Contact

This public repository is an **architectural and engineering showcase**. The full desktop source code (`abdulqader-os`) remains private.

[GitHub Profile](https://github.com/Abdulqader-Alshihabi) &nbsp;|&nbsp; [Interactive 3D Portfolio](https://abdulqader-alshihabi.github.io/) &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/abdulqader-alshihabi-859b19260/)

<sub>&copy; 2026 Abdulqader Alshihabi. All rights reserved. Every screenshot renders synthetic workspace fixtures and a local mock provider.</sub>

</div>
