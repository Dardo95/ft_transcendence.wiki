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
- **Meeting Cadence:** Daily coordination (15 min) + Try-weekly sprint review

---

## 2. Module & Point Target Selection

### Mandatory — 14 points (7 Major modules)

| #   | Module Choice (SUBJECT wording)                            | Category    | Type  | Points     |
| :-- | :--------------------------------------------------------- | :---------- | :---- | :--------- |
| 1   | **Use a framework for both the frontend and backend**      | Web         | Major | 2 pts      |
| 2   | **Implement real-time features using WebSockets**          | Web         | Major | 2 pts      |
| 3   | **Allow users to interact with other users**               | Web         | Major | 2 pts      |
| 4   | **Standard user management and authentication**            | User Mgmt   | Major | 2 pts      |
| 5   | **Implement a complete web-based game**                    | Gaming & UX | Major | 2 pts      |
| 6   | **Remote players**                                         | Gaming & UX | Major | 2 pts      |
| 7   | **Multiplayer game with 3 or more players simultaneously** | Gaming & UX | Major | 2 pts      |
|     | **Subtotal**                                               |             |       | **14 pts** |

### Bonus — 5 points (5 Minor modules)

_Only evaluated if all 14 mandatory points are validated. These are the five lowest-effort modules available to us: every one of them builds directly on the mandatory core without a structural refactor._

| #   | Module Choice (SUBJECT wording)                   | Category    | Type  | Points    |
| :-- | :------------------------------------------------ | :---------- | :---- | :-------- |
| 1   | **Use an ORM for the database**                   | Web         | Minor | 1 pt      |
| 2   | **Support for multiple languages (3+ languages)** | A11y / i18n | Minor | 1 pt      |
| 3   | **Game customization options**                    | Gaming & UX | Minor | 1 pt      |
| 4   | **Game statistics and match history**             | User Mgmt   | Minor | 1 pt      |
| 5   | **Implement spectator mode for games**            | Gaming & UX | Minor | 1 pt      |
|     | **Subtotal**                                      |             |       | **5 pts** |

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

- **1. Use a framework for both the frontend and backend (Major, 2 pts)**
  - Frontend framework (React, Vue, Angular, Svelte, etc.).
  - Backend framework (Express, NestJS, Django, Flask, Ruby on Rails, etc.).
  - Full-stack frameworks (Next.js, Nuxt.js, SvelteKit) count as both if you use both their frontend and backend capabilities.
    - **Subject and Evaluation requirements:** React counts as a framework here because of its ecosystem and conventions. The evaluation expects frontend, backend and database to exist and be explainable by different members.
    - **Implementation:** React + Vite and NestJS. This does not cover the styling or database-design checklist items, which the evaluation scores separately — TailwindCSS and Prisma answer those two.

- **2. Implement real-time features using WebSockets (Major, 2 pts)**
  - Real-time updates across clients.
  - Handle connection/disconnection gracefully.
  - Efficient message broadcasting.
    - **Subject and Evaluation requirements:** The evaluation has no dedicated WebSocket item, so it is graded as a Major and demonstrated on its own.
    - **Implementation:** Socket.io over a server-authoritative tick loop. Broadcasting efficiency has no numeric threshold in the subject, so this reading is ours and needs explaining in the README: per-room emissions instead of global ones, tick deltas instead of full snapshots, client-side interpolation, heartbeat, and full resync on reconnect. One demo can serve this module and Remote players, but they are counted separately.
- **3. Allow users to interact with other users (Major, 2 pts)**
  - A basic chat system (send/receive messages between users).
  - A profile system (view user information).
  - A friends system (add/remove friends, see friends list).
    - **Subject and Evaluation requirements:** Multi-user support is mandatory overall: concurrent actions handled properly, real-time updates reflected, no data corruption or race conditions.
    - **Implementation:** global and in-lobby chat, public profile page, and friends with the full request lifecycle plus live online status. Because the subject says basic chat, typing indicators and history persistence are not required here. The real evaluation risk is correctness under concurrency, not feature presence.
- **4. Standard user management and authentication (Major, 2 pts)**
  - Users can update their profile information.
  - Users can upload an avatar (with a default avatar if none provided).
  - Users can add other users as friends and see their online status.
  - Users have a profile page displaying their information.
    - **Subject and Evaluation requirements:** profile updates, avatar upload with default fallback, friends with online status, and a public profile page, on top of the global minimum of email and password with hashed, salted credentials, validated on both sides and served over HTTPS. The evaluation asks the team to explain the hashing approach and treats any credential in the repo as an immediate failure.
    - **Implementation:** Argon2id (salted by construction) with a JWT in an HTTP-only SameSite cookie, a global `AuthGuard` + `JwtStrategy`, and an explicit `@Public()` decorator for register, login and the public profile. JWT and guards are the mechanism, never a module of their own — the points come from the four features above. Two traps: 2FA is a separate Minor we do not claim, and the standalone frontend/backend framework Minors are not claimed either, since that would re-count the same React and NestJS.
- **5. Implement a complete web-based game (Major, 2 pts)**
  - The game can be real-time multiplayer (e.g., Pong, Chess, Tic-Tac-Toe, Card games, etc.).
  - Players must be able to play live matches.
  - The game must have clear rules and win/loss conditions.
  - The game can be 2D or 3D.
    - **Subject and Evaluation requirements:** real-time multiplayer with clear rules and clear win/loss conditions, in 2D or 3D. This game is the prerequisite for every other gaming module, and the evaluation expects no critical bugs or crashes during the demonstration.
    - **Implementation:** Bomberman on an HTML5 canvas with Pixi.js, driven by a server-authoritative loop that owns collisions, bomb blasts and ticks. 2D is enough; the 3D Major is not claimed. Clear rules means the UI has to surface them (HUD, round timer, kill feed, winner), not just have the server enforce them.
- **6. Remote players (Major, 2 pts)**
  - Handle network latency and disconnections gracefully.
  - Provide a smooth user experience for remote gameplay.
  - Implement reconnection logic.
    - **Subject and Evaluation requirements:** The evaluation's multi-user support item is a separate point and does not replace this module.
    - **Implementation:** the same tick loop plus client-side interpolation to hide latency, and a full state resync when a player returns. Three tabs on one laptop prove concurrency but not remote play, so the demo has to run from at least two real machines on the same network.
- **7. Multiplayer game with 3 or more players simultaneously (Major, 2 pts)**
  - Support for three or more players simultaneously.
  - Fair gameplay mechanics for all participants.
  - Proper synchronization across all clients.
    - **Subject and Evaluation requirements:** three or more players simultaneously, with fair mechanics and client synchronization, and it explicitly requires the base game.
    - **Implementation:** four slots per match, identical movement and bomb parameters for every human player, all clients driven by the single server tick loop. The dependency is satisfied by module 5. Fair mechanics means every human player shares the same rules and starting stats, which is exactly why the Practice Mode bot never fills human slots.

### Deep Dive — Bonus modules

- **1. Use an ORM for the database (Minor, 1 pt)**
  - **Subject and Evaluation requirements:** an ORM for the database, which is the whole requirement. The evaluation scores the database separately for a clear schema with well-defined relations that a member can explain.
  - **Implementation:** Prisma over PostgreSQL 16 with `prisma migrate dev`. The cheapest point on the list since the ORM was already the stack choice, but it does not replace the separate schema-design item.
- **2. Support for multiple languages (Minor, 1 pt)**
  - Implement i18n (internationalization) system.
  - At least 3 complete language translations.
  - Language switcher in the UI.
  - All user-facing text must be translatable.
    - **Subject and Evaluation requirements:** at least three languages, an i18n system, and a UI language switcher — three separate things, and the switcher is named explicitly. No dedicated evaluation item.
    - **Implementation:** English, Spanish and Italian across HUD, menus, lobby and settings, with a header switcher whose choice persists. Exactly three is the floor. RTL support is a different Minor we do not claim, so layouts stay LTR. Already half implemented.
- **3. Game customization options (Minor, 1 pt)**
  - Power-ups, attacks, or special abilities.
  - Different maps or themes.
  - Customizable game settings.
  - Default options must be available.
    - **Subject and Evaluation requirements:** power-ups, special abilities, themes/maps or customizable settings, with a base game required first. The subject asks for one of those categories, not all four.
    - **Implementation:** a lobby settings screen (bomb timer, blast radius, movement speed, power-up drop rates) plus a small power-up set. ~1–2 days.
- **4. Game statistics and match history (Minor, 1 pt)**
  - **Subject and Evaluation requirements:** track wins/losses, match history, progression and leaderboards. Requires a game module, which we have.
  - **Implementation:** `Match` and `MatchPlayer` already exist in the Prisma schema, so this is mostly presentation — aggregate W/L and win rate on the profile, paginated match history, an XP progression view and a leaderboard page. Those four items are the requirement; kills, self-destructs and bombs placed are our own addition. Bot matches are marked `vs Bot` so they do not pollute the human leaderboard.
- **5. Implement spectator mode for games (Minor, 1 pt)**
  - **Subject and Evaluation requirements:** real-time viewing of a game, with spectator chat explicitly optional, and it requires a base game.
  - **Implementation:** a read-only socket role plus a spectator view, covering the two implied cases — eliminated players, and users joining a match already in progress. Joining a running match requires a full snapshot on entry rather than only tick deltas, otherwise the spectator sees an empty board. Spectator chat is optional but cheap once the role exists.

### Extras — Built If Time Allows (0 points claimed) - DO NOT INCLUDE IN PLAN

_These are **not** claimed as modules. The bonus is already capped at 5 points, so implementing an extra adds no score. Their purpose is product value, plus **insurance**: if one of the five bonus minors fails validation during peer evaluation, an already-built extra can be claimed in its place. Only extras that are fully working should ever be listed in the README Modules section._

| Extra                                                  | Chapter | Points if claimed   | Effort    |
| ------------------------------------------------------ | :------ | :------------------ | :-------- |
| **Practice Mode — solo 1 vs 1 vs bot**                 | —       | **0 (not claimed)** | 1–2 days  |
| Game customization options (power-ups, lobby settings) | IV.6    | 1                   | 1–2 days  |
| Tournament system                                      | IV.6    | 1                   | 2–3 days  |
| Advanced chat features                                 | IV.6    | 1                   | 2–3 days  |
| Complete 2FA (TOTP)                                    | IV.3    | 1                   | ~1 day    |
| Remote authentication with OAuth 2.0                   | IV.3    | 1                   | ~2 days   |
| Gamification (subject requires ≥3 sub-systems)         | IV.6    | 1                   | ~1 week   |
| Advanced permissions system (RBAC)                     | IV.3    | 2                   | 1–2 weeks |
| Public API with secured API key                        | IV.1    | 2                   | ~1 week   |

Each extra below follows the same template as the claimed modules, so the cost is never guessed:

- **1. Custom-made design system, 10+ reusable components (Minor, 1 pt)**
  - **Subject and Evaluation requirements:** a proper colour palette, typography and icons, with a minimum of ten reusable components. The separate styling checklist item requires a CSS framework and rejects plain CSS on its own.
  - **Implementation:** a documented TailwindCSS token layer (palette, type scale, spacing, icon set) plus at least ten reusable components listed by name in the README. Tailwind alone satisfies the styling item but not this module; the evaluator has to be able to count the components.
- **2. Tournament system (Minor, 1 pt)**
  - **Subject and Evaluation requirements:** matchup brackets, matchmaking and registration, with a base game required first. Registration is a named requirement, so a bracket that only accepts players already in a lobby falls short.
  - **Implementation:** an 8-player knockout feeding a 4-player final, reusing the matchmaking flow we already build. ~2–3 days.
- **3. Advanced chat features (Minor, 1 pt)**
  - **Subject and Evaluation requirements:** blocking, direct game invites, notifications, profile links, history persistence and typing indicators, and it explicitly requires basic chat first. The list is illustrative rather than a six-item checklist.
  - **Implementation:** the dependency is already satisfied by module 3, and the two cheapest and most visible in a demo are history persistence and typing indicators. ~2–3 days.
- **4. Complete 2FA (Minor, 1 pt)**
  - **Subject and Evaluation requirements:** a complete Two-Factor Authentication system. "Complete" implies enrolment, verification, recovery codes and the ability to disable it, not just a code box at login.
  - **Implementation:** TOTP with `otplib`, plugging into the existing login pipeline; `.env` already carries the secret. ~1 day.
- **5. Remote authentication with OAuth 2.0 (Minor, 1 pt)**
  - **Subject and Evaluation requirements:** OAuth 2.0 with a provider such as Google, GitHub or 42.
  - **Implementation:** `.env.example` already carries 42 and GitHub credentials. The friction is not the OAuth flow but the callback URI behind the HTTPS reverse proxy, plus linking an OAuth identity to an existing local account instead of creating a duplicate. ~2 days.
- **6. Gamification (Minor, 1 pt)**
  - **Subject and Evaluation requirements:** at least three of achievements, badges, leaderboards, XP/levels, daily challenges or rewards. This is the **only Minor in the subject that specifies a minimum quantity**, which makes it the worst work-per-point of the extras.
  - **Implementation:** achievements, XP/levels and daily challenges, skipping badges and rewards. ~1 week.
- **7. Advanced permissions system (Major, 2 pts)**
  - **Subject and Evaluation requirements:** user CRUD, role management across admin/user/guest/moderator, and role-based views and actions.
  - **Implementation:** the cheapest Major upgrade available to us, because it reuses module 4's `AuthGuard` by adding a `RolesGuard` and a `@Roles()` decorator over existing routes. It must be enforced on the backend, not merely hidden in the UI. ~1–2 weeks.
- **8. Public API with secured API key (Major, 2 pts)**
  - **Subject and Evaluation requirements:** a secured API key, rate limiting, documentation, and at least 5 endpoints spanning GET, POST, PUT and DELETE. These are four separate requirements, and the endpoint count alone is not enough.
  - **Implementation:** a separate documented API surface with per-key rate limiting; this is where the module is usually lost, not in the endpoint count. ~1 week.

#### Practice Mode — the 1 vs 1 bot (0 points, deliberately not claimed)

The nearest entry in the subject is the _AI Opponent_ Major, which asks for a challenging, human-like and explainable opponent. A heuristic bot is none of those things, and the bonus is already full, so this is **not** claimed — not as a module, and not as a Module of Choice. It is documented in the README under Features, never under Modules.

What it actually buys us:

- **Evaluation insurance.** An evaluator can open the app alone and play within seconds, which demonstrates module 5 (rules and win/loss conditions) without needing three teammates or three machines.
- **Development and demo access** for a single person, plus real gameplay screenshots and recordings for the README.

> **Hard rule:** human lobbies are never auto-filled with bots. Practice Mode is a separate, explicitly labelled queue and room; in a ranked 4-human lobby, empty slots stay empty. Filling human lobbies with bots would make _Multiplayer 3+_ and _Remote players_ look untrue and cost 4 points.

The bot is an **input producer**, not a privileged player: it emits the same `move` / `placeBomb` events as a human client and goes through the identical collision and bomb validation. It never teleports and never walks through walls — otherwise it reads as a cheating bot and undermines the "fair mechanics" claim of module 7.

Synergies with the claimed bonus modules: it makes spectator mode easy to demonstrate (watch the bot play), and its matches are stored with a `vs Bot` marker so they do not pollute the human leaderboard.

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
- **Migration Workflow:** `prisma migrate dev`

### Infrastructure & Security

- **Container Orchestration:** Docker Compose
- **Reverse Proxy:** Nginx (acting as SSL termination for HTTPS and WebSocket reverse proxy)
- **Authentication Flow:** JWT stored in HTTP-only, SameSite Cookies
- **Password Encryption:** Argon2id
