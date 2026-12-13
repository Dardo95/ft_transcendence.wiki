# Tipos compartidos (`@transcendence/shared`)

Este documento es el ADR de `SHR-01`: define qué tipos, reglas, constantes y lógica pura viven en el paquete compartido `shared/` y cuáles se quedan en el backend o en el frontend.

_Actualizado el 2026-12-13 para que coincida con `shared/src` en `main`. Si cambias un archivo de `shared/`, actualiza esta página y [[SOCKET_EVENTS]] / [[API]]._

---

## 1. Regla de oro

- **SÍ va en `shared/`:** todo dato que **cruza la red** y que leen los dos lados (cuerpos/respuestas REST, snapshots de partida por Socket.IO, enums de dominio público), las **reglas, constantes, límites, presets y timings** que deben coincidir entre cliente y servidor, y la **lógica pura** compartida por el motor de backend y la demo de frontend (física, colisiones, explosiones, power-ups, overtime, parser de mapas e IA de bots).
- **NO va en `shared/`:** modelos de Prisma con campos sensibles, estado mutable interno del servidor (sesiones activas, bucle, colas de matchmaking), secretos, ni estado/objetos de interfaz (hooks de React, sprites de Pixi.js).
- **Por qué un paquete local y no tipos copiados:** fuente única de verdad. Si cambia un campo o constante, backend y frontend se actualizan a la vez y fallan en compilación si hay desajuste. `shared/` compila a `dist/` antes que backend y frontend.

---

## 2. Qué hay hoy en `shared/src` (15 archivos)

```text
shared/
├── package.json
├── tsconfig.json
└── src/
    ├── index.ts       # Barrel público: re-exporta todo
    ├── auth.ts        # Credenciales y respuesta de auth
    ├── users.ts       # Usuario público/privado, perfil, contraseña y bloqueos
    ├── username.ts    # Regla de username: 3–20, sin espacios
    ├── password.ts    # Regla de contraseña: 8–128, letra + número
    ├── game.ts        # Modos, colores, mapas, bots, ajustes y snapshots de partida
    ├── defaults.ts    # GAME_DEFAULTS, MAP_LIMITS, conversión de velocidad y XP/niveles
    ├── limits.ts      # CHAT_LIMITS, PLAYER_LIMITS, GAME_SETTINGS_LIMITS, STATS_LIMITS, cuenta/avatar
    ├── presets.ts     # GAME_PRESETS (classic, chaos, pure, quick) y QUICK_GAME_SETTINGS
    ├── timings.ts     # TIMING_DEFAULTS (matchmaking, reconexión, TTL invitaciones, chat, toasts, HUD)
    ├── map-parser.ts  # Parser y validador de mapas en texto plano (. # O X 1..4)
    ├── demo-map.ts    # Mapa 17x12 embebido para la demo de Rules
    ├── overtime.ts    # Espiral de muerte súbita, hash FNV-1a, PLAYER_HALF_SIZE y overlapsTile
    ├── physics.ts     # Movimiento continuo, deslizamiento gradual en esquinas, explosiones y power-ups
    └── bot-ai.ts      # Cerebro compartido para bots de Práctica activa y demo de Rules
```

### 2.1. Contratos de auth y usuarios (`auth.ts`, `users.ts`)

| Tipo | Uso |
| :--- | :-- |
| `AuthCredentials` / `AuthResponse` | Login, registro y respuesta `{ user: UserPrivate }` |
| `UserPublic` | `{ id, username, xp, isOnline, avatarUrl, createdAt }` (nunca incluye `email`) |
| `UserPrivate` | `UserPublic` + `email`, `oauthProvider`, `hasPassword` |
| `UpdateProfileInput` / `UpdateProfileOutcome` / `UpdateProfileResponse` | `PATCH /api/users/me` |
| `ChangePasswordInput` / `ChangePasswordResponse` | `PATCH /api/users/me/password` |
| `BlockedUser` | `{ id, createdAt, user: UserPublic }` de `GET /api/users/me/blocked` |

### 2.2. Reglas, constantes, límites, presets y timings

| Archivo | Exporta |
| :------ | :------ |
| `username.ts` | `USERNAME_MIN_LENGTH` (3), `USERNAME_MAX_LENGTH` (20), `USERNAME_REGEX`, `isValidUsernameFormat()` |
| `password.ts` | `PASSWORD_MIN_LENGTH` (8), `PASSWORD_MAX_LENGTH` (128), `PASSWORD_REGEX`, `isValidPasswordFormat()` |
| `defaults.ts` | `GAME_DEFAULTS` (20 Hz, countdown 3 s, partida 90 s, overtime 1 s + 250 ms, mecha 3 s, explosión 500 ms, bombas 1/5, alcance 1/8, velocidad 3.5..7 tiles/s +0.5, drop 60 %), `MAP_LIMITS`, `MAX_SPEED_LEVEL`, `speedLevelToTilesPerSecond()`, `tilesPerSecondToSpeedLevel()`, `XP_PER_LEVEL` (100), `MATCH_XP` (`WIN: 40, DRAW: 20, LOSS: 5`), `levelFromXp()`, `xpProgressInLevel()` |
| `limits.ts` | `CHAT_LIMITS` (500 chars), `PLAYER_LIMITS` (2–4), `GAME_SETTINGS_LIMITS`, `DEFAULT_GAME_SETTINGS`, `DEFAULT_LOBBY_CONFIG`, `STATS_LIMITS` (10 por página / Top 10), `EMAIL_MAX_LENGTH` (254), `AVATAR_MAX_BYTES` (2 MB) |
| `presets.ts` | `QUICK_GAME_SETTINGS`, `GAME_PRESETS` (`classic`, `chaos`, `pure`, `quick`) |
| `timings.ts` | `TIMING_DEFAULTS`: countdown/timeout de lobby (15 s), `lobbyInviteTtlMs` (5 min), join timeout (3 s), disconnect grace (30 s), presencia (3 s), chat cooldown (500 ms), toasts/avisos, debounce (300 ms), HUD flash (600 ms), aviso final (5 s) |

### 2.3. Dominio de juego y motor puro (`game.ts`, `map-parser.ts`, `demo-map.ts`, `overtime.ts`, `physics.ts`, `bot-ai.ts`)

| Archivo | Contenido principal |
| :------ | :------------------ |
| `game.ts` | `PLAYER_COLORS`, `MAP_IDS`, `GAME_MODES`, `PRACTICE_BOT_BEHAVIORS`, `PRACTICE_BOT_COUNTS`, `GameStatus`, `TerrainType` (`FLOOR`, `WALL`, `DESTRUCTIBLE`, `INDESTRUCTIBLE`), `PowerUpType`, `GameSettings`, `LobbyConfig`, `MatchmakingRequest`, `GameSnapshot` (incl. `serverNowMs`), `MovementPriorityInput`, `MovementInput` |
| `map-parser.ts` / `demo-map.ts` | `parseMapText()` (usado por `MapRegistryService` y demo) y `DEMO_MAP_TEXT` / `demoMap` |
| `overtime.ts` | `createOvertimeSpiral()`, `pickOvertimeCorner()` (FNV-1a determinista), `PLAYER_HALF_SIZE` (`0.3`), `overlapsTile()` |
| `physics.ts` | `movePlayerWithCollisions()` (subpasos `0.05` + deslizamiento gradual en esquinas `0.48`), `collidesWithPhysicsObstacle()`, `shouldReleaseBombPassThrough()`, `calculateBombExplosion()`, `resolveBombExplosions()` (reacciones en cadena), `findPlayersHitByExplosions()`, `spawnPowerUpsFromDestroyedWalls()`, `collectPowerUps()` |
| `bot-ai.ts` | `BOT_AI_TUNING`, `STOPPED_MOVEMENT`, `initialBotBrainState()`, `nextSharedBotDecision()` |

---

## 3. Qué NO está en `shared/` (y dónde vive)

| Dato | Dónde | Por qué |
| :--- | :---- | :------ |
| Hash de la contraseña (`password` en Prisma) | `backend/` (Prisma) | **Seguridad**: nunca cruza la red |
| DTOs con `class-validator` (`RegisterDto`, `LoginDto`, `UpdateProfileDto`…) | `backend/src/**/dto/` | Decoradores propios de NestJS; las **reglas** sí vienen de `shared` |
| Payload del JWT | `backend/src/auth/` | Solo lo firma y lee el servidor (cookie `HttpOnly`) |
| Estado mutable de sesiones, matchmaking y bucle a 20 Hz | `backend/src/game/` | Autoridad del servidor; delega los cálculos puros en `shared/src/physics.ts` |
| Lobby, invitaciones y presencia en memoria | `backend/src/lobby/`, `backend/src/realtime/` | Estado en memoria del servidor; eventos documentados en [[SOCKET_EVENTS]] |
| Objetos de Pixi.js (`WebGLRenderer`, `Sprite`, `Container`) | `frontend/src/features/game/` | GPU y DOM; el backend no los necesita |
| Clientes HTTP y Socket.IO | `frontend/src/lib/api.ts`, `frontend/src/lib/socket.ts` | Transporte específico del navegador |

---

## 4. Cómo añadir un tipo o constante nueva

1. Comprueba que cruza la red o debe mantenerse sincronizado entre **backend y frontend**. Si solo lo usa un lado, quédate en su paquete.
2. Añádelo al archivo del dominio (`defaults.ts`, `limits.ts`, `presets.ts`, `timings.ts`, `game.ts`…) y re-expórtalo en `index.ts`.
3. Recompila `shared` (`pnpm --filter @transcendence/shared build`) e impórtalo desde `@transcendence/shared`.
4. Actualiza esta página y [[API]] o [[SOCKET_EVENTS]] si cambia el contrato.
