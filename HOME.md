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

- [[FASE1]] - Initial setup, project structure, and first milestones.
- [[FRONTEND_UNDERSTAND]] - Comprehensive guide to frontend architecture, state, rendering, and workflows.
- [[ROADMAP]] - Project roadmap, feature prioritization, and sprint planning.
- [[SET-UP]] - Initial setup instructions and environment configuration.
- [[STACK_DECISIONS]] - Rationale behind choosing specific libraries, frameworks, and tools.
- [[STACK_UNDERSTAND]] - Overview of the tech stack, architecture, and interaction diagrams.
- [[SUBJECT]] - Official 42 curriculum subject for ft_transcendence, including requirements and evaluation criteria.
- [[SUGGESTIONS]] - Suggestions for improvements, refactoring, and best practices.

Old Documentation
- [[PHASE1]] - Previous version of the initial setup and project structure.

---

## 📚 Example for possible Documentation


### 1. Architecture & Design

- [[System Architecture Diagram]] - High-level overview of how our stack connects.
- [[Database Schema]] - Prisma models, relationships, and PostgreSQL setup.
- [[Tech Stack Justification]] - Why we chose NestJS, Pixi.js, and pnpm.

### 2. Game Logic & WebSockets

- [[Server-Authoritative Game Loop]] - How the backend calculates ticks, physics, and bomb explosions.
- [[WebSocket Event Contracts]] - Standardized payloads for `game_state`, `player_move`, and `drop_bomb`.

### 3. Workflows & Guidelines

- [[Local Development Setup]] - How to clone, build, and run the project using Docker Compose.
- [[Git & Branching Strategy]] - Our rules for Pull Requests, Issues, and merging to `main`.

---

_This project has been created as part of the 42 curriculum by ozamora-, brivera, enogueir, and raperez-._
