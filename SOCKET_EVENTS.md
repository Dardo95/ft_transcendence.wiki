# ⚡ Socket.IO events

Reference of every real-time event exposed by the backend (`backend/src/chat/chat.gateway.ts`, `backend/src/game/game.gateway.ts`).
REST endpoints are in [[API]]. How Socket.IO is wired in this project is explained in [[GUIDE_SOCKET]].

## General rules

- **Two namespaces**, each with its own socket on the client (`frontend/src/lib/socket.ts`):
  - `/chat`: presence, friends, lobby and global chat.
  - `/game`: matchmaking and the match itself.
- **Transport:** `wss://<host>:8443/socket.io/` through Nginx (dev mode: `http://<host>:5173`, proxied by Vite). Both sockets are created with `withCredentials: true` and `autoConnect: false`; `useSocketStore.connect()` opens them.
- **Authentication:** the `access_token` cookie is read in the handshake by a namespace middleware (`WsJwtAuthService`). Without a valid cookie the connection is refused with `connect_error` → `Unauthorized`. The verified user is stored in `socket.data.user` (`{ id, username }`).
- **One `/chat` socket per user** (`SocketRegistryService`): a new `/chat` connection replaces the previous one, which receives `session:replaced` and is disconnected. On the client, `useSocketStore` sets `sessionReplaced` and `SessionReplacedOverlay` covers the page with a "reload" button. `/game` does not use the registry: a user may have several `/game` sockets. ⚠️ The team decided to allow several tabs; this is not implemented yet (see `RT-05` / `AUTH-B-15` in [[TO-DO]]).
- **Rooms** used by the server:
  - `user:<userId>`: personal room on `/chat` (invitations, friend notifications).
  - `lobby:<lobbyId>`: members of a lobby on `/chat`.
  - `match:<gameId>`: players and spectators of a match on `/game`.
- **Errors** (one format, `AUTH-B-14`, PR #144): any handler error on `/chat` or `/game` arrives as `exception` `{ status: 'error', event, message }`, where `event` is the message that failed (e.g. `chat:send`). Unexpected errors are logged and sent as `Internal server error`.
  - Lobby actions still answer `lobby:error` `{ event, message }`, which the lobby UI shows.
  - Rejected game input arrives as `game:inputRejected` instead (see Input).
  - ⚠️ The client does not listen to `exception` on `/chat` yet, so chat errors are silent (`CHAT-F-07`).
- Payloads from the client are plain objects. Wrong shapes are rejected, never crash the gateway.

---

## `/chat` namespace

### On connect / disconnect (server → client)

| Event | Sent to | Payload | When |
|---|---|---|---|
| `chat:system` | everyone on `/chat` | `{ id, type: 'user_joined' \| 'user_left', username, timestamp }` | A user connects or disconnects |
| `friend:status` | each accepted friend (`user:<friendId>`) and yourself | `{ userId, isOnline }` | You connect, disconnect, rename, or a match you play starts or ends |
| `session:replaced` | the old socket | `{ reason: 'another-window' }` | The same user opened a new connection; the old socket is disconnected right after |
| `lobby:updated` | your old lobby (`lobby:<id>`) | `LobbySnapshot` | You disconnect while in a lobby with others |

- The lobby is left only after a short **grace period** (`PRESENCE_DISCONNECT_GRACE_MS`): a quick reload (F5) keeps you in your group.

- On connect the server sets `User.isOnline = true` and joins you to `user:<id>`. On disconnect it sets `isOnline = false` and you leave your lobby.
- `friend:status` is a "something changed" signal: the client reloads `GET /api/users/me/friends` to get the real `online` / `offline` / `in_game` status.

### Friends (server → client, triggered by REST)

These are emitted on `/chat` to `user:<id>` when the matching REST call succeeds (see [[API]] (section Friends)).

| Event | Sent to | Payload | Triggered by |
|---|---|---|---|
| `friend:incoming_request` | the addressee | the request result (`outcome: 'created'` + `Friendship` fields) | `POST /api/users/me/friend-requests` |
| `friend:accepted` | the requester | `Friendship` (`ACCEPTED`) | `POST /api/users/me/friend-requests/:id/accept` |
| `friend:updated` | the addressee (you) | `Friendship` (`ACCEPTED`) | same as above |
| `friend:rejected` | the requester | `{ message, requesterId, addresseeId }` | `POST /api/users/me/friend-requests/:id/reject` |
| `friend:removed` | the other user | `{ message, requesterId, addresseeId }` | `DELETE /api/users/me/friends/:username` |

### Lobby

A lobby is an in-memory group (max 4) with a host. Every user always has one: if you are not in a group, the server creates a solo lobby for you.

**`LobbySnapshot`**
```json
{
  "id": "uuid", "hostUserId": 1, "createdAt": "...",
  "config": {
    "mode": "PUBLIC", "mapId": "map3",
    "settings": { "initialBombs": 1, "initialSpeed": 1, "initialBlastRadius": 1, "fuseTime": 3, "powerUpDropRate": 60, "matchDurationSeconds": 150 }
  },
  "members": [{ "userId": 1, "username": "brivera", "joinedAt": "...", "color": "blue", "isHost": true }]
}
```
**`LobbyInvitationView`**
```json
{ "id": "uuid", "lobbyId": "uuid", "inviterUserId": 1, "inviterUsername": "brivera", "createdAt": "...", "expiresAt": "..." }
```
Invitations expire after 5 minutes.

| Client emits | Payload | Server answers | Others notified | Errors (`lobby:error`) |
|---|---|---|---|---|
| `lobby:sync` | — | `lobby:state` `{ lobby: LobbySnapshot, invitations: LobbyInvitationView[] }` | — | — |
| `lobby:create` | — | `lobby:created` `LobbySnapshot` | — | — |
| `lobby:invite` | `{ username }` | `lobby:invitationSent` `{ lobbyId, username }` | invitee: `lobby:invitation` `LobbyInvitationView` | username required · user not found · not an accepted friend · only the host can invite · cannot invite yourself · invitee already in a group · lobby full · invitation already exists |
| `lobby:accept` | `{ invitationId }` | `lobby:joined` `LobbySnapshot` | new lobby: `lobby:updated` | invitation id required · invitation not found · lobby no longer exists · lobby full |
| `lobby:reject` | `{ invitationId }` | `lobby:invitationRejected` `{ invitationId }` | — | invitation id required · invitation not found |
| `lobby:leave` | — | `lobby:left` `{ lobbyId }`, then `lobby:state` with your new solo lobby | old lobby: `lobby:updated` | — |
| `lobby:setColor` | `{ color: 'blue' \| 'green' \| 'red' \| 'yellow' }` | — | lobby: `lobby:updated` | invalid character color · not in a lobby · color is already taken |
| `lobby:setConfig` | `{ mode?, mapId?, settings? }` (host only) | — | lobby: `lobby:updated` | not in a lobby · only the host can update group settings · invalid lobby configuration · invalid game mode · invalid map selected · invalid settings |

- `lobby:sync` is what the lobby page sends on load. `lobby:create` returns the same lobby if you already have one.
- `lobby:invite` matches the username without case (`Raul` finds `raul`, PR #131).
- Only the host can launch a `PRIVATE` match (PR #131).
- `lobby:left` goes only to the user who leaves (PR #131); the others get `lobby:updated`.
- When the host leaves, another member becomes host (`lobby:updated` shows the new `hostUserId`).
- Any change in the members of a lobby that is searching a public match cancels that search (see `game:matchmakingStatus` `CANCELLED`).

### Global chat

| Client emits | Payload | Server answers | Errors |
|---|---|---|---|
| `chat:send` | `{ text }` | `chat:message` to **everyone** on `/chat`: `{ id, senderId, sender, avatarUrl, text, timestamp }` | sent as `exception` (event `chat:send`): text empty or longer than 500 chars · more than one message every 500 ms |

- Messages are **not stored**: a client only sees messages sent while it is connected.
- `sender` and `senderId` come from the verified socket identity, never from the payload. `avatarUrl` is read from the database (or `null`).
- The global chat is shown in the lobby only, not during a match. Blocking a user does not hide their messages: the global chat is public.
- Rate limit (`CHAT-B-06`, PR #144): one message every 500 ms per user. The limiter forgets the user when they go offline.

---

## `/game` namespace

### Matchmaking

| Client emits | Payload | Server answers |
|---|---|---|
| `game:matchmaking` | `{ mapId, mode: 'PUBLIC' \| 'PRIVATE' \| 'PRACTICE', settings? }` | `game:matchmakingStatus` (see below) |
| `game:cancelMatchmaking` | — | `game:matchmakingCancelled` `{ cancelled: boolean }` |

**`settings`** (`GameSettings`, optional, ignored in `PUBLIC`): `{ initialBombs: 1–5, initialSpeed: 1–8, initialBlastRadius: 1–8, fuseTime: 1–5, powerUpDropRate: 0–100 (step 10), matchDurationSeconds: 30–300 (step 30) }` (integers; `fuseTime` and `matchDurationSeconds` in seconds). Missing fields take `DEFAULT_GAME_SETTINGS`.

**Modes**

- `PUBLIC`: your whole lobby joins a queue for that map. When at least 2 players are queued a **15 s countdown** starts; up to 4 players go into the match. Always uses the server defaults.
- `PRIVATE`: starts at once with the members of your lobby (2–4 players).
- `PRACTICE`: starts at once, you against a **static training dummy** (a bot player that never moves). This is a team decision, not a missing feature (`AI-01`).

**`game:matchmakingStatus`**

- `PUBLIC`: `{ mode: 'PUBLIC', status: 'SEARCHING' | 'COUNTDOWN' | 'CANCELLED', queueId, lobbyId, playerCount, playersInCurrentMatch, countdownEndsAt? }`. Sent to the caller and to every member of the lobby whenever the queue changes.
- `PRIVATE` / `PRACTICE`: `{ mode, status: 'CREATED', gameId }`, sent to the caller only.

**Errors** (`exception`): invalid request or settings · unknown map · unsupported mode · not in a lobby · lobby already searching on another map · private match without 2–4 players · a player already has an active game.

### Match found / join

| Event | Direction | Payload | Notes |
|---|---|---|---|
| `game:found` | server → each player | `{ gameId, mode, playerId, snapshot: GameSnapshot }` | Sent when a match is created. The server already joined every connected player socket to `match:<gameId>` |
| `game:join` | client → server | `{ gameId, spectator?: boolean }` | Join (or re-join after a reload) a match. Players must be participants; anyone authenticated can join with `spectator: true` |
| `game:joined` | server → you | `{ gameId, spectator, snapshot: GameSnapshot }` | Full state, so a late spectator or a reconnected player sees the whole board at once |
| `game:playerJoined` | server → `match:<gameId>` | `{ gameId, userId, username }` | A player (not a spectator) joined |
| `game:playerReconnected` | server → `match:<gameId>` | `{ gameId, userId, username }` | A disconnected player joined again within the grace period |

`game:join` errors (`exception`): no game id · game not found or already finished · you are not an active participant (not in the match, or already eliminated) without `spectator`.

### Leaving, disconnecting and reconnecting (PR #116)

| Event | Direction | Payload | When |
|---|---|---|---|
| `game:abandon` | client → server | — | The player presses Leave. They are **eliminated at once**. Their other tabs in that match become spectators. A spectator only leaves their own view |
| `game:playerAbandoned` | server → `match:<gameId>` | `{ gameId, userId }` | Right after a `game:abandon` |
| `game:playerDisconnected` | server → `match:<gameId>` | `{ gameId, userId, graceMs }` | The player's **last** player socket in that match disconnected (or joined another match). Their movement is stopped and a grace period starts (`GAME_DISCONNECT_GRACE_MS`, default 30 s) |
| `game:playerLeft` | server → `match:<gameId>` | `{ gameId, userId }` | The player is out: after `game:abandon`, or when the grace period ends without a rejoin |

- Closing one tab while another tab of the same user still plays does not start the grace period.
- An eliminated player is free to start or join another match.
- "My active game" is REST: `GET /api/users/me/active-game` (see [[API]]).

### Input

| Client emits `game:input` | Effect |
|---|---|
| `{ action: 'movement', input: { up, down, left, right } }` | Sets the direction currently held (all four booleans required, **at most one `true`**). This is what the client sends |
| `{ action: 'move', direction: 'up' \| 'down' \| 'left' \| 'right' }` | Legacy: one direction held |
| `{ action: 'stop' }` | Releases all directions |
| `{ action: 'place-bomb' }` | Places a bomb on your tile (`place-pot` is an accepted legacy name) |

- On success, `place-bomb` answers `game:bombPlaced` `{ success: true, bombId, position, detonateAtMs }` to you only. Everyone sees the bomb in the next `game:state`.
- A refused input answers `game:inputRejected` `{ action: 'movement' | 'place-bomb', reason }`. `reason` is one of `PLAYER_NOT_FOUND`, `PLAYER_DEAD`, `GAME_NOT_RUNNING`, `BOT_CONTROLLED`, `INVALID_MOVEMENT` (more than one direction at once), `BLOCKED_TERRAIN`, `BOMB_ALREADY_PRESENT`, `BOMB_CAPACITY_REACHED`, `INVALID_BOMB_ID`, `INVALID_TIME`.
- Errors (`exception`): not joined to a game · game not active · not a participant (spectators cannot send input) · invalid input shape.
- **No diagonals** (PR #107): the client keeps only the **last key pressed** (`keyboard.ts`), and the server rejects any input with more than one direction (`INVALID_MOVEMENT`) and never moves diagonally.

### Match state (server → `match:<gameId>`)

| Event | Payload | When |
|---|---|---|
| `game:state` | `GameSnapshot` | Every tick (20 per second) |
| `game:started` | `{ gameId, snapshot }` | The 3 s countdown ended (`COUNTDOWN` → `RUNNING`) |
| `game:finished` | `{ gameId, winnerId: string \| null, snapshot }` | One player or none left alive. `winnerId: null` is a draw |

**`GameSnapshot`** (`shared/src/game.ts`)
```json
{
  "gameId": "uuid", "mode": "PUBLIC", "status": "RUNNING",
  "serverNowMs": 123000, "elapsedMs": 12000,
  "board": { "width": 13, "height": 11, "tiles": [ ["INDESTRUCTIBLE", "FLOOR", "DESTRUCTIBLE"] ] },
  "players": [{ "id": "1", "displayName": "brivera", "isBot": false, "position": { "x": 1.5, "y": 1.5 },
                "alive": true, "bombCapacity": 1, "blastRadius": 2, "speed": 4 }],
  "bombs": [{ "id": "uuid", "ownerId": "1", "position": { "x": 3, "y": 1 }, "detonateAt": 123456, "blastRadius": 2 }],
  "explosions": [{ "id": "uuid", "cells": [{ "x": 3, "y": 1 }], "expiresAt": 123956 }],
  "powerUps": [{ "id": "uuid", "type": "EXTRA_BOMB", "position": { "x": 5, "y": 3 } }],
  "winnerId": null
}
```
- `status`: `COUNTDOWN` · `RUNNING` · `OVERTIME` · `FINISHED`. `powerUps[].type`: `EXTRA_BOMB` · `BLAST_RADIUS` · `SPEED`.
- Player `id` is the user id as a string (bots have their own id). Positions are in tiles; players move continuously, bombs sit on whole tiles.
- `serverNowMs` is the server's monotonic clock when the snapshot was emitted. `detonateAt` / `expiresAt` are in that same clock, so the client maps them to its own scene clock (which starts at 0) with `serverNowMs - scene.timeMs` before animating the fuse and the flames (`frontend/src/features/game/engine/sceneClock.ts`).
- **Sudden death** (`GAME-B-09`, PR #109): when `matchDurationMs` (90 s, `shared/src/defaults.ts`) runs out the status goes to `OVERTIME`. After 1 s, the board closes one tile every 250 ms in a clockwise spiral toward the centre (`INDESTRUCTIBLE` tiles in `board`). A closing tile kills the player on it and removes bombs, power-ups and flames there. If everyone dies at once it is a draw.
- Results are not saved to the database (`GAME-B-13`, extra).
- Planned (`GAME-B-21`): send speed, bombs and blast radius as integer levels (1, 2, 3…).

---

## Not implemented yet

Still planned in the [[TO-DO]]: one session per browser, several tabs allowed (`AUTH-B-15` / `RT-05`, under discussion), stats as levels in the snapshot (`GAME-B-21`) and an input sequence number for client-side movement correction (`GAME-F-27`, on hold).

Discarded by the team (no event will exist): private messages (`CHAT-B-03`), typing indicator (`CHAT-B-05`), `ping` / `pong` latency (`RT-04`), ready / unready in the lobby.
