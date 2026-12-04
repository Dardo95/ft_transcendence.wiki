# ft_transcendence Decision Matrix & Project Setup Template

---

## 1. Team Governance & Roles (4 Members)

_Every member is a Developer; assign the 3 mandatory organizational roles across the 4 members._

| Role                               | Assigned Member (Login) | Core Responsibilities                                        |
| :--------------------------------- | :---------------------- | :----------------------------------------------------------- |
| **Product Owner (PO)**             | `brivera`               | Backlog priorities, scope validation, subject alignment      |
| **Project Manager / Scrum Master** | `ozamora-`              | Daily coordination, tracking blockers, GitHub project boards |
| **Technical Lead / Architect**     | `enogueir`              | Architecture design, technical stack, PR reviews             |
| **Full Stack Developer**           | `raperez-`              | Implementation, testing, feature documentation               |

- **Product Owner (PO):** Defines the product vision, prioritizes features, and ensures the project meets user needs.
  - Maintains the product backlog.
  - Makes decisions on features and priorities.
  - Validates completed work.
  - Communicates with stakeholders (evaluators, peers).

- **Project Manager (PM) / Scrum Master:** Facilitates team coordination and removes obstacles.
  - Organizes team meetings and planning sessions.
  - Tracks progress and deadlines.
  - Ensures team communication.
  - Manages risks and blockers.

- **Technical Lead / Architect:** Oversees technical decisions and architecture.
  - Defines technical architecture.
  - Makes technology stack decisions.
  - Ensures code quality and best practices.
  - Reviews critical code changes.

- **Developers (all team members):** Implement features and modules.
  - Write code for assigned features.
  - Participate in code reviews.
  - Test their implementations.
  - Document their work.

### Communication & Collaboration Tools

- **Communication Platform:** WhatsApp / Slack
- **Task Tracking:** GitHub Projects
- **Meeting Cadence:** Daily coordination (15 min) + Tri-weekly sprint review

---

## 2. Module & Point Target Selection

### Mandatory — 14 points (7 Major modules)

| #    | Module Choice (SUBJECT wording)                            | Category    | Type  | Points     |
| :--- | :--------------------------------------------------------- | :---------- | :---- | :--------- |
| 1    | **Use a framework for both the frontend and backend**      | Web         | Major | 2 pts      |
| 2    | **Implement real-time features using WebSockets**          | Web         | Major | 2 pts      |
| 3    | **Allow users to interact with other users**               | Web         | Major | 2 pts      |
| 4    | **Standard user management and authentication**            | User Mgmt   | Major | 2 pts      |
| 5    | **Implement a complete web-based game**                    | Gaming & UX | Major | 2 pts      |
| 6    | **Remote players**                                         | Gaming & UX | Major | 2 pts      |
| 7    | **Multiplayer game with 3 or more players simultaneously** | Gaming & UX | Major | 2 pts      |
|      | **Subtotal**                                               |             |       | **14 pts** |

### Bonus — 5 points (5 Minor modules)

_Only evaluated if all 14 mandatory points are validated. These are the five lowest-effort modules available to us: every one of them builds directly on the mandatory core without a structural refactor._

| #    | Module Choice (SUBJECT wording)                   | Category    | Type  | Points    |
| :--- | :------------------------------------------------ | :---------- | :---- | :-------- |
| 1    | **Use an ORM for the database**                   | Web         | Minor | 1 pt      |
| 2    | **Support for multiple languages (3+ languages)** | A11y / i18n | Minor | 1 pt      |
| 3    | **Game customization options**                    | Gaming & UX | Minor | 1 pt      |
| 4    | **Implement spectator mode for games**            | Gaming & UX | Minor | 1 pt      |
| 5    | **Implement remote authentication with OAuth 2.0** | User Mgmt   | Minor | 1 pt      |
|      | **Subtotal**                                      |             |       | **5 pts** |

_Changed on 2026-11-20: **OAuth replaces Game statistics and match history**. Matches are not saved to the database, so the stats minor (history, leaderboard, progression) cannot be validated. See "Decisiones tomadas" in [[TO-DO]]._

### No spare module

There is **no extra module for redundancy** any more: if one of the five bonus minors fails during the evaluation, the total drops to 18. The custom design system is **not** claimed either: our components are built on shadcn, which is hard to defend as "custom-made".

### Score Summary

| Component           | Points |
| ------------------- | -----: |
| Mandatory (7 Major) |     14 |
| Bonus (5 Minor)     |      5 |
| **Total**           | **19** |

#### Module points are only part of the grade

EVAL.md scores around 30 separate checklist items worth 1 point each, and most of them are **not** modules. Modules are necessary but not sufficient. The items most often assumed to be covered by a module, when they are actually graded on their own:

- **Styling solution** — "plain CSS alone is not sufficient"; satisfied by TailwindCSS, graded separately from the framework module.
- **Database design** — clear schema with well-defined relations, explainable by a member. Graded separately from the ORM Minor.
- **Environment variables** — `.env` gitignored, `.env.example` present, no credentials in the repo. Any leaked secret means immediate failure.
- **Secure connections** — HTTPS everywhere, including the WebSocket.
- **Form validation** — tested with empty fields, wrong formats, SQL injection and XSS attempts, on **both** sides.
- **Browser compatibility** — no errors _or warnings_ in the Chrome console.
- **Privacy Policy and Terms of Service** — reachable from the app, real content. Their absence is grounds for rejection.
- **Deployment** — a single command starting every service.
- **Git history** — commits from all four members, meaningfully distributed.
- **README completeness** — all 11 sections of SUBJECT Ch. VI, in English, starting with the mandatory italic line.
- **Individual contributions and live modification** — every member must explain their own work on the spot.

### Deep Dive — Mandatory modules

- **Major (2 pts): Use a framework for both the frontend and backend.**
  - Frontend framework (React, Vue, Angular, Svelte, etc.).
  - Backend framework (Express, NestJS, Django, Flask, Ruby on Rails, etc.).
  - Full-stack frameworks (Next.js, Nuxt.js, SvelteKit) count as both if you use both their frontend and backend capabilities.
    - **Subject and Evaluation requirements:** React counts as a framework here because of its ecosystem and conventions. The evaluation expects frontend, backend and database to exist and be explainable by different members.
    - **Implementation:** React + Vite and NestJS. This does not cover the styling or database-design checklist items, which the evaluation scores separately — TailwindCSS and Prisma answer those two.

- **Major (2 pts): Implement real-time features using WebSockets or similar technology.**
  - Real-time updates across clients.
  - Handle connection/disconnection gracefully.
  - Efficient message broadcasting.
    - **Subject and Evaluation requirements:** The evaluation has no dedicated WebSocket item, so it is graded as a Major and demonstrated on its own.
    - **Implementation:** Socket.io over a server-authoritative tick loop (20 ticks/s). Broadcasting efficiency has no numeric threshold in the subject, so this reading is ours and needs explaining in the README: per-room emissions (`match:<gameId>`) instead of global ones, client-side interpolation, Socket.io's built-in heartbeat, and a full snapshot on (re)join. Today every tick sends the **full** `GameSnapshot`; sending deltas instead is an optional optimisation, not done. One demo can serve this module and Remote players, but they are counted separately.

- **Major (2 pts): Allow users to interact with other users.** The minimum requirements are:
  - A basic chat system (send/receive messages between users).
  - A profile system (view user information).
  - A friends system (add/remove friends, see friends list).
    - **Subject and Evaluation requirements:** Multi-user support is mandatory overall: concurrent actions handled properly, real-time updates reflected, no data corruption or race conditions.
    - **Implementation:** global chat, public profile page, and friends with the full request lifecycle plus live online status. Because the subject says basic chat, typing indicators and history persistence are not required here. The real evaluation risk is correctness under concurrency, not feature presence.

- **Major (2 pts): Standard user management and authentication.**
  - Users can update their profile information.
  - Users can upload an avatar (with a default avatar if none provided).
  - Users can add other users as friends and see their online status.
  - Users have a profile page displaying their information.
    - **Subject and Evaluation requirements:** profile updates, avatar upload with default fallback, friends with online status, and a public profile page, on top of the global minimum of email and password with hashed, salted credentials, validated on both sides and served over HTTPS. The evaluation asks the team to explain the hashing approach and treats any credential in the repo as an immediate failure.
    - **Implementation:** Argon2id (salted by construction) with a JWT in an HTTP-only SameSite cookie, checked by our own `JwtAuthGuard` (no Passport) applied per controller; the same JWT is verified in the Socket.IO handshake. A global guard with a `@Public()` decorator was considered and dropped (`AUTH-B-10`): every private controller carries `@UseGuards`. JWT and guards are the mechanism, never a module of their own — the points come from the four features above. Two traps: 2FA is a separate Minor we do not claim, and the standalone frontend/backend framework Minors are not claimed either, since that would re-count the same React and NestJS.

- **Major (2 pts): Implement a complete web-based game where users can play against each other.**
  - The game can be real-time multiplayer (e.g., Pong, Chess, Tic-Tac-Toe, Card games, etc.).
  - Players must be able to play live matches.
  - The game must have clear rules and win/loss conditions.
  - The game can be 2D or 3D.
    - **Subject and Evaluation requirements:** real-time multiplayer with clear rules and clear win/loss conditions, in 2D or 3D. This game is the prerequisite for every other gaming module, and the evaluation expects no critical bugs or crashes during the demonstration.
    - **Implementation:** Bomberman on an HTML5 canvas with Pixi.js, driven by a server-authoritative loop that owns collisions, bomb blasts and ticks. 2D is enough; the 3D Major is not claimed. Clear rules means the UI has to surface them (HUD, round timer, winner), not just have the server enforce them. Movement is cardinal only (last key pressed wins). When the 90 s timer runs out the match goes into **sudden death**: the walls close in a spiral toward the centre until one player is left, or it is a draw if the last ones die together (`GAME-B-09`, done in PR #109). The Rules page embeds a playable offline demo.

- **Major (2 pts): Remote players — Enable two players on separate computers to play the same game in real-time.**
  - Handle network latency and disconnections gracefully.
  - Provide a smooth user experience for remote gameplay.
  - Implement reconnection logic.
    - **Subject and Evaluation requirements:** The evaluation's multi-user support item is a separate point and does not replace this module.
    - **Implementation:** the same tick loop plus client-side interpolation to hide latency, and a full state resync when a player returns (`game:join` sends the whole snapshot). A disconnected player gets a 30 s grace period to come back, and "Leave" eliminates them at once (`GAME-B-14`, `GAME-B-18`, PR #116). Three tabs on one laptop prove concurrency but not remote play, so the demo has to run from at least two real machines on the same network.

- **Major (2 pts): Multiplayer game (more than two players).**
  - Support for three or more players simultaneously.
  - Fair gameplay mechanics for all participants.
  - Proper synchronization across all clients.
    - **Subject and Evaluation requirements:** three or more players simultaneously, with fair mechanics and client synchronization, and it explicitly requires the base game.
    - **Implementation:** four slots per match, identical movement and bomb parameters for every human player, all clients driven by the single server tick loop. The dependency is satisfied by module 5. Fair mechanics means every human player shares the same rules and starting stats, which is exactly why the Practice Mode bot never fills human slots.

### Deep Dive — Bonus modules

- **Minor (1 pt): Use an ORM for the database.**
  - **Subject and Evaluation requirements:** an ORM for the database, which is the whole requirement. The evaluation scores the database separately for a clear schema with well-defined relations that a member can explain.
  - **Implementation:** Prisma over PostgreSQL 16. The cheapest point on the list since the ORM was already the stack choice, but it does not replace the separate schema-design item.

- **Minor (1 pt): Support for multiple languages (at least 3 languages).**
  - Implement i18n (internationalization) system.
  - At least 3 complete language translations.
  - Language switcher in the UI.
  - All user-facing text must be translatable.
    - **Subject and Evaluation requirements:** at least three languages, an i18n system, and a UI language switcher — three separate things, and the switcher is named explicitly. No dedicated evaluation item.
    - **Implementation:** English, Spanish and Italian across HUD, menus, lobby and settings, with a header switcher whose choice persists. Exactly three is the floor. RTL support is a different Minor we do not claim, so layouts stay LTR.

- **Minor (1 pt): Game customization options.**
  - Power-ups, attacks, or special abilities.
  - Different maps or themes.
  - Customizable game settings.
  - Default options must be available.
    - **Subject and Evaluation requirements:** power-ups, special abilities, themes/maps or customizable settings, with a base game required first. The subject asks for one of those categories, not all four.
    - **Implementation:** a lobby settings screen (initial bombs 1–3, initial speed 1–3, bomb fuse 2–5 s, plus map selection), three maps, and a small power-up set (extra bomb, blast radius, speed). Blast radius is not a lobby setting; it only grows with power-ups.

- **Minor (1 pt): Implement spectator mode for games.**
  - Allow users to watch ongoing games.
  - Real-time updates for spectators.
  - Optional: spectator chat.
  - **Subject and Evaluation requirements:** real-time viewing of a game, with spectator chat explicitly optional, and it requires a base game.
  - **Implementation:** a read-only socket role plus a spectator view, covering the two implied cases — eliminated players, and users joining a match already in progress. Joining a running match requires a full snapshot on entry rather than only tick deltas, otherwise the spectator sees an empty board. A user spectates a friend's match from the friends list ("spectate" button). No spectator counter and no spectator chat.

- **Minor (1 pt): Implement remote authentication with OAuth 2.0 (Google, GitHub, 42, etc.).**
  - **Subject and Evaluation requirements:** remote login through an OAuth 2.0 provider.
  - **Implementation:** Google login (`GET /api/auth/google` + callback) with a `state` check against CSRF, verified email required, and linking to an existing account with the same email. It sets the same session cookie as a normal login.
  - **Limitation and demo plan:** Google does not accept raw IP addresses as redirect URIs (only `localhost`), and the IP of a 42 PC changes from one build to the next. So Google login is **demonstrated on the PC that runs the server, through `https://localhost:8443`**; the rest of the demo runs from the other PCs by IP. A tunnel with a fixed domain is only an extra if time allows (`INF-14`). Tested on 42 PCs in `QA-13`.

### Features built but not claimed as modules

- **Game statistics and match history:** the endpoints exist (`/api/users/me/stats`, `/me/matches`, `/:username/stats`, with wins, losses and draws) but games are not saved to the database, so they only show seed data. The Stats page link is hidden (`FE-11`).
- **Design system:** 13 shadcn-based primitives plus `alert-dialog` and `sonner`, customised with our own tokens (`layoutStyles.ts`).
- **Practice Mode:** a separate queue against a static training dummy (see below).

### Extras — discarded (0 points, will not be built)

_Decided on 2026-11-20: none of these adds score (the bonus is capped at 5) and all of them are large. Kept here only as a reference of what the subject asks for._

| Extra                                          | Chapter | Points if claimed   | Status |
| ---------------------------------------------- | :------ | :------------------ | :----- |
| **Practice Mode — static training dummy**      | —       | **0 (not claimed)** | Built as a feature (see below) |
| Custom design system                           | IV.1    | 1                   | Not claimed (shadcn) |
| Tournament system                              | IV.6    | 1                   | ❌ Discarded |
| Advanced chat features                         | IV.6    | 1                   | ❌ Discarded (global chat only) |
| Gamification (subject requires ≥3 sub-systems) | IV.6    | 1                   | ❌ Discarded |
| Advanced permissions system (RBAC)             | IV.3    | 2                   | ❌ Discarded |
| Public API with secured API key                | IV.1    | 2                   | ❌ Discarded |
| 2FA                                            | IV.3    | 1                   | ❌ Discarded |

What the subject asks for in each one:

- **Minor (1 pt):** Custom-made design system with reusable components, including a proper color palette, typography, and icons (minimum: 10 reusable components).
  - **Subject and Evaluation requirements:** a proper colour palette, typography and icons, with a minimum of ten reusable components. The separate styling checklist item requires a CSS framework and rejects plain CSS on its own.

- **Minor (1 pt):** Implement a tournament system.
  - Clear matchup order and bracket system.
  - Track who plays against whom.
  - Matchmaking system for tournament participants.
  - Tournament registration and management.
    - **Subject and Evaluation requirements:** matchup brackets, matchmaking and registration, with a base game required first. Registration is a named requirement, so a bracket that only accepts players already in a lobby falls short.

- **Minor (1 pt):** Advanced chat features (enhances the basic chat from "User interaction" module).
  - Ability to block users from messaging you.
  - Invite users to play games directly from chat.
  - Game/tournament notifications in chat.
  - Access to user profiles from chat interface.
  - Chat history persistence.
  - Typing indicators and read receipts.
    - **Subject and Evaluation requirements:** blocking, direct game invites, notifications, profile links, history persistence and typing indicators, and it explicitly requires basic chat first. The list is illustrative rather than a six-item checklist.

- ~~**Minor (1 pt):** Implement a complete 2FA (Two-Factor Authentication) system for the users.~~ **Discarded by the team for now** (see the "Decisiones tomadas" section in [[TO-DO]]).

- **Minor (1 pt):** A gamification system to reward users for their actions.
  - Implement at least 3 of the following: achievements, badges, leaderboards, XP/level system, daily challenges, rewards.
  - System must be persistent (stored in database).
  - Visual feedback for users (notifications, progress bars, etc.).
  - Clear rules and progression mechanics.
    - **Subject and Evaluation requirements:** at least three of achievements, badges, leaderboards, XP/levels, daily challenges or rewards. This is the **only Minor in the subject that specifies a minimum quantity**, which makes it the worst work-per-point of the extras.

#### Practice Mode — static training dummy (0 points, deliberately not claimed)

The nearest entry in the subject is the _AI Opponent_ Major, which asks for a challenging, human-like and explainable opponent. Our bot is a **static training dummy**: it joins the match as a player but never moves or places bombs (team decision 2026-11-20). It is **not** claimed — not as a module, and not as a Module of Choice. It is documented in the README under Features, never under Modules. The UI keeps the "1 vs Bot" label: renaming it to a training dummy (`AI-09`) was dropped on 2026-11-30.

What it buys us:

- **Solo access.** An evaluator or a single teammate can start a match alone and try movement, bombs, crates and power-ups within seconds.

> **Hard rule:** human lobbies are never auto-filled with bots. Practice Mode is a separate, explicitly labelled queue and room; in a 4-human lobby, empty slots stay empty. Filling human lobbies with bots would make _Multiplayer 3+_ and _Remote players_ look untrue and cost 4 points.

Practice matches are not saved anywhere (no match is saved to the database).

---

### Rejected & Non-Recommended Modules

_Modules that add excessive architectural friction, are disproportionate to a game, or risk peer-evaluation instability._

- **Backend as Microservices:** Adds immense overhead with distributed networking, message brokers, and container complexity for a real-time game that benefits from low-latency monolithic in-memory state.
- **Blockchain / ICP / Smart Contracts:** Unnecessary setup, gas/testnet dependencies, high latency, and edge cases that cause points to fail during rapid offline peer evaluation.
- **ELK Stack (Elasticsearch, Logstash, Kibana):** Massive memory footprint inside Docker containers. Running the full ELK stack alongside browsers and databases can easily freeze evaluation hardware.
- **Complete Accessibility Compliance (WCAG 2.1 AA):** Full keyboard navigation and complete screen-reader support are extraordinarily difficult and tedious to adapt to an active, real-time HTML5 Canvas game.
- **RAG System / LLM Integrations:** LLMs and vector search are irrelevant to the mechanics of a real-time arena game, introducing unnecessary external API costs or local inference delays.
- **Server-Side Rendering (SSR):** Dynamic real-time Canvas rendering and WebSocket connections run strictly on the client side; SSR introduces complex hydration issues for zero gameplay benefit.

## 3. Technical Stack Decisions

### Frontend

- **UI Framework:** React (Vite template for fast builds)
- **Styling Solution:** TailwindCSS
- **Game Canvas Renderer:** Pixi.js
- **State Management:** Zustand (for lobby/chat state)

### Backend

- **Runtime & Language:** Node.js (v20+) with TypeScript
- **Framework:** NestJS
- **Transport Layer:** WebSockets via `@nestjs/websockets` (Socket.io engine)
- **Architecture Pattern:** Monolithic server-authoritative loop (server calculates tile collisions, bomb blasts, and ticks)

### Database & Data Layer

- **Database Engine:** PostgreSQL 16
- **ORM Layer:** Prisma ORM
- **Migration Workflow:** `prisma db push` (no versioned migrations). Team decision 2026-11-20: `DB-05` / `DB-06` are discarded. The schema is pushed on every start (Dockerfile and `docker-compose.dev.yml`). Consequence: after a change that drops columns or tables, everyone runs `make fclean && make` to start from an empty database.

### Infrastructure & Security

- **Container Orchestration:** Docker Compose
- **Reverse Proxy:** Nginx (acting as SSL termination for HTTPS and WebSocket reverse proxy)
- **Authentication Flow:** JWT stored in HTTP-only, SameSite Cookies
- **Password Encryption:** Argon2id
