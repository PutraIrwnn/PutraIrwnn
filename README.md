<div align="center">

<img src="./assets/hero-banner.svg" alt="Satya Putra Irawan - Web Developer, Backend and AI Systems Engineer" width="100%" />

<p>
  <a href="https://www.linkedin.com/in/putrairwn"><img src="https://img.shields.io/badge/LinkedIn-Satya_Putra_Irawan-171A21?style=flat-square&logo=linkedin&logoColor=F3F4F6" alt="LinkedIn" /></a>
  <a href="https://github.com/PutraIrwnn?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Repositories-171A21?style=flat-square&logo=github&logoColor=F3F4F6" alt="Repositories" /></a>
  <a href="https://www.instagram.com/putrairwn12_"><img src="https://img.shields.io/badge/Instagram-@putrairwn12__-171A21?style=flat-square&logo=instagram&logoColor=F3F4F6" alt="Instagram" /></a>
  <img src="https://komarev.com/ghpvc/?username=PutraIrwnn&label=Views&color=171a21&style=flat-square" alt="Profile Views" />
</p>

</div>

## Engineering Focus

I design and ship web applications with emphasis on **backend reliability**, **real-time state synchronization**, and **applied AI engineering**. My focus is turning LLM integrations and autonomous coding agents into predictable software systems backed by explicit contracts and automated verification.

**Backend Architecture & Infrastructure**
- Server-authoritative WebSocket multiplayer engines, connection recovery, and stateful room orchestration
- Fail-closed authorization (`timingSafeEqual` key checks, environment-scoped Owner roles), PIN/account recovery pipelines, and Prisma/SQL modeling
- Production Linux VPS operations behind Nginx reverse proxy, PM2 process supervision, and GitHub Actions release pipelines

**AI Engineering & Agent Tooling**
- Conversational AI services built on Google Gemini with persistent chat memory and structured command routing
- Deterministic hybrid bot engines supporting automated AFK player takeover and live human reconnect
- Disciplined AI agent orchestration built around strict context scoping, isolated execution, and test-gated merges

---

## Using AI Agents Effectively

AI agents speed up implementation only when the engineer retains full ownership of system architecture, security boundaries, and verification.

<div align="center">
  <img src="./assets/agent-workflow.svg" alt="Disciplined Agentic Development Loop" width="100%" />
</div>

<br />

| Practice | Why It Matters in Production |
| :--- | :--- |
| **Pin context, not vague prompts** | Define exact files, failure modes, and type contracts upfront so the agent solves the real problem instead of inventing abstractions. |
| **Enforce tool & secret boundaries** | Separate read-only codebase inspection from stateful edits, validate inputs at boundaries, and keep credentials strictly in server environment variables. |
| **Review atomic diffs** | Keep changes localized to existing helpers and patterns rather than duplicating logic or patching generated files blindly. |
| **Verify deterministically before ship** | Every change must clear `tsc` compilation, Vitest unit/fuzz invariants, and end-to-end Playwright checks before merge. |

---

## Selected Work

### Flagship: [ngebok](https://github.com/PutraIrwnn/ngebok) (`v2.0.0`)

Real-time 4-player traditional card game and multiplayer server (`TypeScript`, `Node.js`, `ws`, `React`, `Playwright`, `PM2`, `Nginx`). Includes a 108-card rule validation engine, server-authoritative WebSocket room sync, automatic bot takeover on AFK/disconnect with seamless player reconnect, two-way friend requests, and fail-closed Owner backup/recovery controls (`NGEBOK_ADMIN_KEY` & `NGEBOK_ADMIN_USERS`).

### Supporting Repositories

| Repository | Stack | Engineering Scope |
| :--- | :--- | :--- |
| [**GitForensics**](https://github.com/PutraIrwnn/GitForensics) | `Next.js 16`, `TypeScript`, `Prisma` | Repository analysis and codebase forensics tooling for structural visibility across project history. |
| [**niki-assistant**](https://github.com/PutraIrwnn/niki-assistant) | `Node.js >= 20`, `Baileys`, `GitHub Actions` | Personal WhatsApp assistant with modular message automation and continuous integration checks. |
| [**bot-wa-v2**](https://github.com/PutraIrwnn/bot-wa-v2) | `Node.js`, `Google Gemini AI` | Automated WhatsApp service integrating Gemini with conversation memory and structured command handlers. |

---

## Tech Stack

- **Backend & Runtime:** TypeScript, Node.js, JavaScript, WebSocket (`ws`), Next.js, Prisma, PHP
- **AI & Verification:** Google Gemini API, Agentic Workflow Design, Vitest, Playwright
- **Frontend & Ops:** React, Tailwind CSS, PWA, Nginx, PM2, GitHub Actions, Git

---

## Contribution Activity

<div align="center">
  <img src="https://raw.githubusercontent.com/PutraIrwnn/PutraIrwnn/output/github-contribution-grid-snake.svg" alt="Contribution Snake Animation" width="100%" />
</div>
