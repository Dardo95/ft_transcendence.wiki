# Especificación de Tipos Compartidos (`@transcendence/shared`)

Este documento define la frontera de datos para **ft_transcendence: Bomberman (Kitchen Mayhem)**. Establece qué modelos e interfaces deben residir en la librería compartida y cuáles deben permanecer aislados en el Backend o en el Frontend para prevenir fugas de seguridad, acoplamientos innecesarios o sobrecarga de dependencias.

---

## 1. Regla de Oro de Separación

- **SÍ va en `shared/`:** Todo dato que **cruza la red** (payloads de peticiones HTTP REST, respuestas de controladores NestJS consumidas por el cliente, eventos bidireccionales de Socket.io, enums de dominio público y constantes globales compartidas).
- **NO va en `shared/`:** Modelos de persistencia de base de datos con campos sensibles (Prisma), entidades del ciclo de vida interno del servidor, secretos criptográficos, así como estado volátil de interfaz gráfica (React hooks, estados de Tailwind, instancias WebGL de Pixi.js).

---

## 2. Mapa Detallado de Datos: ¿Qué entra y qué no?

### 2.1. Autenticación y Cuentas (`auth`)

| Dato / Modelo              | ¿En `shared/`? | Ubicación Recomendada   | Razón Técnica                                                                                                                          |
| :------------------------- | :------------: | :---------------------- | :------------------------------------------------------------------------------------------------------------------------------------- |
| `LoginDto` / `RegisterDto` |     **SÍ**     | `shared/src/auth.ts`    | Frontend valida formularios de login/registro y Backend valida el payload en el `ValidationPipe`.                                      |
| `AuthResponse`             |     **SÍ**     | `shared/src/auth.ts`    | Contrato de respuesta al iniciar sesión o consultar `/api/auth/me`.                                                                    |
| `JwtPayload`               |     **SÍ**     | `shared/src/auth.ts`    | Tipado de los claims del JWT (`sub`, `username`, `iat`, `exp`). Útil en backend para firmar y en frontend si se decodifica en cliente. |
| `passwordHash`             |     **NO**     | `backend/src/` (Prisma) | **Crítico de seguridad.** El hash jamás debe cruzar la red ni exponerse en contratos compartidos.                                      |
| Tokens 2FA / Secretos TOTP |     **NO**     | `backend/src/`          | Se gestionan únicamente en la capa interna de autenticación.                                                                           |

---

### 2.2. Usuarios, Brigadas y Amistades (`users`, `friends`)

| Dato / Modelo                       | ¿En `shared/`? | Ubicación Recomendada | Razón Técnica                                                                                          |
| :---------------------------------- | :------------: | :-------------------- | :----------------------------------------------------------------------------------------------------- |
| `UserPublic`                        |     **SÍ**     | `shared/src/users.ts` | Identidad canónica del chef: `id` (`number`), `username`, `avatarUrl`, `createdAt`.                    |
| `UserProfile`                       |     **SÍ**     | `shared/src/users.ts` | Perfil extendido para `/profile/:username`: victorias, derrotas, ratio W/L, ollas puestas, nivel y XP. |
| `UpdateUserDto`                     |     **SÍ**     | `shared/src/users.ts` | Payload permitido para actualizar nick o configuración de usuario.                                     |
| `FriendshipStatus`                  |     **SÍ**     | `shared/src/users.ts` | Enum de estados: `'PENDING' \| 'ACCEPTED' \| 'BLOCKED'`.                                               |
| `FriendDto`                         |     **SÍ**     | `shared/src/users.ts` | Usuario amigo con su estado en directo: `'ONLINE' \| 'IN_GAME' \| 'OFFLINE'`.                          |
| `SearchUsersDto` / `PaginatedUsers` |     **SÍ**     | `shared/src/users.ts` | Parámetros de búsqueda (`query`, `page`, `limit`) y respuesta paginada.                                |
| Consultas raw SQL de amistades      |     **NO**     | `backend/src/users/`  | Pertenecen exclusivamente al repositorio/servicio de base de datos de NestJS.                          |

---

### 2.3. Bucle de Juego, Arena y Bomberman (`game`)

| Dato / Modelo                                         | ¿En `shared/`? | Ubicación Recomendada | Razón Técnica                                                                                                                   |
| :---------------------------------------------------- | :------------: | :-------------------- | :------------------------------------------------------------------------------------------------------------------------------ |
| `Direction`                                           |     **SÍ**     | `shared/src/game.ts`  | Tipo unificado: `'UP' \| 'DOWN' \| 'LEFT' \| 'RIGHT' \| 'IDLE'`.                                                                |
| `TileType`                                            |     **SÍ**     | `shared/src/game.ts`  | Enum del mapa: `EMPTY = 0`, `STEEL_TABLE = 1` (irrompible), `CRATE = 2` (caja de provisiones).                                  |
| `PowerUpType`                                         |     **SÍ**     | `shared/src/game.ts`  | `'COFFEE'` (+velocidad), `'FLAME'` (+rango de explosión), `'BOMB_STOCK'` (+ollas simultáneas).                                  |
| `PlayerDTO`                                           |     **SÍ**     | `shared/src/game.ts`  | Snapshot del cocinero en el tablero: posición continua `x, y`, vidas restantes, velocidad, bombas activas y estado vivo/muerto. |
| `BombDTO`                                             |     **SÍ**     | `shared/src/game.ts`  | Coordenadas de la olla en casilla `gridX, gridY`, temporizador restante y radio de vapor.                                       |
| `ExplosionTileDTO`                                    |     **SÍ**     | `shared/src/game.ts`  | Coordenadas de los chorros de vapor activos para que Pixi dibuje las animaciones.                                               |
| `GameState`                                           |     **SÍ**     | `shared/src/game.ts`  | El snapshot serializable que el servidor emite en cada tick autoritativo.                                                       |
| `GameSettings`                                        |     **SÍ**     | `shared/src/game.ts`  | Parámetros de partida: tiempo de cocción de la olla, velocidad base, cajas rompibles y vidas iniciales.                         |
| Pixi.js `Application`, `Sprite`, `Container`          |     **NO**     | `frontend/src/game/`  | Objetos de la GPU y DOM. NestJS no maneja librerías gráficas.                                                                   |
| Bucle interno `setInterval` / `tickRate` del servidor |     **NO**     | `backend/src/game/`   | Motor de colisiones y bucle autoritativo interno de NestJS.                                                                     |

---

### 2.4. Kitchen Lobby y Matchmaking (`lobby`)

| Dato / Modelo                    | ¿En `shared/`? | Ubicación Recomendada | Razón Técnica                                                               |
| :------------------------------- | :------------: | :-------------------- | :-------------------------------------------------------------------------- |
| `GameMode`                       |     **SÍ**     | `shared/src/lobby.ts` | `'PRACTICE'` (vs Bot), `'MULTIPLAYER'` (2 a 4 chefs), `'SPECTATOR'`.        |
| `RoomStatus`                     |     **SÍ**     | `shared/src/lobby.ts` | `'WAITING' \| 'STARTING' \| 'IN_GAME' \| 'FINISHED'`.                       |
| `LobbyRoomDTO`                   |     **SÍ**     | `shared/src/lobby.ts` | Metadatos de la sala: ID, host, lista de slots de chefs conectados y modo.  |
| `LobbyInviteDTO`                 |     **SÍ**     | `shared/src/lobby.ts` | Notificación directa recibida cuando un amigo invita a entrar a una cocina. |
| Timers y timeouts de matchmaking |     **NO**     | `backend/src/lobby/`  | Temporizadores de servidor para agrupar partidas pasados 20 segundos.       |

---

### 2.5. Chat y Mensajería (`chat`)

| Dato / Modelo                      | ¿En `shared/`? | Ubicación Recomendada             | Razón Técnica                                                                                            |
| :--------------------------------- | :------------: | :-------------------------------- | :------------------------------------------------------------------------------------------------------- |
| `ChatMessageDTO`                   |     **SÍ**     | `shared/src/chat.ts`              | Estructura del mensaje: `id`, `sender` (`UserPublic`), `channelId` (o `roomId`), `content`, `timestamp`. |
| `SendChatMessageDto`               |     **SÍ**     | `shared/src/chat.ts`              | Carga útil enviada al emitir un mensaje de texto.                                                        |
| `ChatChannelType`                  |     **SÍ**     | `shared/src/chat.ts`              | `'GLOBAL' \| 'WHISPER' \| 'ROOM'`.                                                                       |
| Filtros Regex / Sanitizadores HTML |     **NO**     | `backend/src/chat/` y `frontend/` | La lógica interna de regex o librerías DOMPurify residen en cada entorno respectivo.                     |

---

### 2.6. Eventos de WebSockets (`socket-events`)

| Dato / Modelo                            | ¿En `shared/`? | Ubicación Recomendada         | Razón Técnica                                                                                                                       |
| :--------------------------------------- | :------------: | :---------------------------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| `ServerToClientEvents`                   |     **SÍ**     | `shared/src/socket-events.ts` | Interfaz estricta con todas las firmas de eventos emitidos por el servidor (`game:tick`, `chat:new_message`, `lobby:room_updated`). |
| `ClientToServerEvents`                   |     **SÍ**     | `shared/src/socket-events.ts` | Interfaz estricta con todas las firmas enviadas por el navegador (`player:move`, `bomb:place`, `chat:send`).                        |
| Instancia `Socket` de `socket.io-client` |     **NO**     | `frontend/src/`               | Dependencia cliente no requerida por el backend.                                                                                    |
| Instancia `Server` de `socket.io`        |     **NO**     | `backend/src/`                | Dependencia de servidor no requerida por el navegador.                                                                              |

---

### 2.7. Estadísticas y Leaderboard (`stats`)

| Dato / Modelo          | ¿En `shared/`? | Ubicación Recomendada | Razón Técnica                                                                                                |
| :--------------------- | :------------: | :-------------------- | :----------------------------------------------------------------------------------------------------------- |
| `LeaderboardEntryDTO`  |     **SÍ**     | `shared/src/stats.ts` | Fila del cuadro de honor: puesto, chef, partidas jugadas, victorias, derrotas, ratio W/L y ollas puestas.    |
| `GlobalStatsDTO`       |     **SÍ**     | `shared/src/stats.ts` | Métricas generales del restaurante (total de partidas, cajas destruidas, ollas detonadas, tiempo acumulado). |
| `MatchHistoryEntryDTO` |     **SÍ**     | `shared/src/stats.ts` | Fila individual de una partida disputada en el historial del chef.                                           |
| `LeaderboardFilter`    |     **SÍ**     | `shared/src/stats.ts` | Opciones de filtro: `'XP' \| 'WINS' \| 'RATIO'` y periodo `'SEASON' \| 'ALL_TIME'`.                          |

---

## 3. Estructura de Archivos Recomendada para `shared/`

Se organiza la carpeta `shared/src/` con un módulo temático por dominio y un punto de entrada centralizado `index.ts`:

```text
shared/
├── package.json
├── tsconfig.json
└── src/
    ├── index.ts              # Re-exporta todos los módulos
    ├── auth.ts               # DTOs de login, registro y tokens
    ├── users.ts              # Identidad del chef, perfiles, amigos y estados
    ├── game.ts               # Contratos de Bomberman: posiciones, bombas, tiles y tablero
    ├── lobby.ts              # Modos de juego, salas y ajustes de cocina
    ├── chat.ts               # Mensajería global, directa y salas
    ├── stats.ts              # Leaderboard, métricas globales e historial
    └── socket-events.ts      # Contratos ClientToServerEvents y ServerToClientEvents
```

---

## 4. Ejemplos de Implementación de Archivos

### 4.1. `shared/src/users.ts`

```ts
export interface UserPublic {
  id: number;
  email: string;
  username: string;
  avatarUrl?: string | null;
  createdAt?: string;
}

export type PresenceStatus = "ONLINE" | "IN_GAME" | "OFFLINE";

export interface FriendDto {
  user: UserPublic;
  status: PresenceStatus;
}
```

### 4.2. `shared/src/game.ts`

```ts
export type Direction = "UP" | "DOWN" | "LEFT" | "RIGHT" | "IDLE";

export enum TileType {
  EMPTY = 0,
  STEEL_TABLE = 1,
  CRATE = 2,
}

export interface PlayerDTO {
  id: string;
  userId: number;
  username: string;
  x: number;
  y: number;
  direction: Direction;
  alive: boolean;
  lives: number;
  speed: number;
  bombCount: number;
  maxBombs: number;
}

export interface BombDTO {
  id: string;
  ownerId: string;
  gridX: number;
  gridY: number;
  blastRadius: number;
  detonatesAt: number;
}

export interface GameState {
  roomId: string;
  tick: number;
  players: PlayerDTO[];
  bombs: BombDTO[];
  grid: number[][];
  status: "WAITING" | "RUNNING" | "FINISHED";
}
```

### 4.3. `shared/src/socket-events.ts`

```ts
import type { GameState, Direction } from "./game.js";
import type { ChatMessageDTO } from "./chat.js";

export interface ServerToClientEvents {
  "game:state": (state: GameState) => void;
  "game:over": (results: { winnerId: string; summary: any }) => void;
  "chat:message": (message: ChatMessageDTO) => void;
  "user:status": (payload: { userId: number; status: string }) => void;
}

export interface ClientToServerEvents {
  "player:action:move": (payload: { direction: Direction }) => void;
  "player:action:bomb": () => void;
  "chat:send": (payload: { content: string; targetId?: number }) => void;
}
```

### 4.4. `shared/src/index.ts`

```ts
export * from "./auth.js";
export * from "./users.js";
export * from "./game.js";
export * from "./lobby.js";
export * from "./chat.js";
export * from "./stats.js";
export * from "./socket-events.js";
```
