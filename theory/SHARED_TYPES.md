# Tipos compartidos (`@transcendence/shared`)

Este documento es el ADR de `SHR-01`: define qué tipos viven en el paquete compartido `shared/` y cuáles se quedan en el backend o en el frontend.

_Actualizado el 2026-11-27 para que coincida con `shared/src` en `main`. Si cambias un tipo de `shared/`, actualiza esta página y [[SOCKET_EVENTS]] / [[API]]._

---

## 1. Regla de oro

- **SÍ va en `shared/`:** todo dato que **cruza la red** y que leen los dos lados: cuerpos y respuestas REST que usa el front, snapshots del juego que emite el servidor por Socket.IO, enums de dominio público. También las **reglas y constantes** que deben ser iguales en los dos lados (username, contraseña, valores del juego) y la lógica pura que comparten el motor y la demo (muerte súbita).
- **NO va en `shared/`:** modelos de Prisma con campos sensibles, estado interno del servidor (motor, bucle, colas de matchmaking), secretos, y estado de interfaz (hooks de React, objetos de Pixi.js).
- **Por qué un paquete local y no tipos copiados:** un solo origen de verdad. Si el backend cambia un campo, el front deja de compilar en vez de fallar en tiempo de ejecución. `shared/` se compila a `dist/` antes que backend y frontend (hooks `prebuild` y modo `--watch` en dev).

---

## 2. Qué hay hoy en `shared/src`

```text
shared/
├── package.json
├── tsconfig.json
└── src/
    ├── index.ts     # Re-exporta todo lo de abajo
    ├── auth.ts      # Credenciales y respuesta de auth
    ├── users.ts     # Usuario público/privado, perfil, contraseña y bloqueos
    ├── username.ts  # Regla de username: 3–20, sin espacios (PR #115)
    ├── password.ts  # Regla de contraseña: 8–128, letra + número (PR #138)
    ├── game.ts      # Modos, ajustes y snapshots del juego
    ├── defaults.ts  # GAME_DEFAULTS: tick, duraciones, mecha, stats y límites
    └── overtime.ts  # Espiral de muerte súbita, PLAYER_HALF_SIZE y overlapsTile
```

⏳ Planeado en el [[TO-DO]] (Bloque 6): tiempos y límites comunes (`SHR-09`), `PLAYER_HALF_SIZE` y las colisiones en su propio archivo (`SHR-10`) y la lógica del motor que usará también la demo (`GAME-B-25`).

No existen `lobby.ts`, `chat.ts`, `stats.ts` ni `socket-events.ts`: los payloads de lobby y chat son objetos pequeños tipados en cada lado, y los eventos están documentados en [[SOCKET_EVENTS]] en vez de en una interfaz `ServerToClientEvents`.

### 2.1. `auth.ts`

| Tipo | Uso |
| :--- | :-- |
| `AuthCredentials` | `{ email, password, username? }`: cuerpo de login y registro |
| `AuthResponse` | `{ user: UserPrivate }` |

### 2.2. `users.ts`

| Tipo | Uso |
| :--- | :-- |
| `UserPublic` | `{ id, username, xp, isOnline, avatarUrl, createdAt }`: lo que ve cualquiera. **Nunca** lleva email |
| `UserPrivate` | `UserPublic` + `email`, `twoFaEnabled` (se eliminará, 2FA descartado), `oauthProvider`, `hasPassword` |
| `UpdateProfileInput` / `UpdateProfileOutcome` / `UpdateProfileResponse` | `PATCH /api/users/me` (`200` + `outcome`) |
| `ChangePasswordInput` / `ChangePasswordResponse` | `PATCH /api/users/me/password` |
| `BlockedUser` | `{ id, createdAt, user: UserPublic }` de `GET /api/users/me/blocked` |

### 2.3. Reglas y constantes

| Archivo | Exporta |
| :------ | :------ |
| `username.ts` | `USERNAME_MIN_LENGTH` (3), `USERNAME_MAX_LENGTH` (20), `USERNAME_REGEX`, `isValidUsernameFormat()` |
| `password.ts` | `PASSWORD_MIN_LENGTH` (8), `PASSWORD_MAX_LENGTH` (128), `PASSWORD_REGEX`, `isValidPasswordFormat()` |
| `defaults.ts` | `GAME_DEFAULTS`: 20 Hz, cuenta atrás 3 s, partida 90 s, muerte súbita (1 s + 250 ms por casilla), mecha 2.5 s, explosión 500 ms, bombas 1/5, alcance 1/8, velocidad 4/7 (+0.5), power-ups 35 % |
| `overtime.ts` | `createOvertimeSpiral()`, `pickOvertimeCorner()`, `PLAYER_HALF_SIZE` (0.3), `overlapsTile()` |

### 2.4. `game.ts`

| Tipo | Valores / forma |
| :--- | :-------------- |
| `GameMode` | `'PUBLIC' \| 'PRIVATE' \| 'PRACTICE'` |
| `GameStatus` | `'COUNTDOWN' \| 'RUNNING' \| 'OVERTIME' \| 'FINISHED'` (`OVERTIME` es la muerte súbita, `GAME-B-09`) |
| `TerrainType` | `'FLOOR' \| 'DESTRUCTIBLE' \| 'INDESTRUCTIBLE'` |
| `PowerUpType` | `'EXTRA_BOMB' \| 'BLAST_RADIUS' \| 'SPEED'` |
| `Direction` | `'UP' \| 'DOWN' \| 'LEFT' \| 'RIGHT'` |
| `GameSettings` | `{ initialBombs, initialSpeed, fuseTime }` (`fuseTime` en segundos) |
| `MatchmakingRequest` | `{ mapId, mode, settings? }` |
| `MovementInput` | `{ up, down, left, right }`: como mucho uno a `true` (sin diagonales) |
| `GameSnapshot` | `{ gameId, mode, status, serverNowMs, elapsedMs, board, players, bombs, explosions, powerUps, winnerId }` |
| `GamePlayerSnapshot`, `BoardSnapshot`, `BombSnapshot`, `ExplosionSnapshot`, `PowerUpSnapshot`, `Position`, `WorldPosition` | Piezas del snapshot (ver el ejemplo JSON en [[SOCKET_EVENTS]]) |

---

## 3. Qué NO está en `shared/` (y dónde vive)

| Dato | Dónde | Por qué |
| :--- | :---- | :------ |
| Hash de la contraseña (`password` en Prisma) | `backend/` (Prisma) | **Seguridad**: nunca cruza la red |
| DTOs con `class-validator` (`RegisterDto`, `LoginDto`, `UpdateProfileDto`…) | `backend/src/**/dto/` | Los decoradores son de NestJS; las **reglas** que usan (username, contraseña) sí vienen de `shared` |
| Payload del JWT | `backend/src/auth/` | Solo lo firma y lee el servidor; el front no decodifica el token (cookie `HttpOnly`) |
| Estado del motor (`GameSession`, sistemas de bombas, colisiones, bucle a 20 Hz) | `backend/src/game/engine/` | Lógica autoritativa del servidor. Las funciones puras pasarán a `shared` para la demo (`GAME-B-25`) |
| Lobby, invitaciones y colas de matchmaking | `backend/src/lobby/`, `backend/src/game/matchmaking/` | Estado en memoria del servidor; los payloads se documentan en [[SOCKET_EVENTS]] |
| Stats e historial (`UserStats`, `MatchHistoryItem`) | `backend/src/stats/` | Tipados en el backend; no se reclaman como módulo |
| Objetos de Pixi.js (`Application`, `Sprite`, `Container`) | `frontend/src/features/game/` | GPU y DOM; el backend no los necesita |
| Instancias de `socket.io` / `socket.io-client` | `backend/src/`, `frontend/src/lib/socket.ts` | Cada lado usa su librería |

---

## 4. Cómo añadir un tipo nuevo

1. Comprueba que cruza la red y que lo usan **los dos** lados. Si solo lo usa uno, no va aquí.
2. Añádelo al archivo del dominio (`auth.ts`, `users.ts`, `game.ts`…), o crea uno nuevo y re-expórtalo en `index.ts`.
3. Impórtalo como `import type { ... } from '@transcendence/shared'` en backend y frontend.
4. Actualiza esta página y [[API]] o [[SOCKET_EVENTS]].
