# 💣 ft_transcendence: Bomberman

Welcome to the official documentation wiki for our `ft_transcendence` project. This application is a real-time, multiplayer web-based game inspired by the classic Bomberman, built with a modern TypeScript stack.

## 📌 Project Overview

This project fulfills the 42 curriculum requirements by delivering a fully functional Single Page Application (SPA) with a monolithic, server-authoritative backend. Our core gameplay revolves around a 60 FPS 2D grid where up to 4 players compete in real-time.

- **Target Score:** 14+ Points (Mandatory modules met)
- **Architecture:** React + Pixi.js (Client) / NestJS + Socket.io (Server) / PostgreSQL + Prisma (Data)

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
- Prisma database schema, Migrations, Argon2id Authentication, and JWT Security.

---

## 📚 Quick Links & Documentation

Navigate through the wiki pages below to understand our technical decisions and workflows:

Main pages
- [[API]] - Every REST endpoint with its body and responses.
- [[EVAL]] - Evaluation criteria and scoring for the project.
- [[FRONTEND_STYLE]] - Styling plan, structure of pages, colors, etc.
- [[MAIN_PLAN]] - ✨ High-level roadmap and feature prioritization for the project. ✨
- [[SET-UP]] - Initial setup instructions and environment configuration.
- [[SOCKET_EVENTS]] - Every Socket.IO event (chat, lobby, game) with its payload.
- [[SUBJECT]] - Official 42 curriculum subject for ft_transcendence, including requirements and evaluation criteria.
- [[TO-DO]] - ✨ To do list based on MAIN_PLAN ✨

Theory
- [[BACKEND_UNDERSTAND]] - Comprehensive guide to backend architecture, game loop, and WebSocket events.
- [[FRONTEND_ARQUITECTURE]] - Overview of frontend architecture, state management, and rendering pipeline.
- [[GUIDE_SOCKET]] - How Socket.IO is set up in this project (namespaces, auth, client sockets, Nginx).
- [[FRONTEND_PLAN]] - Detailed plan for frontend architecture, state management, and rendering.
- [[GUIDE_GHPROJECTS]] - Guide for GithubProject
- [[STACK_DECISIONS]] - Rationale behind choosing specific libraries, frameworks, and tools.
- [[STACK_UNDERSTAND]] - Overview of the tech stack, architecture, and interaction diagrams.
- [[SUGGESTIONS]] - Suggestions for improvements, refactoring, and best practices.

Old Documentation
- [[FASE1]] - Previous version of the initial setup and project structure.
- [[PHASE1]] - Previous version of the initial setup and project structure.
- [[ROADMAP]] - Previous version of the project roadmap and feature prioritization.
- [[trascendance-bomberman]] - Previous version of the project roadmap and feature prioritization. DO NOT USE. 

---

_This project has been created as part of the 42 curriculum by ozamora-, brivera, enogueir, and raperez-._
