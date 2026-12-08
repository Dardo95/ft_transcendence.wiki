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

Main pages
- [[API]] - Every REST endpoint with its body and responses.
- [[EVAL]] - Evaluation criteria and scoring for the project.
- [[FRONTEND_STYLE]] - Styling plan, structure of pages, colors, etc.
- [[MAIN_PLAN]] - Original high-level roadmap. Superseded by [[TO-DO]]; kept for reference.
- [[PENDING]] - Short guide to what is left, by area, with the team decisions and the status of each claimed module.
- [[QA_CHECKLIST]] - Step-by-step quick QA checklists and commands assigned to `enogueir` (Infra/Security) and `raperez-` (Realtime/Gameplay).
- [[SET-UP]] - Initial setup instructions and environment configuration.
- [[SOCKET_EVENTS]] - Every Socket.IO event (chat, lobby, game) with its payload.
- [[SUBJECT]] - Official 42 curriculum subject for ft_transcendence, including requirements and evaluation criteria.
- [[TASKS]] - Notes from the game review of 2026-11-27 (Spanish). Already moved into Block 6 of the [[TO-DO]].
- [[TO-DO]] - ✨ Task list, team decisions and who does what. Source of truth for the project status ✨

Theory
- [[FRONTEND_ARQUITECTURE]] - Overview of frontend architecture, state management, and rendering pipeline.
- [[GUIDE_SOCKET]] - How Socket.IO is set up in this project (namespaces, auth, client sockets, Nginx).
- [[FRONTEND_PLAN]] - Detailed plan for frontend architecture, state management, and rendering.
- [[GUIDE_FRONTEND]] - Frontend development guide: React hooks, Zustand, Pixi.js and Tailwind patterns.
- [[GUIDE_GHPROJECTS]] - Guide for GithubProject
- [[SHARED_TYPES]] - What goes in the `@transcendence/shared` package and what stays in backend or frontend.
- [[STACK_DECISIONS]] - Rationale behind choosing specific libraries, frameworks, and tools.
- [[STACK_UNDERSTAND]] - Overview of the tech stack, architecture, and interaction diagrams.
- [[SUGGESTIONS]] - Suggestions for improvements, refactoring, and best practices.

Old Documentation
- [[BACKEND_UNDERSTAND]] - Transcript of an early AI-assisted review of the backend (September 2026). Not a guide: describes code that no longer exists.
- [[FASE1]] - Previous version of the initial setup and project structure.
- [[PHASE1]] - Previous version of the initial setup and project structure.
- [[ROADMAP]] - Previous version of the project roadmap and feature prioritization.
- [[transcendence-bomberman]] - Previous version of the project roadmap and feature prioritization. DO NOT USE. 

---

_This project has been created as part of the 42 curriculum by ozamora-, brivera, enogueir, and raperez-._
