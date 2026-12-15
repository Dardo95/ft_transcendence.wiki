# 💣 ft_transcendence: Bomberman

Welcome to the official documentation wiki for our `ft_transcendence` project. This application is a real-time, multiplayer web-based game inspired by the classic Bomberman, built with a modern TypeScript stack.

## 📌 Project Overview

This project fulfills the 42 curriculum requirements by delivering a fully functional Single Page Application (SPA) with a monolithic, server-authoritative backend. Our core gameplay revolves around a 60 FPS 2D grid where up to 4 players compete in real-time.

- **Target Score:** 19 Points (14 mandatory + 5 bonus, see [[SET-UP]])
- **Architecture:** React + Pixi.js (Client) / NestJS + Socket.io (Server) / PostgreSQL + Prisma (Data)
- **Project Board:** [ft_bomberman (GitHub Projects)](https://github.com/users/Dardo95/projects/1)

---

## 👥 The Team

Our team of four is split into two specialized sub-teams working in parallel to avoid bottlenecks.

**Frontend & Render Engine**
- **`ozamora-`** (Project Manager)
- **`brivera`** (Product Owner)

In charge of:
- React Shell, Zustand State, API Client, and Tailwind UI.
- Pixi.js Viewport, 60 FPS Game Loop rendering, and Canvas scaling.

**Backend & Infrastructure**

- **`enogueir`** (Tech Lead)
- **`raperez-`** (Core Developer)

In charge of: 
- Docker orchestration, Nginx Reverse Proxy, NestJS setup, and WebSocket Gateway
- Prisma database schema (`db push`, no versioned migrations), Argon2id Authentication, and JWT Security.

---

## 📚 Quick Links & Documentation

Navigate through the wiki pages below to understand our technical decisions and workflows:

### Main pages
- [[API]] - Every REST endpoint with its body and responses.
- [[SOCKET_EVENTS]] - Every Socket.IO event (chat, lobby, game) with its payload.
- [[SET-UP]] - Team governance, module selection (19 pts), and architecture decisions.
- [[SUBJECT]] - Official 42 curriculum subject for `ft_transcendence`.
- [[EVAL]] - Evaluation criteria and scoring checklist.
- [[DEFENSE_GUIDE]] - Team defense & cross-knowledge guide (tools, implementations per member, 19-pt module map, Q&A, glossary).
- [[FRONTEND_STYLE]] - Styling plan, page structure, and color/token palette.
- [[STYLES_PATTERNS]] - Deep dive & cheatsheet of CSS/Tailwind v4 layout and styling patterns (`layoutStyles.ts` & `index.css`).
- [[PENDING]] - Executive summary of remaining QA/defense steps and claimed module status.
- [[TASKS]] - Ordered task list for final QA, defense prep, and optional extras.
- [[QA_CHECKLIST]] - Step-by-step QA checklists and verification commands on `make` / Nginx.
- [[TO-DO]] - Master task ledger across all blocks. Source of truth for project status.
- [[MAIN_PLAN]] - Original high-level roadmap (superseded by [[TO-DO]]; kept for historical reference).

### Theory & Guides
- [[FRONTEND_ARQUITECTURE]] - Overview of frontend architecture, state management, and rendering pipeline.
- [[FRONTEND_PLAN]] - Detailed plan for frontend architecture, state management, and rendering.
- [[GUIDE_FRONTEND]] - Frontend development guide: React hooks, Zustand, Pixi.js, and Tailwind patterns.
- [[GUIDE_SOCKET]] - How Socket.IO is wired in this project (namespaces, auth, client sockets, Nginx).
- [[GUIDE_GHPROJECTS]] - Guide for GitHub Projects workflow.
- [[SHARED_TYPES]] - What lives in `@transcendence/shared` vs backend and frontend.
- [[STACK_DECISIONS]] - Rationale behind choosing specific libraries, frameworks, and tools.
- [[STACK_UNDERSTAND]] - Overview of the tech stack, architecture, and interaction diagrams.
- [[SUGGESTIONS]] - Historical improvement and refactoring notes.

---

_This project has been created as part of the 42 curriculum by ozamora-, brivera, enogueir, and raperez-._
