<div align="center">

<img src="assets/home-galaxy.png" alt="Abdulqader OS home screen: a live galaxy of registered projects" width="100%"/>

# Abdulqader OS

### A personal AI organization that lives on your desktop and answers to you.

**Local-first · Approval-first · Evidence over claims**

<p>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2011-0b1020?style=for-the-badge&logo=windows11&logoColor=white"/>
  <img alt="Electron" src="https://img.shields.io/badge/Electron-desktop-1b1f3b?style=for-the-badge&logo=electron&logoColor=9feaf9"/>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-1b1f3b?style=for-the-badge&logo=typescript&logoColor=3178c6"/>
  <img alt="React" src="https://img.shields.io/badge/React-UI-1b1f3b?style=for-the-badge&logo=react&logoColor=61dafb"/>
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-local%20data-1b1f3b?style=for-the-badge&logo=sqlite&logoColor=8fd3ff"/>
  <img alt="Three.js" src="https://img.shields.io/badge/Three.js-galaxy-1b1f3b?style=for-the-badge&logo=threedotjs&logoColor=white"/>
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

[The idea](#-the-idea) · [Features](#-what-it-does) · [Screens](#-a-look-inside) · [Architecture](#-architecture) · [Security](#-security-model) · [Verification](#-verified-not-promised) · [Roadmap](#-roadmap)

</div>

---

## ✦ The idea

Most AI tools are a chat box. You paste context in, copy answers out, and every session starts from zero.

**Abdulqader OS takes a different approach.** It's a desktop operating layer for one person's work. It knows your projects, remembers your decisions, and coordinates AI agents like a small, disciplined organization. You stay the owner: **nothing reaches an AI provider, touches a file or spends a request unless you approved that exact scope.**

> **The principle:** AI output is a *proposal*, never a *fact*. The app verifies results against evidence it gathers itself, and it shows you which is which.

<table>
<tr>
<td width="33%" valign="top">

### 🏠 Local-first
Projects, memory, search, audits, tasks and reports all work **offline**, with no account and no API key. Your workspace is a local SQLite database you own.

</td>
<td width="33%" valign="top">

### 🛡️ Approval-first
Every AI dispatch shows its destination, its files and its context before anything is sent. Approvals are bound to a **revision and file hashes**, so a changed plan needs a new approval.

</td>
<td width="33%" valign="top">

### 🔬 Evidence over claims
"Completed" means verified. File hashes are rechecked, patches are replayed and tested in a separate sandbox, and model reasoning is labelled **unverified** unless evidence supports it.

</td>
</tr>
</table>

---

## ✦ What it does

| | Capability | What it means for you |
|:-:|---|---|
| 🌌 | **Project galaxy** | Your registered projects drawn as a living, procedural Three.js galaxy that reflects real goal and provider activity, not decoration. |
| 🎯 | **Goals** | Describe an outcome: an audit, a health check, a research plan, a feature or a bug fix. The app plans dependency-ordered steps, assigns roles, asks for scoped approval, then runs, verifies and reports. Interrupted goals resume from saved checkpoints. |
| 🛰️ | **Mission Control** | One honest view of what's running, what needs you and what to consider next. It's built from local records by deterministic rules, in milliseconds, without any AI request. |
| 🤖 | **Agent Studio** | Versioned, project-scoped agents with declared tools and compatible providers. A library of 18 specialists starts **disabled** until you review and enable each one. |
| 🧠 | **Memory and knowledge** | Personal notes, decisions and a project knowledge index with English and Arabic search. Decisions start as drafts, memory is scoped per project, and untrusted text can never promote itself to a trusted record. |
| 🔌 | **Universal AI Hub** | One place to discover, test and route providers: Codex CLI, Claude Code, OpenAI, Gemini, DeepSeek, Ollama (local), any OpenAI-compatible endpoint, and read-only MCP tools. |
| 🧪 | **Verified coding** | A coding agent edits a temporary copy. The app captures the real diff, replays it into a fresh stage, and runs your existing tests in a separate read-only sandbox. Only the verified patch is offered for export. |
| 📊 | **Data skills** | Local pandas-powered analysis (group, aggregate, profile, classify, regress) with Unicode-safe CSV input and honest numeric handling. |
| ⌨️ | **Keyboard-native** | `Ctrl+K` command palette and search. `Ctrl+N` quick capture for notes, ideas and tasks. |
| 🌍 | **Bilingual** | Full English and Arabic interfaces, with right-to-left layout and mixed-direction text handled properly. |

---

## ✦ A look inside

<table>
<tr>
<td width="50%"><img src="assets/mission-control.png" alt="Mission Control"/><br/><sub><b>Mission Control.</b> What's running, what's waiting on you, and evidence-backed suggestions, with no AI call.</sub></td>
<td width="50%"><img src="assets/approval.png" alt="Approval screen"/><br/><sub><b>Review and approve.</b> The destination, model, context and file scope are all visible and selectable before anything is sent.</sub></td>
</tr>
<tr>
<td width="50%"><img src="assets/agent-studio.png" alt="Agent Studio"/><br/><sub><b>Agent Studio.</b> Specialists arrive disabled and limited to one project. Nothing gets access automatically.</sub></td>
<td width="50%"><img src="assets/ai-hub.png" alt="Universal AI Hub"/><br/><sub><b>Universal AI Hub.</b> CLI accounts, APIs, local models and MCP in one place, with per-workflow routing.</sub></td>
</tr>
<tr>
<td colspan="2"><img src="assets/home-arabic.png" alt="Arabic right-to-left interface"/><br/><sub><b>Native Arabic.</b> The whole workspace mirrors to right-to-left, with no translated afterthoughts.</sub></td>
</tr>
</table>

<sub>All screenshots use synthetic projects and a local mock provider.</sub>

---

## ✦ Architecture

A strict layered design keeps privilege, business rules and UI apart. An automated architecture check enforces dependency direction and rejects import cycles on every build.

```mermaid
flowchart LR
  UI["🎨 React renderer<br/>views · galaxy · tokens"] --> Bridge["🔒 Sandboxed preload<br/>one named method per operation"]
  Bridge -->|"validated IPC<br/>origin + payload checks"| Main["⚙️ Electron main<br/>lifecycle · dialogs · credential vault"]
  Main --> Core["🧭 Core<br/>goals · tasks · agents · org · providers"]
  Main --> Integrations["🔌 Integrations<br/>provider adapters · workspace · Python"]
  Main --> Data["🗄️ SQLite<br/>repositories · versioned migrations"]
  Integrations -.->|implements ports| Core
  Data -.->|implements ports| Core
```

**How a goal flows**

```mermaid
sequenceDiagram
  autonumber
  participant You
  participant App as Goal runtime
  participant Hub as Provider hub
  participant AI as AI provider
  You->>App: Describe the outcome
  App-->>You: Plan, roles, files, context, destination
  You->>App: Approve this exact scope (revision-bound)
  App->>App: Recheck file hashes and configuration revision
  App->>Hub: Dispatch one durable attempt
  Hub->>Hub: Check endpoint, quota and cancellation
  Hub->>AI: Send only the approved content
  AI-->>App: Proposal
  App->>App: Verify against its own evidence
  App-->>You: Report: verified facts vs unverified reasoning
```

| Layer | Responsibility |
|---|---|
| **Main** | Electron lifecycle, native dialogs, OS-encrypted credential vault, IPC handlers |
| **Preload** | A sandboxed bridge with an explicit allow-list of named methods |
| **Renderer** | React screens, visual tokens and the procedural galaxy (with a static canvas fallback) |
| **Core** | Goal scheduling, approvals, verification, recovery, agent registry, provider routing, organizational control plane |
| **Integrations** | Provider adapters, native CLI discovery, bounded filesystem staging, local data tools |
| **Data** | SQLite repositories, transactional migrations, single-writer coordination |

---

## ✦ Security model

Security here is structural, built into the design rather than added later.

- **🔐 Credentials never sit in plaintext.** Provider keys are encrypted with the Windows OS vault (DPAPI) and stored as encrypted blobs. The renderer never sees them.
- **🧱 Hardened Electron.** Context isolation, a sandboxed preload and no Node integration in the UI. Every IPC call is origin- and schema-validated.
- **🗂️ Explicit folder registration.** The app only reads folders you choose. Registered projects are never modified in place, because coding work happens in staged copies.
- **🕵️ Secret withholding.** Source files containing credential-shaped content (OpenAI, Anthropic, GitHub, Google, Stripe, Hugging Face, Azure and more) are **withheld** from providers and from the knowledge index, and re-checked again at send time.
- **🧷 Revision-bound approvals.** An approval covers one plan revision, one provider configuration and one set of file hashes. Any change after approval stops the dispatch, with zero provider calls.
- **♻️ No silent replays.** When an outcome is uncertain (a crash or cancel mid-request), the attempt is marked *unknown* and waits for your review. It is never retried automatically.
- **🧾 Tamper-evident audit.** The organizational control plane keeps a hash-chained audit trail, and database triggers block in-place rewrites of the record.
- **💸 Budget guards.** Daily request limits, per-goal attempt budgets and per-attempt reservations, all enforced before dispatch.

---

## ✦ Verified, not promised

Abdulqader OS was put through an **independent deep product audit**. The auditing sessions wrote none of the code they tested, and every scenario used disposable profiles, synthetic projects and a local counting mock provider, with **zero live AI calls**.

<table>
<tr>
<td align="center"><h2>152</h2><sub>adversarial &amp; functional scenarios executed</sub></td>
<td align="center"><h2>0</h2><sub>P0 defects: no authorization bypass, no data loss, no credential exposure</sub></td>
<td align="center"><h2>431</h2><sub>unit tests passing</sub></td>
<td align="center"><h2>17</h2><sub>desktop end-to-end tests passing</sub></td>
</tr>
</table>

**What the audit proved under attack:**

| Scenario | Result |
|---|---|
| Five simultaneous approvals of the same goal | ✅ Exactly **one** provider request |
| Forged revision, out-of-scope file, missing consent | ✅ Rejected, **0** provider calls |
| File edited between plan and dispatch | ✅ Detected and refused |
| Provider settings changed after planning | ✅ Dispatch refused |
| App killed mid-request, then restarted | ✅ Goal blocked as *unknown outcome*, **no** automatic replay |
| Database upgrade killed at 8 different moments | ✅ Always a valid database, data unchanged |
| Newer, corrupt or non-database profile file | ✅ Refused, never overwritten |
| Prompt injection planted in a project README | ✅ Treated as data, labelled unverified, never promoted to memory |
| API key at rest | ✅ OS-encrypted blob, absent from the database file |

The audit's three most important findings (credential withholding gaps, non-ASCII CSV handling and text-column aggregation) have since been **fixed and independently re-verified in two separate rounds**.

---

## ✦ Performance

Measured on a mid-range Windows laptop (Intel Core i5-13420H, 16 GB RAM):

| Metric | Result |
|---|---|
| Cold start to usable UI | ~3.1 s |
| Warm start | ~1.3 s |
| Screen navigation | ~130 ms |
| Memory search over 1,500 notes | < 1 ms |
| Schema upgrade of a populated profile | ~60 ms |
| Idle memory after heavy navigation | ~217 MB |

---

## ✦ Roadmap

The long-term vision is a **personal executive organization**: a CEO coordination role, independent oversight, specialized departments, institutional memory and controlled autonomy, all running on hardware you own at zero extra AI cost by default.

**✅ Shipped**
- [x] Local-first workspace, project galaxy, memory and bilingual UI
- [x] Goal runtime with durable attempts, scoped approvals, recovery and verified reports
- [x] Universal AI Hub with capability-based routing and an encrypted credential vault
- [x] Agent Studio with versioned, project-scoped agents and a specialist library
- [x] Verified coding pipeline: staged edits, diff replay, sandboxed tests
- [x] Organizational control plane engine: roles, owner-approved dispatch, reservations, criteria verification and a hash-chained audit
- [x] Independent deep audit, with its critical fixes re-verified

**🛠️ Next**
- [ ] Clear rate-limit vs quota detection and structured provider errors
- [ ] Smarter retry budgeting and distinguishable stop reasons for data tasks
- [ ] Friendlier error messages throughout
- [ ] Verified in-app backup and restore

**🔭 Horizon**
- [ ] Owner console for the organizational control plane
- [ ] Proactive, persistent scheduling
- [ ] Departments: Research & Intelligence, Executive Secretary, Career, Data Science and more
- [ ] **Islamic investment research lab**: Sharia-screened, simulation-only virtual portfolios with deterministic accounting and daily P&L. No real money, ever, by default.
- [ ] 24/7 operation and local-model benchmarking on a dedicated GPU desktop

---

## ✦ Built with

**Electron** · **React** · **TypeScript** · **Node.js 24** · **SQLite** · **Three.js** · **Zod** · **Python / pandas** · **Playwright**

---

<div align="center">

### About this repository

This is a **showcase**. The source code of Abdulqader OS is private.<br/>
Interested in the project, a demo or a collaboration? Reach out through my [GitHub profile](https://github.com/Abdulqader-Alshihabi).

<sub>© 2026 Abdulqader Alshihabi. All rights reserved. Screenshots show synthetic data only.</sub>

</div>
