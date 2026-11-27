# 🔌 REST API

Reference of every HTTP endpoint exposed by the backend (`backend/src/**/*.controller.ts`).
Real-time events (chat, lobby, game) go through Socket.IO and are documented in [[SOCKET_EVENTS]]. How Socket.IO is set up is explained in [[GUIDE_SOCKET]].

## General rules

- **Base URL:** `https://<host>:8443/api` (dev mode: `http://<host>:5173/api`, proxied by Vite).
- **Authentication:** an `access_token` cookie (`HttpOnly`, `SameSite=Lax`, `Secure` in production) set by register/login/Google. The browser sends it automatically on same-origin requests.
- 🔒 = requires the cookie. Without it the endpoint answers **401**.
- **Validation:** a global `ValidationPipe` (`whitelist` + `forbidNonWhitelisted`): unknown fields or invalid values answer **400**.
- **Error shape** (one format for every endpoint, global `HttpExceptionFilter`, `AUTH-B-14`, PR #144):
  ```json
  { "statusCode": 404, "error": "Not Found", "message": "User not found" }
  ```
  `message` is always a string: validation errors are joined with `; `. Unexpected errors are logged and answered as a generic **500** `Internal server error`. Socket errors use their own shape, see [[SOCKET_EVENTS]].

### Shared objects

**`UserPublic`**
```json
{ "id": 1, "username": "brivera", "xp": 0, "isOnline": true, "avatarUrl": null, "createdAt": "2026-11-12T18:00:00.000Z" }
```
**`UserPrivate`** = `UserPublic` + private fields (only ever returned for your own account):
```json
{ "...UserPublic": "...", "email": "brivera@example.com", "twoFaEnabled": false, "oauthProvider": null, "hasPassword": true }
```
`hasPassword` is `false` for Google-only accounts. `oauthProvider` is `"google"` or `null`. `twoFaEnabled` is always `false`: 2FA is discarded and the field will be removed (`CLEAN-01`, the 2FA part of `DB-13`).

**`Friendship`** (raw row)
```json
{ "id": 7, "requesterId": 1, "addresseeId": 2, "status": "PENDING", "createdAt": "..." }
```
`status` is `PENDING`, `ACCEPTED` or `BLOCKED`.

---

## Health

| Method | Route | Auth | Response |
|---|---|---|---|
| GET | `/api/health` | — | **200** `{ "status": "ok", "db": "up", "latencyMs": 3 }` · **503** if the database is down |

---

## Auth

| Method | Route | Auth | Body | Response |
|---|---|---|---|---|
| POST | `/api/auth/register` | — | `{ email, username, password }` | **201** `{ "message": "Registration successful" }` + cookie · **400** invalid data · **409** email or username taken |
| POST | `/api/auth/login` | — | `{ email, password }` | **200** `{ "message": "Login successful" }` + cookie · **401** `Invalid credentials` |
| POST | `/api/auth/logout` | 🔒 | — | **200** `{ "message": "Logout successful" }`, clears the cookie |
| GET | `/api/auth/session` | — | — | **200** always: `{ "user": UserPrivate }` with a valid cookie, `{ "user": null }` without one or if it expired |
| GET | `/api/auth/google` | — | — | **302** redirect to Google |
| GET | `/api/auth/google/callback` | — | query `code` (set by Google) | Sets the cookie and **302** to `/lobby` |

- `username`: 3–20 chars (`shared/src/username.ts`). `password`: 8–128 chars with at least one letter and one digit (`shared/src/password.ts`, PR #138). Emails are stored in lowercase.
- The JWT and the cookie last **24 h** by default (`JWT_EXPIRES_IN`). ⚠️ The cookie `maxAge` is fixed at 24 h, so changing `JWT_EXPIRES_IN` does not change it (`AUTH-B-18`).
- Planned (PR #146, `AUTH-B-11`): Nginx limits `POST /api/auth/login` and `/register` to 10 per minute per IP and answers **429** in the same error shape.
- Google login only works on the machine running the project (Google only accepts `localhost` redirects). After PR #85: a `state` check is added, errors redirect to `/login?error=oauth`, and visitors coming through the host IP are moved to `localhost` first.

---

## Users 🔒

| Method | Route | Body / Query | Response |
|---|---|---|---|
| GET | `/api/users/me` | — | **200** `UserPrivate` |
| PATCH | `/api/users/me` | `{ username?, email?, currentPassword? }` | **200** always, with `{ "outcome": ..., "user"?: UserPrivate }` (see below) · **400** wrong current password · **403** email of a Google-only account |
| PATCH | `/api/users/me/password` | `{ currentPassword, newPassword }` | **200** `{ "message": "Password updated" }` · **400** wrong current password, or new = current · **403** Google-only account (no password) |
| POST | `/api/users/me/avatar` | `multipart/form-data`, field `avatar` (PNG, JPEG or WebP, max 2 MB) | **200** `UserPrivate` with the new `avatarUrl` · **400** missing file or wrong type · **413** too large |
| GET | `/api/users` | `?q=` (max 20, case-insensitive) `&page=` (default 1) `&limit=` (default 20, max 50) | **200** `{ "data": UserPublic[], "total": 42, "page": 1, "limit": 20 }` |
| GET | `/api/users/me/active-game` | — | **200** `{ "gameId": "uuid" }` or `{ "gameId": null }`. Any mode, `PRACTICE` included (`GAME-B-19`, PR #124) |
| GET | `/api/users/:username` | — | **200** `UserPublic` · **404** |

- Avatars are served at `/api/uploads/avatars/<file>` (that is the value of `avatarUrl`).
- `PATCH /api/users/me` `outcome` values: `updated` (comes with `user`), `username_taken`, `email_taken`, `invalid_username`, `invalid_email`. Only the fields you send are changed.
- Changing the **email** requires `currentPassword`. Sending the same email as now needs no password.
- Changing the **username** re-issues the `access_token` cookie and updates the name on your live sockets, so chat, lobby and friends see the new name without logging in again.
- `newPassword` follows the register rule: 8–128 chars, at least one letter and one digit.

---

## Friends 🔒

| Method | Route | Body / Query | Response | Socket event (`/chat`) |
|---|---|---|---|---|
| POST | `/api/users/me/friend-requests` | `{ username }` | **200** always, with an `outcome` (see below) | `friend:incoming_request` → addressee (on `created`) · `friend:accepted` → the other user (on `accepted`) |
| GET | `/api/users/me/friend-requests` | `?type=incoming` (default) or `outgoing` | **200** `[{ id, createdAt, from: UserPublic }]` (incoming) or `[{ id, createdAt, to: UserPublic }]` (outgoing) · **400** other `type` | — |
| POST | `/api/users/me/friend-requests/:id/accept` | — | **201** `Friendship` (`ACCEPTED`) · **404** | `friend:accepted` → requester, `friend:updated` → you |
| POST | `/api/users/me/friend-requests/:id/reject` | — | **201** `{ message, requesterId, addresseeId }` · **404** | `friend:rejected` → requester |
| GET | `/api/users/me/friends` | — | **200** `UserPublic[]`, each with `status` (`online` / `offline` / `in_game`) and `currentGameId` (`string` or `null`) | — |
| DELETE | `/api/users/me/friends/:username` | — | **200** `{ message, requesterId, addresseeId }` · **404** | `friend:removed` → the other user |

- Sending a request never fails with an error code. The `outcome` tells what happened:
  - `created`: the request was made; the body also has the `Friendship` fields (`PENDING`).
  - `accepted`: the other user had already sent you a request, so it is accepted instead of creating a second row; the body has the `Friendship` fields (`ACCEPTED`) (`USER-B-17`, PR #135).
  - `not_found`: no user with that username.
  - `self`: you tried to add yourself.
  - `already_exists`: there is already a request or friendship; it comes with its `status`.
  - `blocked`: one of you blocked the other.
- Only the addressee can accept or reject a request.
- Online status changes are pushed as `friend:status` `{ userId, isOnline }` on the `/chat` namespace.

---

## Blocking 🔒

| Method | Route | Body | Response |
|---|---|---|---|
| GET | `/api/users/me/blocked` | — | **200** `BlockedUser[]`, newest first |
| POST | `/api/users/me/blocked` | `{ username }` | **201** `Friendship` (`BLOCKED`) · **404** · **409** yourself |
| DELETE | `/api/users/me/blocked/:username` | — | **200** `{ "message": "User unblocked" }` · **404** if there is no block made by you |

**`BlockedUser`**
```json
{ "id": 12, "createdAt": "...", "user": UserPublic }
```
`id` is the block's row id. The list only has the blocks **you** made: users who blocked you are not shown.

- Blocking replaces any existing friendship or request between both users.
- After PR #86: blocking someone who already blocked you answers **403** and does not touch their block.

---

## Stats 🔒

| Method | Route | Query | Response |
|---|---|---|---|
| GET | `/api/users/me/stats` | — | **200** `UserStats` |
| GET | `/api/users/:username/stats` | — | **200** `UserStats` · **404** |
| GET | `/api/users/me/matches` | `?page=` (default 1) `&limit=` (default 10, max 50) | **200** `{ data: MatchHistoryItem[], total, page, limit }` |

**`UserStats`**
```json
{ "userId": 1, "username": "brivera", "matches": 10, "wins": 4, "losses": 5, "draws": 1, "kills": 12, "score": 300, "winRate": 0.4, "xp": 120 }
```
**`MatchHistoryItem`**
```json
{
  "matchId": 3, "gameMode": "CLASSIC", "mapId": "map1",
  "createdAt": "...", "finishedAt": "...",
  "result": "WIN", "score": 100, "kills": 2, "position": 1,
  "players": [{ "username": "brivera", "result": "WIN", "isWinner": true, "score": 100, "kills": 2, "position": 1 }]
}
```
- `result` is `WIN`, `LOSS` or `DRAW` (PR #107). `isWinner` is kept for compatibility.
- Only `FINISHED` matches count. ⚠️ Games are not saved to the database, so stats and history only show seed data. Stats are **not claimed** as a module (team decision 2026-11-20) and the Stats page link is hidden (`FE-11`).

---

## Examples (browser console)

Open the app (`https://localhost:8443`), press **F12 → Console**, paste a block and press Enter.
They must run from the app's own page so the browser sends the session cookie.
If the browser blocks pasting the first time, type `allow pasting` (Chrome) and paste again.

### Quick helper (optional)

Paste it once per page load; it prints the status code and the body of every call.

```js
const api = async (path, method = 'GET', body) => {
  const res = await fetch(`/api${path}`, {
    method,
    headers: body ? { 'Content-Type': 'application/json' } : undefined,
    body: body ? JSON.stringify(body) : undefined,
  });
  const text = await res.text();
  let data;
  try { data = JSON.parse(text); } catch { data = text; }
  console.log(res.status, data);
  return data;
};
```

**Usage:** `api(path, method, body)`

- `path`: the route **without** `/api` (the helper adds it), e.g. `'/users/me'`.
- `method`: `'GET'` by default, so it can be omitted for reads.
- `body`: only for endpoints that receive JSON (register, login, friend requests, blocking).
- Each call prints the status code and the response, e.g. `200 { id: 1, username: 'brivera', … }`.

Pick the line you need; pasting the whole block runs every call.

```js
await api('/health');
await api('/users/me');
await api('/users?q=bri&limit=5');
await api('/users/me/friend-requests', 'POST', { username: 'ozamora-' });
await api('/users/me/friend-requests/7/accept', 'POST');
await api('/users/me/blocked/ozamora-', 'DELETE');
```

**Limitations:**

- Reloading the page removes the helper: paste it again.
- It only works on the app's own page (otherwise the session cookie is not sent).
- It cannot upload the avatar (that sends a file, not JSON) nor start Google login (that is a page navigation): use their own examples below.

### Health

```js
// Server and database status (no session needed)
await fetch('/api/health').then((r) => r.json());
```

### Auth

```js
// Register (also logs you in)
await fetch('/api/auth/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ email: 'test@example.com', username: 'tester', password: 'a-long-password' }),
}).then((r) => r.json());
```

```js
// Log in
await fetch('/api/auth/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ email: 'test@example.com', password: 'a-long-password' }),
}).then((r) => r.json());
```

```js
// Log out
await fetch('/api/auth/logout', { method: 'POST' }).then((r) => r.json());
```

```js
// Am I logged in? ({ user: null } if not)
await fetch('/api/auth/session').then((r) => r.json());
```

```js
// Google login (it is a page navigation, not a fetch)
window.location.href = '/api/auth/google';
```

```js
// Validation error example: answers 400 with the list of problems
await fetch('/api/auth/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ email: 'not-an-email', username: 'x', password: '123' }),
}).then((r) => r.json());
```

### Users

```js
// Who am I? (includes your email)
await fetch('/api/users/me').then((r) => r.json());
```

```js
// Change your username (check "outcome" in the answer)
await fetch('/api/users/me', {
  method: 'PATCH',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ username: 'new_name' }),
}).then((r) => r.json());
```

```js
// Change your email (needs your current password)
await fetch('/api/users/me', {
  method: 'PATCH',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ email: 'new@example.com', currentPassword: 'a-long-password' }),
}).then((r) => r.json());
```

```js
// Change your password
await fetch('/api/users/me/password', {
  method: 'PATCH',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ currentPassword: 'a-long-password', newPassword: 'another-long-password' }),
}).then((r) => r.json());
```

```js
// Public profile of a user
await fetch('/api/users/brivera').then((r) => r.json());
```

```js
// Search users: contains "bri", page 1, 5 results
await fetch('/api/users?q=bri&page=1&limit=5').then((r) => r.json());
```

```js
// List all users, paginated (no search text)
await fetch('/api/users?page=1&limit=20').then((r) => r.json());
```

```js
// Upload an avatar: opens a file picker and uploads the chosen image
const input = Object.assign(document.createElement('input'), {
  type: 'file',
  accept: 'image/png,image/jpeg,image/webp',
});
input.onchange = async () => {
  const form = new FormData();
  form.append('avatar', input.files[0]);
  console.log(await fetch('/api/users/me/avatar', { method: 'POST', body: form }).then((r) => r.json()));
};
input.click();
```

### Friends

```js
// Send a friend request (always 200: look at "outcome", "created" means it worked)
await fetch('/api/users/me/friend-requests', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ username: 'ozamora-' }),
}).then((r) => r.json());
```

```js
// Requests you received
await fetch('/api/users/me/friend-requests?type=incoming').then((r) => r.json());
```

```js
// Requests you sent
await fetch('/api/users/me/friend-requests?type=outgoing').then((r) => r.json());
```

```js
// Accept a request (replace 7 with an id from the incoming list)
await fetch('/api/users/me/friend-requests/7/accept', { method: 'POST' }).then((r) => r.json());
```

```js
// Reject a request (replace 7 with an id from the incoming list)
await fetch('/api/users/me/friend-requests/7/reject', { method: 'POST' }).then((r) => r.json());
```

```js
// Your friends, with online / offline / in_game status
await fetch('/api/users/me/friends').then((r) => r.json());
```

```js
// Remove a friend
await fetch('/api/users/me/friends/ozamora-', { method: 'DELETE' }).then((r) => r.json());
```

### Blocking

```js
// Users you blocked
await fetch('/api/users/me/blocked').then((r) => r.json());
```

```js
// Block a user (201 if it worked)
await fetch('/api/users/me/blocked', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ username: 'ozamora-' }),
}).then((r) => r.status);
```

```js
// Unblock a user (200 if it worked, 404 if you had not blocked them)
await fetch('/api/users/me/blocked/ozamora-', { method: 'DELETE' }).then((r) => r.status);
```

### Stats

```js
// Your stats
await fetch('/api/users/me/stats').then((r) => r.json());
```

```js
// Another user's stats
await fetch('/api/users/brivera/stats').then((r) => r.json());
```

```js
// Your match history, page 1, 10 per page
await fetch('/api/users/me/matches?page=1&limit=10').then((r) => r.json());
```

### Absolute URLs (`make dev` vs. `make`)

The examples above use relative `/api/...` paths, which is the recommended form: the browser resolves them against the page you are on, so the same block works under both stacks. A script or a console on another page needs the full address:

| Stack | Command | API base URL |
|---|---|---|
| Development | `make dev` | `http://localhost:5173/api` (Vite proxies `/api` to the backend) |
| Production-like | `make` | `https://localhost:8443/api` (Nginx → backend) |

Add `credentials: 'include'` so the `access_token` cookie is sent and stored; it is required when the page and the API are not the same origin and harmless otherwise. Run the calls **in order**: the cookie set by register/login is what makes `/users/me` and logout work — before logging in, `/users/me` answers **401**.

```js
const base = 'https://localhost:8443/api'; // `make`
// const base = 'http://localhost:5173/api'; // `make dev`

// 1. Register (also logs you in)
await fetch(`${base}/auth/register`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  credentials: 'include',
  body: JSON.stringify({ email: 'test@example.com', username: 'tester', password: 'a-long-password' }),
})
  .then((res) => res.json())
  .then((data) => console.log('Register:', data))
  .catch((err) => console.error('Register error:', err));

// 2. Log in
await fetch(`${base}/auth/login`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  credentials: 'include',
  body: JSON.stringify({ email: 'test@example.com', password: 'a-long-password' }),
})
  .then((res) => res.json())
  .then((data) => console.log('Login:', data))
  .catch((err) => console.error('Login error:', err));

// 3. Who am I? (needs the cookie set by 1 or 2)
await fetch(`${base}/users/me`, {
  method: 'GET',
  headers: { 'Content-Type': 'application/json' },
  credentials: 'include',
})
  .then((res) => res.json())
  .then((data) => console.log('Authenticated user:', data))
  .catch((err) => console.error('Users me error:', err));

// 4. Log out
await fetch(`${base}/auth/logout`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  credentials: 'include',
})
  .then((res) => res.json())
  .then((data) => console.log('Logout:', data))
  .catch((err) => console.error('Logout error:', err));
```

- Under `make`, open `https://localhost:8443` first and accept the self-signed certificate, or `fetch` fails before reaching the API.
- CORS is not enabled on the backend: these absolute URLs only work from a page served by the same stack (5173 for dev, 8443 for `make`).
- The demo account is created by the Prisma seed (`backend/prisma/seed.mjs`); use its credentials there instead of copying them into this page.
