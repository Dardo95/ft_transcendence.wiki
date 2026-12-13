### Suggestion 1: "Create an API for client-server connections. Easy to do."

- **Verdict: Fully Recommended (and standard practice)**
- **Why:** Avoid scattering raw `fetch()` or Axios calls with hardcoded URLs across React components.
- **Status: Implemented.** `frontend/src/lib/api.ts` exposes `apiFetch()` (native `fetch`, base URL from `VITE_API_URL` or `/api`, `credentials: 'include'`, shared error handling). Domain calls live in each feature's `service/` folder (e.g. `features/auth/service/authService.ts`).

### Suggestion 2: "Use TypeORM if you use TypeScript (instead of Prisma)."

- **Verdict: Not Recommended (stick with Prisma)**
- **Why:** Prisma already provides TypeScript type safety, generated client types, and the project schema is already built around it. Replacing it with TypeORM would add migration work without an architectural benefit.

### Suggestion 3: "Use pnpm instead of npm for cybersecurity."

- **Status: Implemented.** Backend and frontend use `pnpm install --frozen-lockfile`.
- Obsolete npm lockfiles were removed and ignored.
- Docker build manifests include the pnpm workspace configuration required by pnpm (the project uses pnpm 12.5.1).
- Local `.env`, certificates, dependencies, and build output are excluded from the repository.
