# Nueva Planificación — ft_transcendence (Bomberman)

**Documento de trabajo del equipo (4 personas).**
Método: **tablero de mini-tareas por módulo**. Cualquiera puede coger la que quiera. No hay roadmap por persona.

> **Principio rector:** el trabajo se reparte por **módulo + capa**, nunca por persona.
> Los roles de 42 (PO, PM, Tech Lead) organizan y validan, pero **todo el mundo es developer** y todo el mundo
> puede (y debe) tocar backend, frontend, base de datos e infra.

---

## 0. Cómo usar este documento

1. La columna **ID** es la clave. Los tableros de GitHub Projects / Trello deben usar estos mismos IDs.
2. Cada persona, al empezar un **bloque**, coge **2–3 tareas** de la lista del bloque (ver §4) y las marca como _In progress_.
3. **WIP máximo: 2 tareas por persona a la vez.** Si una tarea se bloquea, se suelta (se devuelve al tablero) en lugar de quedarse parada.
4. Una tarea se considera **tomada** cuando hay rama `feat/<modulo>-<id>` y PR abierto. Si 48 h sin avance, se desasigna.
5. Nada se marca _Done_ sin **criterio de aceptación cumplido + revisión de otra persona**.

### Definición de Preparado (Ready)

Una tarea está lista para cogerla si:

- [ ] El criterio de aceptación es verificable (no "mejorar el chat", sino "recibe mensajes de los otros 3 clientes").
- [ ] Las tareas de las que depende están _Done_ **o** hay un contrato/interfaz definido.
- [ ] Alguien sabe qué archivos toca (ver §6, archivos de un solo escritor).

### Definición de Hecho (Done) — global

- [ ] `pnpm run typecheck` y `pnpm run lint` pasan en el proyecto tocado.
- [ ] Tests escritos (unit/e2e según el caso) y en verde.
- [ ] Cero errores ni warnings nuevos en la consola del navegador (si toca front).
- [ ] Sin `passwordHash`, tokens ni secretos en respuestas, logs o el repo.
- [ ] PR abierto con descripción + **1 revisor** + captura o log de la evidencia.
- [ ] Si toca contrato (evento WS, endpoint, schema): **actualizado en la wiki** en el mismo PR.
- [ ] Sin regresiones: `make` levanta los 4 contenedores en `healthy`.

### Tamaño

| Tag    | Tiempo orientativo |
| :----- | :----------------- |
| **XS** | ~1 h               |
| **S**  | ~2–3 h             |
| **M**  | ~0,5–1 día         |
| **L**  | ~1–2 días          |

### Marcas de estado en las tablas

| Marca       | Significado                                                               |
| :---------- | :------------------------------------------------------------------------ |
| _(ninguna)_ | La tarea está **pendiente**                                               |
| 🟡          | **Parcialmente hecha** en `main`: hay base, falta lo que dice el criterio |
| 🔴          | **Urgente**: arregla un bug o una fuga que ya está en `main`              |

---

## 1. Estado actual del repositorio (verificado en `main` @ `92889e5`)

> ⚠️ **Sección histórica.** Es la foto del repo en el commit `92889e5`, antes de empezar los bloques. Desde entonces ya existen login, JWT, gateways, motor de juego, lobby, chat global, Zustand, Pixi y más. El estado real de cada tarea está en [[TO-DO]].

### Ya existe (no rehacer)

| Área                    | Estado                                                                                                                                                |
| :---------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Docker Compose          | `postgres`, `backend`, `frontend`, `nginx` con healthchecks y volumen persistente                                                                     |
| Nginx                   | TLS 443 interno → 8443 externo, rutas `/`, `/api/`, `/socket.io/` con headers de Upgrade                                                              |
| Makefile                | `make` (prod), `make dev` (hot reload, ahora en modo detached con `-d`), `make studio`, certs autofirmados                                            |
| Backend base            | NestJS **12.1** + ESM (`nodenext`), prefijo global `api`, `PrismaService`/`PrismaModule`                                                              |
| **Módulos Nest reales** | `health/`, `users/`, `auth/` con `module` + `controller` + `service` (+ `dto`). Scaffold de Nest eliminado (`AppController`/`AppService` borrados)    |
| **Registro de usuario** | `POST /api/auth/register` con `RegisterDto` validado por decoradores, duplicados → `ConflictException`, hash **Argon2id**                             |
| **Dependencias auth**   | `argon2@^0.45.1`, `class-validator`, `class-transformer` instaladas; `allowBuilds: argon2` en `pnpm-workspace.yaml`                                   |
| **Dockerfile backend**  | `python3/make/g++` en build (módulo nativo argon2) y `libstdc++` en runtime                                                                           |
| Tooling backend         | vitest (unit + e2e), oxlint, prettier, scripts `build/typecheck/lint/test/test:e2e`                                                                   |
| Frontend base           | Vite 8 + React 19 + TS estricto, proxy `/api` y `/socket.io` en dev, Dockerfile multi-stage con nginx SPA                                             |
| Prisma schema           | 10 modelos (`User`, `Match`, `MatchPlayer`, `Friendship`, `Tournament`, `TournamentMatch`, `Achievement`, `UserAchievement`, `ChatMessage`) + 4 enums |
| Config                  | `.env.example` con JWT, OAuth 42/GitHub, 2FA, URLs de API/WS                                                                                          |
| Devcontainer            | Configurado para el stack completo                                                                                                                    |

### No existe (el trabajo real)

- Migraciones versionadas de Prisma (el arranque sigue usando `prisma db push`).
- Login, JWT, cookie de sesión, guards y `GET /api/auth/me`.
- **El `ValidationPipe` global: los decoradores de `RegisterDto` no se ejecutan** (ver §1.3).
- `User.avatarUrl` y `User.updatedAt`; y `User.password` sigue llamándose `password` aunque ya guarde un hash Argon2id.
- Gateway de WebSockets.
- Motor de juego (servidor ni cliente).
- Cualquier módulo de negocio en el frontend, store de Zustand, Tailwind, Pixi, router.
- `frontend/src/App.tsx` sigue siendo el starter de Vite.

### 1.3 Deuda técnica heredada del commit `92889e5` (revisar primero)

Estos problemas **ya están en `main`**: no son trabajo futuro, son bugs o fugas reales que hay que arreglar ya.

| #   | Hallazgo                                                                                            | Impacto                                                                              | Tarea que lo arregla |
| :-- | :-------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------- | :------------------- |
| 2   | **`GET /api/users` devuelve el `email` de todos los usuarios y no tiene guard**                     | **Crítico:** fuga de datos personales a cualquiera que abra la URL                   | `USER-B-11`          |
| 3   | **`GET /api/users/first_user` es un endpoint de depuración** que devuelve un string                 | Medio: código de debug en `main`, se cae en la evaluación                            | `USER-B-00`          |
| 4   | **El hash de argon2 se guarda en `User.password`** (el roadmap pide `passwordHash`)                 | Medio: nombre engañoso + toda migración de datos futura hay que tratarla con cuidado | `DB-01`              |
| 5   | `GET /api/health` no comprueba la BD: responde `ok` aunque Prisma esté caído                        | Medio: los healthchecks de Docker dan falso positivo                                 | `INF-11`             |
| 6   | `argon2` es módulo nativo: el build de Docker ya lo resuelve, pero nadie lo ha verificado en limpio | Bajo: si falla, rompe el `make` entero                                               | `INF-13`             |
| 7   | No hay `@nestjs/config`: `JWT_SECRET` y el resto del `.env` no se leen de forma tipada              | Medio: secretos leídos por `process.env` sueltos y sin validar                       | `CFG-01`             |

---

## 2. Mapa de módulos

Cada módulo se divide en **capas**: `DB` (datos) · `BE` (API REST) · `RT` (tiempo real) · `FE` (UI cliente) · `INFRA` · `DOC` · `QA`.

| ID      | Módulo                                 | Capas      | Tareas  | Puntos 42                                         | Bloques   |
| :------ | :------------------------------------- | :--------- | :-----: | :------------------------------------------------ | :-------- |
| **M0**  | Infraestructura & DevOps               | INFRA, QA  |   13    | — (obligatorio)                                   | 0–2       |
| **M1**  | Contratos compartidos & base de código | BE, FE     |    9    | —                                                 | 0–1       |
| **M2**  | Prisma / Datos                         | DB         |   12    | **ORM (1)** — bonus                               | 0–1       |
| **M3**  | Auth & Sesión                          | BE, FE     |   22    | parte de User Management (2)                      | 0–2       |
| **M4**  | Users, Perfil, Amigos                  | BE, FE     |   19    | **User Management (2)**                           | 0–4       |
| **M5**  | Realtime Gateway                       | RT, FE     |   16    | **WebSockets (2)**                                | 1–2       |
| **M6**  | Game Engine (server-authoritative)     | BE, RT     |   17    | **Juego (2) + Remotos (2)** + parte 3+ (2)        | 3–5       |
| **M7**  | Lobby & Matchmaking                    | BE, RT, FE |   12    | **3+ jugadores (2)**                              | 3–4       |
| **M8**  | Chat & Social                          | BE, RT, FE |   13    | **User Interaction (2)**                          | 4         |
| **M9**  | Estadísticas & Match History           | BE, FE     |   12    | **Game Stats (1)** — bonus                        | 4–5       |
| **M12** | Frontend Shell, UI, i18n               | FE         |   10    | **Frameworks (2)** + Design System (1) + i18n (1) | 1–2 · 5   |
| **M13** | Frontend Game Client (Pixi)            | FE         |   12    | parte de Juego (2)                                | 3         |
| **M14** | Legal, README & Wiki                   | DOC, FE    |    9    | — (obligatorio)                                   | 0 · 2 · 5 |
| **M15** | QA & Verificación                      | QA         |   11    | — (obligatorio)                                   | 0–5       |
| **M16** | Spectador                              | RT, FE     |    7    | **Spectator mode (1)** — bonus                    | 5         |
|         | **TOTAL plan principal**               |            | **191** | **19 = 14 mandatory + 5 bonus**                   |           |

_Fuente de verdad: `SET-UP.md` §2. Los **logros** (`STAT-B-05`…`STAT-B-07`, `STAT-F-04`) son gamificación y quedan fuera del plan principal; el *XP / progression* (`STAT-B-04`, `STAT-F-05`) sí forma parte del minor de estadísticas._

### Extras — fuera del plan principal (0 puntos)

_El bonus ya está completo con 5 minors, así que **ningún extra puede sumar puntos**. No viven en los bloques 0–5 ni cuentan para el objetivo de 19: se planifican aparte (§4.1) y solo se contratan si un bonus falla en la evaluación y el extra ya está **funcional**._

| ID      | Extra                      | Capas          | Tareas | Puntos | Depende de           |
| :------ | :------------------------- | :------------- | :----: | :----: | :------------------- |
| **M10** | Torneos                    | BE, DB, RT, FE |   8    | **0**  | M6, DB-04            |
| **M11** | AI Bot / Practice Mode     | BE             |   8    | **0**  | GAME-B-05, GAME-B-03 |
| —       | Game customization options | BE             |   2    | **0**  | LOBBY-B-01           |
| —       | Advanced chat features     | BE, FE         |   3    | **0**  | CHAT-B-01            |
| —       | Gamificación (logros)      | DB, BE, FE     |   4    | **0**  | GAME-B-13            |
|         | **TOTAL extras**           |                | **25** | **0**  |                      |

> **Hard rule — Practice Mode:** el bot es un **input producer** que emite los mismos eventos `move`/`drop_bomb` que un humano y vive en una **cola y sala propias**. Los lobbies humanos **nunca** se rellenan con bots: hacerlo haría parecer falsos los módulos _Remote players_ y _Multiplayer 3+_, y costaría 4 puntos. Sus partidas se marcan `vs Bot` para no contaminar el leaderboard humano.

**Reparto orientativo de carga por capa** (aproximado; algunas tareas tocan varias capas):

| Capa              | Tareas aprox. | Ratio |
| :---------------- | ------------: | ----: |
| BE (REST, lógica) |           ~49 |  24 % |
| FE (UI, cliente)  |           ~45 |  23 % |
| DB (Prisma)       |           ~12 |   6 % |
| RT (tiempo real)  |           ~28 |  14 % |
| INFRA             |           ~13 |   7 % |
| DOC               |            ~9 |   5 % |
| QA                |           ~10 |   5 % |

---

## 3. Dependencias entre módulos

```mermaid
graph TD
  M0[M0 Infra] --> M1[M1 Contratos compartidos]
  M1 --> M2[M2 Prisma / Datos]
  M1 --> M3[M3 Auth]
  M1 --> M5[M5 Gateway RT]
  M2 --> M3
  M2 --> M4[M4 Users]
  M2 --> M6[M6 Game Engine]
  M3 --> M5
  M3 --> M4
  M3 --> M6
  M3 --> M12[M12 Frontend Shell]
  M4 --> M7[M7 Lobby]
  M5 --> M7
  M5 --> M12
  M6 --> M7
  M6 --> M9[M9 Estadísticas]
  M6 --> M13[M13 Cliente Pixi]
  M6 --> M16[M16 Spectador]
  M7 --> M8[M8 Chat & Social]
  M7 --> M13
  M7 --> M16
  M8 --> M9
  M8 --> M13
  M12 --> M15[M15 QA]
  M13 --> M15
  M14[M14 Legal & Docs] -.-> M15
```

**Regla de oro:** _M3, M5 y M12 son la vía crítica._ Si el tablero tiene todo _In progress_ y nada _Done_, es que se empezó por M6/M8/M13 en vez de por M3/M5/M12.

**M16 (Spectador)** depende de **M6** (estado de partida) y de **M7** (sala y slots), y **nunca** de M3/M4: no toca autenticación ni datos de usuario, solo el rol de socket. Por eso puede construirse en paralelo a M8/M9 sin bloquear nada.

**Extras fuera del grafo:** M10 (Torneos) y M11 (AI Bot) dependen de M6, pero **no se planifican ni se puntúan**. Si algún día se añade a un extra, se añade a su bloque propio en §4.1 y no altera estas dependencias.

---

## 4. Bloques de desbloqueo

No es un calendario: es el **orden mínimo para que las siguientes tareas no queden bloqueadas**.
Regla: al abrir un bloque, **cada persona coge 2–3 tareas** de ese bloque.

**Cualquiera puede coger cualquier tarea cuyo bloque ya esté abierto**, aunque no sepa nada del módulo:
la columna "Bloque" de la tabla de módulos (§2) indica en qué bloque cae cada módulo, y aquí está el
desglose tarea a tarea. Ninguna tarea depende de nada de un bloque posterior: si algo aparece bloqueado,
es que aún no se ha cerrado el bloque anterior.

### ⚫Bloque 0 — Base reproducible + cerrar los bugs heredados

_Objetivo: que `make` funcione, el repo compile limpio y **no quede ninguna fuga de `main` sin arreglar**._

`AUTH-B-03` _(urgente)_ `USER-B-00` _(urgente)_ `USER-B-11` _(urgente)_ `CFG-01` `SHR-01` `SHR-03` `SHR-04` `SHR-06` `DB-01` `DB-05` `DB-06` `DB-07` `INF-01` `INF-02` `INF-03` `INF-04` `INF-09` `INF-13` `QA-01` `DOC-02`

### ⚫Bloque 1 — Núcleo compartido

_Objetivo: tipos compartidos, esquema versionado, estructura de carpetas y dependencias base instaladas._

`SHR-02` `SHR-05` `SHR-07` `SHR-08` `DB-02` `DB-03` `DB-04` `DB-08` `DB-09` `DB-10` `DB-11` `DB-12` `AUTH-B-01` `AUTH-B-02` `AUTH-B-14` `FE-01` `RT-01` `INF-06` `INF-07` `INF-08` `INF-11` `INF-12`

### ⚫ Bloque 2 — Auth end-to-end + shell de la app

_Objetivo: registro, login, sesión persistente, rutas protegidas, gateway autenticado y WS ping/pong._

`AUTH-B-04` `AUTH-B-05` `AUTH-B-06` `AUTH-B-07` `AUTH-B-08` `AUTH-B-09` `AUTH-B-10` `AUTH-B-11` `AUTH-B-12` `AUTH-B-13` `AUTH-F-01` `AUTH-F-02` `AUTH-F-03` `AUTH-F-04` `AUTH-F-05` `AUTH-F-06` `AUTH-F-07` `AUTH-F-08` `FE-02` `FE-03` `FE-04` `FE-05` `FE-08` `FE-09` `FE-10` `RT-02` `RT-03` `RT-04` `RT-05` `RT-06` `RT-07` `RT-08` `RT-09` `RT-10` `RT-11` `RT-F-01` `RT-F-02` `RT-F-03` `RT-F-04` `RT-F-05` `USER-B-01` `USER-B-02` `USER-B-03` `INF-05` `INF-10` `QA-02` `DOC-01`

### ⚫ Bloque 3 — Vertical jugable mínima

_Objetivo: entrar a una sala, empezar una partida, moverse, poner bombas, explotar, morir, ganar._

`GAME-B-01` `GAME-B-02` `GAME-B-03` `GAME-B-04` `GAME-B-05` `GAME-B-06` `GAME-B-07` `GAME-B-08` `GAME-B-09` `GAME-B-10` `GAME-B-11` `GAME-B-12` `GAME-F-01` `GAME-F-02` `GAME-F-03` `GAME-F-04` `GAME-F-05` `GAME-F-06` `GAME-F-07` `GAME-F-08` `GAME-F-09` `GAME-F-10` `GAME-F-11` `GAME-F-12` `LOBBY-B-01` `LOBBY-B-02` `LOBBY-B-03` `LOBBY-F-01` `LOBBY-F-02`

### ⚫ Bloque 4 — Producto social y persistencia de partida

_Objetivo: chat básico, amigos, perfiles, guardado de partida y las estadísticas **que puntúan**. Los logros y el chat avanzado van a §4.1 (extras)._

`CHAT-B-01` `CHAT-B-02` `CHAT-B-03` `CHAT-B-06` `CHAT-F-01` `CHAT-F-02` `CHAT-F-03` `CHAT-F-04` `CHAT-F-06` `USER-B-04` `USER-B-05` `USER-B-06` `USER-B-07` `USER-B-08` `USER-B-09` `USER-B-10` `USER-F-01` `USER-F-02` `USER-F-03` `USER-F-04` `USER-F-05` `USER-F-06` `USER-F-07` `LOBBY-B-04` `LOBBY-B-05` `LOBBY-B-06` `LOBBY-B-07` `LOBBY-B-08` `LOBBY-F-03` `LOBBY-F-04` `GAME-B-13` `GAME-B-14` `GAME-B-15` `STAT-B-01` `STAT-B-02` `STAT-B-03` `STAT-B-04` `STAT-F-01` `STAT-F-02` `STAT-F-03` `QA-03` `QA-04`

### ⚫ Bloque 5 — Bonus reclamado, pulido y evaluación

_Objetivo: cerrar los **5 minors de bonus**, validar los 7 Major y dejar el README de evaluación. **Aquí no hay tareas extra**: si aparece una, pertenece a §4.1._

**Bonus spectator (1 pt):** `SPEC-B-01` `SPEC-B-02` `SPEC-B-03` `SPEC-B-04` `SPEC-F-01` `SPEC-F-02` `SPEC-F-03`

**Bonus i18n (1 pt):** `FE-06`

**Bonus stats — capa de presentación (1 pt):** `STAT-F-05`

_Los otros dos puntos (ORM y design system) ya se cerraron en los bloques 1 y 2: `DB-*` completa M2 y `FE-02` da los 10 componentes. Se validan en `QA-10`, no se reconstruyen._

**Pulido y requisitos que no son módulos:** `FE-07` `GAME-B-16`

**Cierre y evaluación:** `QA-05` `QA-06` `QA-07` `QA-08` `QA-09` `QA-10` `QA-11` `QA-12` `DOC-03` `DOC-04` `DOC-05` `DOC-06` `DOC-07` `DOC-08` `DOC-09`

### ⚫⚫ §4.1 Extras — fuera del plan principal (0 puntos)

_Estas tareas **no son bloques** del camino crítico: no bloquean nada, no se puntúan y no entran en el objetivo de 19. Se cogen **solo** si los 14 mandatory y los 5 bonus están validados y un bonus falla en la evaluación. Todas dependen de trabajo ya cerrado en los bloques 0–5._

| Grupo                   | IDs                                                                                     | Depende de                   |
| :---------------------- | :-------------------------------------------------------------------------------------- | :--------------------------- |
| **Practice Mode (bot)** | `AI-01` `AI-02` `AI-03` `AI-04` `AI-05` `AI-06` `AI-07` `AI-08`                         | GAME-B-03, GAME-B-05         |
| **Torneos**             | `TRN-B-01` `TRN-B-02` `TRN-B-03` `TRN-B-04` `TRN-B-05` `TRN-F-01` `TRN-F-02` `TRN-F-03` | DB-04, USER-B-01, LOBBY-B-01 |
| **Customización**       | `GAME-B-17`                                                                             | LOBBY-B-01                   |
| **Chat avanzado**       | `CHAT-B-04` `CHAT-B-05` `CHAT-B-07` `CHAT-F-05`                                         | CHAT-B-01, CHAT-B-03         |
| **Gamificación**        | `STAT-B-05` `STAT-B-06` `STAT-B-07` `STAT-F-04`                                         | DB-11, GAME-B-13             |

> Los extras **no se listan en el README como módulos**, solo en Features. `GAME-B-16` (blast radius, velocidad de tick) permanece en el bloque 5 porque es una capacidad de configuración del motor de juego y el subject la nombra como requisito de _clear rules_.

---

## 5. Tablero de tareas

> ⚠️ **La fuente de verdad es [[TO-DO]].** Este tablero es el plan original y no se mantiene al día:
> - no incluye las decisiones del equipo (ver la sección "Decisiones tomadas" del TO-DO);
> - no recoge el estado de las tareas;
> - no tiene las tareas añadidas después (`AUTH-B-15`, `AUTH-B-16`, `AUTH-B-17`, `DB-13`, `GAME-F-13`, `LOBBY-B-09`, `STAT-B-08`).
>
> Si la redacción de una tarea no coincide, manda la del TO-DO.

### 🔧 M0 — Infraestructura & DevOps

| ID     | Tarea                                                                                                                       | Capa  | Est. | Depende de | Hecho cuando                                                  |
| :----- | :-------------------------------------------------------------------------------------------------------------------------- | :---- | :--- | :--------- | :------------------------------------------------------------ |
| INF-01 | Verificar toolchain local (Node 20+, pnpm 12, Docker) y documentar versiones                                                | INFRA | XS   | —          | Versiones anotadas en el README                               |
| INF-02 | Arreglar permisos de `backend/node_modules`; que corran `build`, `typecheck`, `lint`, `test` en local                       | INFRA | S    | INF-01     | Los 4 scripts salen en verde en local                         |
| INF-03 | Ejecutar `make` y `make dev`; documentar ambos modos en la wiki                                                             | INFRA | XS   | INF-02     | Instrucciones copiadas/pegadas en wiki                        |
| INF-04 | Levantar instalación limpia (`make fclean && make`) y confirmar 4 contenedores `healthy`                                    | INFRA | S    | INF-03     | `make ps` muestra los 4 en healthy                            |
| INF-05 | Verificar HTTPS y WSS a través de Nginx (8443) con curl y navegador                                                         | INFRA | S    | INF-04     | `curl -k https://localhost:8443/api/health` → 200             |
| INF-06 | Unificar el nombre del servicio de BD (`postgres` vs `database`) en compose, Makefile, README y wiki                        | INFRA | XS   | —          | Un solo nombre en todo el repo                                |
| INF-07 | Ajustar Nginx para WS de larga duración (`proxy_read_timeout`, `proxy_buffering off`, `client_max_body_size` para avatares) | INFRA | XS   | RT-01      | Partida de 5+ min sin cortes de socket                        |
| INF-08 | Documentar variables por servicio y qué es obligatorio en producción                                                        | INFRA | S    | —          | Tabla en wiki: var → servicio → obligatoriedad                |
| INF-09 | Auditar `.gitignore`: ni `.env`, ni certs, ni `node_modules`, ni logs                                                       | INFRA | XS   | —          | `git status` limpio tras un build completo                    |
| INF-10 | Script de seed ejecutable en dev (usuarios demo, logros base)                                                               | INFRA | M    | DB-11      | `make seed` deja datos de prueba                              |
| INF-11 | Health check real: `GET /api/health` consulta la BD y devuelve estado por servicio                                          | INFRA | S    | DB-08      | Respuesta incluye estado de DB                                |
| INF-12 | Documentar limitaciones de los certificados autofirmados y cómo regenerarlos                                                | INFRA | XS   | —          | Sección "HTTPS en local" en wiki                              |
| INF-13 | Verificar en build limpio que `argon2` (módulo nativo) compila y carga dentro del contenedor                                | INFRA | S    | INF-04     | `node -e "require('argon2')"` dentro de `ft_backend` funciona |

### 🧩 M1 — Contratos compartidos & base de código

| ID     | Tarea                                                                                                                                                                                                              | Capa   | Est. | Depende de | Hecho cuando                                                                    |
| :----- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----- | :--- | :--------- | :------------------------------------------------------------------------------ |
| SHR-01 | Decidir y documentar la estrategia de tipos compartidos (paquete local vs. tipos replicados)                                                                                                                       | BE, FE | XS   | —          | ADR breve en la wiki con el porqué                                              |
| SHR-02 | Implementar los tipos base: `UserPublic`, `AuthUser`, `PlayerDTO`, `BombDTO`, `TileDTO`, `GameState`, `ClientToServerEvents`, `ServerToClientEvents`                                                               | BE, FE | M    | SHR-01     | El mismo tipo compila en ambos proyectos                                        |
| SHR-03 | Fijar convenciones: imports ESM con `.js` en backend, naming, estructura de tests, commits                                                                                                                         | BE, FE | S    | SHR-01     | Lista corta en wiki + aplicada en un PR                                         |
| SHR-04 | Crear estructura backend `src/modules/<módulo>/{controller,service,dto}` + `src/common/{guards,decorators,filters,pipes}` — 🟡 ya hay `health/`, `users/`, `auth/`; falta `common/` y unificar bajo `src/modules/` | BE     | S    | SHR-03     | Carpeta creada y `app.module.ts` con módulos reales                             |
| SHR-05 | Crear estructura frontend `src/{api,components,pages,stores,game,locales,types}`                                                                                                                                   | FE     | S    | SHR-03     | Carpetas creadas + README de cada una                                           |
| SHR-06 | Flujo Git: ramas `feat/<modulo>-<id>`, plantilla de PR, 1 revisor, commits convencionales                                                                                                                          | —      | XS   | —          | Plantilla de PR en `.github`                                                    |
| SHR-07 | Checklist de revisión por capa (qué debe mirar el revisor en DB / BE / FE / INFRA)                                                                                                                                 | —      | XS   | SHR-06     | Checklist usada en 3 reviews reales                                             |
| SHR-08 | Cargar todas las IDs de este documento al tablero (GitHub Projects) con columnas y etiquetas                                                                                                                       | —      | XS   | SHR-06     | Enlace al tablero en la wiki                                                    |
| CFG-01 | Instalar `@nestjs/config` con validación de esquema: arrancar sin `JWT_SECRET` debe fallar rápido                                                                                                                  | BE     | S    | SHR-04     | `ConfigModule.forRoot({validate})` y el server no levanta con `.env` incompleto |

### 🗄️ M2 — Prisma / Datos

| ID    | Tarea                                                                                                                                    | Capa | Est. | Depende de | Hecho cuando                                                                               |
| :---- | :--------------------------------------------------------------------------------------------------------------------------------------- | :--- | :--- | :--------- | :----------------------------------------------------------------------------------------- |
| DB-01 | `User`: `password` → `passwordHash String?` (ahora guarda un hash argon2), añadir `avatarUrl String?` y `updatedAt`                      | DB   | S    | —          | Schema actualizado **y** migración de datos que renombra la columna conservando los hashes |
| DB-02 | Decidir el modelado de OAuth (`oauthProvider`/`oauthId` con índice único compuesto o tabla propia)                                       | DB   | S    | DB-01      | Decisión documentada + aplicada                                                            |
| DB-03 | Índices y constraints: `Friendship(userId,status)`, `ChatMessage(senderId,receiverId,createdAt)`, `MatchPlayer(userId)`, unique en OAuth | DB   | S    | DB-01      | Explain plan de las consultas críticas sin seq scan                                        |
| DB-04 | Tabla/columnas de configuración de partida si hacen falta para personalización                                                           | DB   | S    | DB-01      | Soporta blast radius, bombas, velocidad                                                    |
| DB-05 | Migración inicial versionada (`prisma migrate dev --name init`) y commitear `prisma/migrations`                                          | DB   | M    | DB-01      | Carpola de migraciones en git                                                              |
| DB-06 | Cambiar el arranque de producción a `prisma migrate deploy` (Dockerfile + compose)                                                       | DB   | S    | DB-05      | Sin `db push` en ningún sitio                                                              |
| DB-07 | Script de reset de BD para dev (`make reset-db`) que no dependa del volumen viejo                                                        | DB   | XS   | DB-06      | Rebuild limpio y rápido                                                                    |
| DB-08 | `PrismaService`: `enableShutdownHooks`, log de queries lentas, healthcheck de conexión                                                   | DB   | S    | SHR-04     | Cierre limpio y query lenta visible en log                                                 |
| DB-09 | Servicios de acceso a datos por dominio (users, matches, chat, friends, achievements) para no filtrar Prisma a los controladores         | DB   | M    | DB-05      | Ningún controlador importa `@prisma/client`                                                |
| DB-10 | Tests de acceso a datos (unit con mock + e2e contra Postgres de test)                                                                    | DB   | M    | DB-09      | `pnpm test` cubre los repositorios                                                         |
| DB-11 | Seed de logros y catálogos base (`first_blood`, `survivor`, `hat_trick`…)                                                                | DB   | M    | DB-05      | `prisma/seed.ts` versionado                                                                |
| DB-12 | ERD del esquema en Mermaid, listo para el README                                                                                         | DOC  | S    | DB-01      | Diagrama pegado en el README                                                               |

### 🔐 M3 — Auth & Sesión

**Backend**

| ID        | Tarea                                                                                                                                                                       | Capa | Est. | Depende de       | Hecho cuando                                                                 |
| :-------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--- | :--- | :--------------- | :--------------------------------------------------------------------------- |
| AUTH-B-01 | 🟡 Instalar lo que falta: `@nestjs/jwt`, `@nestjs/passport`, `passport-jwt`, `cookie-parser` _(argon2, `class-validator` y `class-transformer` ya están)_                   | BE   | S    | —                | Deps en `package.json` y módulo importable                                   |
| AUTH-B-02 | 🟡 Completar DTOs: `LoginDto` y refinar `RegisterDto` (username sin espacios, password con regla de complejidad)                                                            | BE   | S    | AUTH-B-01        | Tests de DTO válidos e inválidos en verde                                    |
| AUTH-B-03 | 🔴 **URGENTE** Registrar el `ValidationPipe` global en `main.ts` con `whitelist`, `forbidNonWhitelisted`, `transform` — hoy los decoradores de `RegisterDto` no se ejecutan | BE   | XS   | SHR-04           | `POST /api/auth/register` con `{}` o email inválido devuelve **400**, no 201 |
| AUTH-B-04 | 🟡 Terminar `register`: escribir en `passwordHash` (ver `DB-01`), transacción, mensaje de error estable, tests                                                              | BE   | M    | AUTH-B-03, DB-01 | Registro OK, 409 en duplicado y usuario persistido solo con hash             |
| AUTH-B-05 | `AuthService.login` + `POST /api/auth/login` (mensaje genérico, sin filtrar si el usuario existe)                                                                           | BE   | M    | AUTH-B-04        | Credenciales malas → 401 genérico                                            |
| AUTH-B-06 | Firmar JWT y emitir cookie `HttpOnly` + `Secure` + `SameSite=Lax` + `Path=/`, con expiración definida                                                                       | BE   | M    | AUTH-B-05        | `Set-Cookie` correcto en la respuesta                                        |
| AUTH-B-07 | `JwtStrategy` + `JwtAuthGuard` que lee el token de las cookies                                                                                                              | BE   | M    | AUTH-B-06        | Ruta protegida sin cookie → 401                                              |
| AUTH-B-08 | `GET /api/auth/me` (nunca expone `passwordHash`) y `POST /api/auth/logout` (limpia cookie)                                                                                  | BE   | S    | AUTH-B-07        | `/me` devuelve solo campos públicos                                          |
| AUTH-B-09 | `GET /api/auth/status` público (hay sesión o no)                                                                                                                            | BE   | XS   | AUTH-B-07        | 200 siempre, con `{authenticated:boolean}`                                   |
| AUTH-B-10 | Decoradores `@CurrentUser()` y `@Public()` + guard global con rutas públicas por defecto                                                                                    | BE   | S    | AUTH-B-07        | Todo nuevo endpoint queda protegido por defecto                              |
| AUTH-B-11 | Hardening: helmet, límite de tamaño de body, rate limit en `/auth/login` y `/auth/register`                                                                                 | BE   | S    | AUTH-B-05        | 429 tras N intentos; headers de helmet presentes                             |
| AUTH-B-12 | Tests unitarios (hash/verify, expiración, DTOs) y e2e del flujo completo con cookies                                                                                        | QA   | M    | AUTH-B-08        | Suite e2e en verde                                                           |
| AUTH-B-13 | Código de error estable para sesión expirada (p. ej. `SESSION_EXPIRED`) que el front pueda diferenciar                                                                      | BE   | XS   | AUTH-B-08        | Front distingue "expirada" de "sin sesión"                                   |
| AUTH-B-14 | Filter global de excepciones con formato de error uniforme `{ statusCode, error, message }` para que el frontend pueda mapear errores                                       | BE   | S    | AUTH-B-03        | Ningún endpoint devuelve dos formatos distintos de error                     |

**Frontend**

| ID        | Tarea                                                                                                       | Capa | Est. | Depende de           | Hecho cuando                                             |
| :-------- | :---------------------------------------------------------------------------------------------------------- | :--- | :--- | :------------------- | :------------------------------------------------------- |
| AUTH-F-01 | Instalar `axios`, `zustand`, `react-router-dom`, `socket.io-client`                                         | FE   | S    | —                    | Deps instaladas y `pnpm run build` en verde              |
| AUTH-F-02 | `src/api/client.ts`: `baseURL` desde `VITE_API_URL`, `withCredentials:true`, interceptor de 401             | FE   | S    | SHR-05               | Ningún componente hace `fetch` a pelo                    |
| AUTH-F-03 | `useAuthStore` (user, isLoading, error) + `checkAuth()` en el arranque de la app                            | FE   | M    | AUTH-F-02            | F5 mantiene la sesión si la cookie es válida             |
| AUTH-F-04 | Página de login: validación de formulario, estados de carga y error, foco al error                          | FE   | M    | AUTH-F-03            | Login válido → ruta de juego                             |
| AUTH-F-05 | Página de registro: validación (email, username, contraseña, confirmación) y feedback de errores del server | FE   | M    | AUTH-B-04            | Errores del backend se muestran sin crashear             |
| AUTH-F-06 | `<ProtectedRoute>` + redirección con `?redirect=` para volver a la ruta pedida                              | FE   | S    | AUTH-F-04            | Ruta protegida sin sesión → `/login` y vuelve al destino |
| AUTH-F-07 | Manejo de sesión expirada: limpiar store, aviso y redirección                                               | FE   | S    | AUTH-B-13, AUTH-F-03 | Al expirar el JWT el usuario vuelve a login limpio       |
| AUTH-F-08 | Test manual documentado: registro → login → F5 → sesión persistente (cookie HttpOnly no visible en JS)      | QA   | XS   | AUTH-F-06            | Checklist en verde y video/screenshot                    |

### 👤 M4 — Users, Perfil & Amigos

**Backend**

| ID        | Tarea                                                                                                                                                         | Capa | Est. | Depende de        | Hecho cuando                                         |
| :-------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------ | :--- | :--- | :---------------- | :--------------------------------------------------- |
| USER-B-00 | 🔴 **URGENTE** Eliminar el endpoint de depuración `GET /api/users/first_user` (y `UsersService.getUser`)                                                      | BE   | XS   | —                 | Ya no existe en `main` ni en el código               |
| USER-B-01 | 🟡 `UsersModule` + `UsersService`: faltan los DTO de perfil y hay que dejar de filtrar emails                                                                 | BE   | M    | SHR-04, DB-09     | Módulo registrado en `app.module.ts`                 |
| USER-B-02 | `GET /api/users/me` y `PATCH /api/users/me` (username, avatarUrl)                                                                                             | BE   | M    | USER-B-01         | Editar perfil persiste y se refleja en `/me`         |
| USER-B-03 | `GET /api/users/:username` perfil público (sin email, sin hash)                                                                                               | BE   | S    | USER-B-01         | 404 si no existe; nunca filtra email                 |
| USER-B-04 | Buscar usuarios con paginación y filtro                                                                                                                       | BE   | S    | USER-B-01         | `?q=&page=&limit=` responde paginado                 |
| USER-B-05 | `FriendshipService`: solicitar, aceptar, rechazar, eliminar, bloquear                                                                                         | BE   | M    | DB-03             | Máquina de estados completa                          |
| USER-B-06 | `GET /api/users/me/friends` con estado online de cada amigo                                                                                                   | BE   | S    | USER-B-05, RT-05  | Lista con online/offline real                        |
| USER-B-07 | Servicio de presencia: marcar online al conectar socket y offline con gracia                                                                                  | BE   | S    | RT-05             | Desconexiones no dejan usuarios "online" eternos     |
| USER-B-08 | Subida de avatar (multipart, validar tipo/tamaño, almacenamiento y fallback por defecto)                                                                      | BE   | M    | USER-B-02, INF-07 | Avatar visible; archivo inválido → 400               |
| USER-B-09 | Reglas de username: unicidad, cambios reserved, longitud y caracteres                                                                                         | BE   | S    | USER-B-02         | Nombres duplicados o inválidos → 400/409             |
| USER-B-10 | Tests e2e de amistades: auto-amistad, duplicado, bloqueado, no autorizado                                                                                     | QA   | M    | USER-B-05         | Matriz de casos cubierta                             |
| USER-B-11 | 🔴 **URGENTE** `GET /api/users` no debe devolver `email`: quitarlo del `select` y paginar (quedará protegido solo cuando exista el guard global, `AUTH-B-10`) | BE   | S    | —                 | La respuesta nunca incluye emails, con ni sin sesión |

**Frontend**

| ID        | Tarea                                                                     | Capa | Est. | Depende de           | Hecho cuando                                    |
| :-------- | :------------------------------------------------------------------------ | :--- | :--- | :------------------- | :---------------------------------------------- |
| USER-F-01 | Página de perfil público con estadísticas (placeholder OK al principio)   | FE   | M    | USER-B-03            | Perfil accesible desde el chat y el leaderboard |
| USER-F-02 | Perfil propio editable: username, avatar con preview y progreso de subida | FE   | M    | USER-B-02            | Cambios reflejados sin recargar                 |
| USER-F-03 | `useUsersStore` + `usersApi` (perfil, búsqueda, amigos, avatar)           | FE   | S    | AUTH-F-02            | Sin fetches sueltos en componentes              |
| USER-F-04 | Lista de amigos con punto online/offline actualizado por socket           | FE   | M    | USER-B-06, RT-F-01   | El estado cambia sin recargar                   |
| USER-F-05 | Flujo de añadir amigo: buscar → enviar solicitud → ver pendientes         | FE   | M    | USER-F-03, USER-B-05 | Solicitud y aceptación reflected en la UI       |
| USER-F-06 | Componente `Avatar` con fallback por defecto cuando no hay imagen         | FE   | S    | USER-B-08            | Nunca se ve un icono roto                       |
| USER-F-07 | Estados de carga, vacío y error en todas las vistas de usuario            | FE   | S    | USER-F-01            | Ninguna vista queda en blanco                   |

### 📡 M5 — Realtime Gateway

| ID      | Tarea                                                                                          | Capa | Est. | Depende de         | Hecho cuando                                          |
| :------ | :--------------------------------------------------------------------------------------------- | :--- | :--- | :----------------- | :---------------------------------------------------- |
| RT-01   | Instalar `@nestjs/websockets`, `@nestjs/platform-socket.io`, `socket.io`                       | RT   | S    | —                  | Gateway mínimo levanta y acepta conexiones            |
| RT-02   | `EventsGateway` base con `handleConnection` / `handleDisconnect` y namespace                   | RT   | M    | RT-01              | Reconexión y cierre sin fugas                         |
| RT-03   | Autenticar el handshake: parsear cookie del handshake, validar JWT, rechazar con `next(error)` | RT   | M    | AUTH-B-07          | Socket sin cookie válida no entra                     |
| RT-04   | Eventos `ping`/`pong` y `server_time` para medir latencia                                      | RT   | S    | RT-02              | Latencia medida desde el navegador vía Nginx          |
| RT-05   | Registro de sockets por usuario y presencia (mapa `userId → sockets`)                          | RT   | M    | RT-02              | Varias pestañas del mismo usuario no rompen el estado |
| RT-06   | Validación de payloads WS con los mismos esquemas que REST                                     | RT   | S    | AUTH-B-03          | Payload inválido → error, no excepción                |
| RT-07   | Manejo de errores de WS: eventos desconocidos, excepciones y rate limit por socket             | RT   | S    | RT-02              | Errores visibles en log, sin tumbar el gateway        |
| RT-08   | Reconexión y resync: al volver, el cliente pide el estado y lo recibe completo                 | RT   | M    | RT-05              | Cliente reconectado ve el estado correcto             |
| RT-09   | Tests e2e de gateway (supertest + socket.io-client con cookie en handshake)                    | QA   | M    | RT-03              | Suite en verde                                        |
| RT-10   | Instrumentación: latencia por evento, conexiones activas, logging estructurado                 | RT   | S    | RT-07              | Métricas visibles en `/api/health` o log              |
| RT-11   | Documentar el contrato de eventos (evento → payload → respuesta → quién lo escucha)            | DOC  | S    | RT-04              | Tabla en wiki                                         |
| RT-F-01 | `useSocketStore`: instancia única, ciclo de vida y estado de conexión                          | FE   | M    | AUTH-F-01          | Un solo socket por pestaña                            |
| RT-F-02 | Conectar solo si hay sesión; reconexión con backoff exponencial                                | FE   | S    | RT-F-01, AUTH-F-03 | Reconecta solo tras caída de red                      |
| RT-F-03 | Indicador online/offline en la Navbar                                                          | FE   | S    | RT-F-01            | Punto verde/rojo real                                 |
| RT-F-04 | Hook tipado `useSocketEvent(event, handler)` para evitar listeners duplicados                  | FE   | S    | SHR-02             | Sin listeners huérfanos al desmontar                  |
| RT-F-05 | Medidor de latencia en modo debug (`?debug=1`)                                                 | FE   | XS   | RT-04              | ms de latencia visibles                               |

### 💣 M6 — Game Engine (server-authoritative)

| ID        | Tarea                                                                                   | Capa   | Est. | Depende de           | Hecho cuando                                           |
| :-------- | :-------------------------------------------------------------------------------------- | :----- | :--- | :------------------- | :----------------------------------------------------- |
| GAME-B-01 | `GameModule` + registro de partidas en memoria                                          | BE     | M    | SHR-04               | Se pueden crear y destruir partidas                    |
| GAME-B-02 | Generación de mapa: simetría, spawns seguros, muros irrompibles y rompibles             | BE     | M    | GAME-B-01            | Mapas reproducibles con seed                           |
| GAME-B-03 | Representación de la cuadrícula + helpers de coordenada ↔ tile                          | BE     | M    | GAME-B-02            | Consultas de tile tipadas y testables                  |
| GAME-B-04 | Loop autoritativo de 20–30 ticks/s con arranque y parada por partida                    | BE     | M    | GAME-B-01            | Tick constante medido, sin drift ni timers huérfanos   |
| GAME-B-05 | Movimiento validado en servidor: colisión con muros y jugadores, velocidad configurable | BE     | L    | GAME-B-03, GAME-B-04 | El cliente no puede atravesar muros ni otros jugadores |
| GAME-B-06 | Bombas: límite por jugador, temporizador y propagación en cruz con alcance              | BE     | L    | GAME-B-04            | Alcance configurable y correcto en cada dirección      |
| GAME-B-07 | Explosiones: destrucción de bloques alcanzables, daño y eliminación                     | BE     | L    | GAME-B-06            | Cadena de explosiones correcta y test de casos límite  |
| GAME-B-08 | Casos límite: bomba bajo el jugador, doble explosión, jugador atrapado                  | BE     | M    | GAME-B-07            | Sin crashes ni estados imposibles                      |
| GAME-B-09 | Condiciones de victoria/derrota y cierre de partida                                     | BE     | M    | GAME-B-07            | La partida termina y anuncia ganador                   |
| GAME-B-10 | Broadcast de estado por tick + eventos discretos (bomba, explosión, muerte)             | RT     | M    | GAME-B-04            | El cliente se reconstruye solo con lo recibido         |
| GAME-B-11 | Anti-cheat: el cliente solo manda intención; validar rangos y tamaño de mensajes        | BE     | M    | RT-06, GAME-B-05     | Payload manipulado se rechaza                          |
| GAME-B-12 | Tests unitarios deterministas del loop (reloj inyectado) para colisión y explosión      | QA     | L    | GAME-B-08            | Casos límite cubiertos sin esperas reales              |
| GAME-B-13 | Persistir resultado al terminar: `Match`, `MatchPlayer`, kills, ganador, XP             | DB, BE | M    | GAME-B-09, DB-05     | El historial aparece en el perfil                      |
| GAME-B-14 | Reconexión a partida en curso con tiempo de gracia                                      | RT     | M    | RT-08, GAME-B-04     | El jugador vuelve a su partida                         |
| GAME-B-15 | Limpieza de partidas terminadas/abandonadas y liberación de memoria                     | BE     | S    | GAME-B-09            | Sin fuga de memoria tras 100 partidas                  |
| GAME-B-16 | Personalización: blast radius, nº de bombas, velocidad y velocidad de tick por partida  | BE     | M    | GAME-B-06            | Configuración aplica en partida                        |

### 🚪 M7 — Lobby & Matchmaking

**Backend**

| ID         | Tarea                                                                         | Capa   | Est. | Depende de                   | Hecho cuando                                  |
| :--------- | :---------------------------------------------------------------------------- | :----- | :--- | :--------------------------- | :-------------------------------------------- |
| LOBBY-B-01 | Sala en memoria: id, jugadores, slots, estado y configuración                 | BE     | M    | RT-02                        | Estructura probable y con TTL                 |
| LOBBY-B-02 | Eventos de sala: crear, unirse, salir, listar (con límite de 4)               | RT     | M    | LOBBY-B-01                   | 5º jugador rechazado con error claro          |
| LOBBY-B-03 | Ready/unready + arranque cuando hay mínimo de jugadores                       | RT     | S    | LOBBY-B-02                   | Cuenta atrás y arranque                       |
| LOBBY-B-04 | Kick, transferencia de host y reasignación de slots                           | RT     | S    | LOBBY-B-02                   | El host puede salir sin bloquear la sala      |
| LOBBY-B-05 | Desconexión en sala: liberar slot, pausa y estado para el resto               | RT     | S    | LOBBY-B-02                   | Los demás siguen jugando                      |
| LOBBY-B-06 | Matchmaking rápido por nivel/XP con asignación automática de sala             | RT     | M    | LOBBY-B-01                   | Empareja porcriteria sin intervención manual  |
| LOBBY-B-07 | Invitaciones directas a partida (a amigos o por usuario)                      | RT     | S    | LOBBY-B-02, USER-B-05        | Receptor se une con un clic                   |
| LOBBY-B-08 | Transición sala → partida: crear `Match` en BD, arrancar loop, unir a la room | BE, RT | M    | GAME-B-01, DB-05, LOBBY-B-03 | Todos los clientes entran en la misma partida |

**Frontend**

| ID         | Tarea                                                             | Capa | Est. | Depende de | Hecho cuando                                |
| :--------- | :---------------------------------------------------------------- | :--- | :--- | :--------- | :------------------------------------------ |
| LOBBY-F-01 | Vista de salas: listar, crear, unirse, con estado en vivo         | FE   | M    | LOBBY-B-02 | Refleja cambios sin recargar                |
| LOBBY-F-02 | Sala de espera: slots, ready, countdown y chat rápido             | FE   | M    | LOBBY-B-03 | Se ve quién está listo y cuántos faltan     |
| LOBBY-F-03 | Pantalla de "conectando a partida" y errores de sala recuperables | FE   | S    | LOBBY-F-01 | Error de sala no deja la pantalla en blanco |
| LOBBY-F-04 | Invitaciones entrantes (modal/toast) y unirse en un clic          | FE   | S    | LOBBY-B-07 | Notificación visible y accionable           |

### 💬 M8 — Chat & Social

**Backend**

| ID        | Tarea                                                          | Capa   | Est. | Depende de       | Hecho cuando                             |
| :-------- | :------------------------------------------------------------- | :----- | :--- | :--------------- | :--------------------------------------- |
| CHAT-B-01 | `ChatService` + persistencia de `ChatMessage` (REST + eventos) | BE, DB | M    | DB-09            | Mensajes sobreviven a recargar           |
| CHAT-B-02 | Chat global por broadcast con validación de longitud y saneado | RT     | S    | CHAT-B-01        | Límite aplicado y texto saneado          |
| CHAT-B-03 | Mensajes privados 1-a-1 por socket con confirmación de entrega | RT     | M    | CHAT-B-01, RT-05 | Solo los dos extremos reciben el mensaje |
| CHAT-B-06 | Anti-spam: rate limit por usuario y longitud máxima            | BE     | S    | CHAT-B-02        | 429 y mensaje de espera                  |

**Frontend**

| ID        | Tarea                                                                       | Capa | Est. | Depende de | Hecho cuando                             |
| :-------- | :-------------------------------------------------------------------------- | :--- | :--- | :--------- | :--------------------------------------- |
| CHAT-F-01 | `useChatStore` + `chatApi`                                                  | FE   | S    | AUTH-F-02  | Estado accesible desde cualquier vista   |
| CHAT-F-02 | Chat global con autoscroll y estado vacío                                   | FE   | M    | CHAT-B-02  | Mensajes nuevos sin recargar             |
| CHAT-F-03 | Chat privado con lista de conversaciones y contador de no leídas            | FE   | M    | CHAT-B-03  | No se mezclan conversaciones             |
| CHAT-F-04 | Chat integrado dentro de la vista de partida y de la sala                   | FE   | S    | CHAT-F-02  | Se usa durante la partida                |
| CHAT-F-06 | Renderizado seguro (sin `dangerouslySetInnerHTML` sin sanear) + test de XSS | QA   | S    | CHAT-F-02  | Un `<script>` enviado aparece como texto |

### 📊 M9 — Estadísticas, Logros & Leaderboard

**Backend**

| ID        | Tarea                                                                                  | Capa | Est. | Depende de | Hecho cuando                         |
| :-------- | :------------------------------------------------------------------------------------- | :--- | :--- | :--------- | :----------------------------------- |
| STAT-B-01 | Servicio de estadísticas derivadas de partidas (victorias, derrotas, kills, ratio, XP) | BE   | M    | GAME-B-13  | Cálculo correcto con datos de prueba |
| STAT-B-02 | `GET /api/users/:username/stats` y `GET /api/users/me/matches` (historial paginado)    | BE   | S    | STAT-B-01  | Endpoints responden y paginan        |
| STAT-B-03 | `GET /api/leaderboard` con orden por XP o victorias y filtros                          | BE   | S    | STAT-B-01  | Ranking correcto con paginación      |
| STAT-B-04 | Recompensa de XP y subida de nivel al ganar                                            | BE   | S    | STAT-B-01  | XP sube solo al ganar                |

**Frontend**

| ID        | Tarea                                                               | Capa | Est. | Depende de | Hecho cuando                  |
| :-------- | :------------------------------------------------------------------ | :--- | :--- | :--------- | :---------------------------- |
| STAT-F-01 | Vista de estadísticas con gráficos ligeros (CSS o librería pequeña) | FE   | M    | STAT-B-02  | Gráficos con datos reales     |
| STAT-F-02 | Tabla de historial de partidas con paginación                       | FE   | S    | STAT-B-02  | Se puede paginar el historial |
| STAT-F-03 | Leaderboard con el usuario actual resaltado                         | FE   | M    | STAT-B-03  | Destaca tu fila               |
| STAT-F-05 | Indicador de nivel y progreso de XP en perfil y navbar              | FE   | S    | STAT-B-04  | Barra de progreso visible     |

### 🏆 M10 — Torneos (extra)

| ID  | Tarea | Capa | Est. | Depende de | Hecho cuando |
| :-- | :---- | :--- | :--- | :--------- | :----------- |

### 🤖 M11 — AI Bot (extra)

| ID  | Tarea | Capa | Est. | Depende de | Hecho cuando |
| :-- | :---- | :--- | :--- | :--------- | :----------- |

### 🎨 M12 — Frontend Shell, UI & i18n

| ID    | Tarea                                                                                                            | Capa | Est. | Depende de       | Hecho cuando                                                  |
| :---- | :--------------------------------------------------------------------------------------------------------------- | :--- | :--- | :--------------- | :------------------------------------------------------------ |
| FE-01 | Tailwind instalado y configurado (PostCSS, autoprefixer, tema y paleta)                                          | FE   | S    | —                | Clases utilitarias funcionando                                |
| FE-02 | Design system mínimo: `Button`, `Input`, `Card`, `Modal`, `Toast`, `Badge`, `Spinner`, `Avatar`, `Tabs`, `Table` | FE   | M    | FE-01            | 10 componentes reutilizables (módulo menor)                   |
| FE-03 | Layout shell: Navbar + Footer con enlaces legales + contenedor responsive                                        | FE   | M    | FE-02, AUTH-F-03 | Navegación real en todas las vistas                           |
| FE-04 | Router con rutas y pantalla 404 / error boundary                                                                 | FE   | M    | SHR-05           | URL desconocida muestra 404                                   |
| FE-05 | Estados de carga (skeletons) y manejo global de errores                                                          | FE   | S    | FE-04            | Ninguna acción deja la UI colgada                             |
| FE-06 | `locales/{en,es,it}.ts` (EN/ES/IT) + `useLanguageStore` + switcher de idioma en el header                        | FE   | M    | FE-02            | Tres idiomas cambiables en caliente y la preferencia persiste |
| FE-07 | Accesibilidad básica: foco visible, labels, contraste y teclado en menús y modales                               | FE   | M    | FE-02            | Se navega todo con teclado                                    |
| FE-08 | Responsive: revisión en móvil y tablet de todas las vistas                                                       | FE   | S    | FE-03            | Sin desbordes horizontales                                    |
| FE-09 | Sustituir el starter de Vite (`App.tsx`) por el shell real y borrar assets del scaffold                          | FE   | S    | FE-03            | No queda rastro de "Get started"                              |
| FE-10 | Branding: favicon, título y textos de cabecera propios                                                           | FE   | XS   | FE-03            | Identidad del proyecto en el navegador                        |

### 🕹️ M13 — Frontend Game Client (Pixi)

| ID        | Tarea                                                                       | Capa | Est. | Depende de | Hecho cuando                                |
| :-------- | :-------------------------------------------------------------------------- | :--- | :--- | :--------- | :------------------------------------------ |
| GAME-F-01 | `GameViewport` con Pixi: init, `ResizeObserver`, cleanup completo           | FE   | M    | RT-F-01    | Canvas único, se destruye al salir          |
| GAME-F-02 | Escena del mapa: capas de tiles, carga de assets yplaceholders              | FE   | M    | GAME-F-01  | Mapa visible y escalable                    |
| GAME-F-03 | Render de jugadores (posición interpolada, color e id)                      | FE   | M    | GAME-F-01  | Los 4 jugadores se distinguen               |
| GAME-F-04 | Render de bombas con temporizador y animación de explosión                  | FE   | M    | GAME-F-03  | Animaciones sincronizadas con el server     |
| GAME-F-05 | Interpolación de posiciones entre estados para evitar tirones               | FE   | M    | GAME-F-03  | Movimiento fluido con latencia              |
| GAME-F-06 | Input de teclado → `player_move` / `drop_bomb` (con `preventDefault`)       | FE   | M    | GAME-F-01  | Se controla sin scroll ni repeat espurio    |
| GAME-F-07 | HUD: vida, bombas, alcance, tiempo y jugadores restantes                    | FE   | M    | GAME-F-03  | HUD refleja el estado real                  |
| GAME-F-08 | Pantallas de muerte, victoria y derrota, y vuelta al lobby                  | FE   | S    | GAME-F-07  | Flujo de fin de partida completo            |
| GAME-F-09 | Rendimiento: medir FPS, pooling de objetos y sin recrear texturas por frame | FE   | M    | GAME-F-04  | 60 FPS estables con 4 jugadores             |
| GAME-F-10 | Escala del canvas y assets de mejor calidad (opcional)                      | FE   | S    | GAME-F-02  | Se ve bien a distintos tamaños              |
| GAME-F-11 | Overlay de reconexión durante una caída de red                              | FE   | S    | RT-08      | El jugador no pierde la partida en silencio |
| GAME-F-12 | Prueba manual de 4 clientes sincronizados sin desync                        | QA   | M    | GAME-F-09  | 4 ventanas, 0 desync, documentado           |

### 📄 M14 — Legal, README & Wiki

| ID     | Tarea                                                                                                          | Capa    | Est. | Depende de | Hecho cuando                                     |
| :----- | :------------------------------------------------------------------------------------------------------------- | :------ | :--- | :--------- | :----------------------------------------------- |
| DOC-01 | Páginas `/terms-of-service` y `/privacy-policy` con contenido real y enlaces en el footer (**obligatorio 42**) | FE, DOC | M    | FE-03      | Ambas visibles desde el footer, con texto propio |
| DOC-02 | `README.md` raíz: cabecera obligatoria en cursiva + descripción + instrucciones + prerequisites                | DOC     | M    | INF-03     | Un clone limpio arranca con un comando           |
| DOC-03 | README: roles del equipo, metodología y herramientas de PM                                                     | DOC     | S    | DOC-02     | Responde a las preguntas de evaluación           |
| DOC-04 | README: ERD del esquema y features mapeadas a cada responsable                                                 | DOC     | M    | DB-12      | Diagrama + tabla de features                     |
| DOC-05 | README: tabla módulo → puntos, justificación técnica y uso de IA                                               | DOC     | M    | —          | Todas las notas del subject cubiertas            |
| DOC-06 | README: contribuciones individuales y retos superados                                                          | DOC     | M    | —          | Uno por persona, específico                      |
| DOC-07 | Wiki: actualizar `HOME`, `ROADMAP` y `FASE1` con el estado real y enlaces                                      | DOC     | S    | DOC-02     | La wiki no contradice el código                  |
| DOC-08 | Guía de contribución y proceso de PR en la wiki                                                                | DOC     | S    | SHR-06     | Sigue el flujo un contributor nuevo              |
| DOC-09 | Ensayo de defensa: guion de demo de 5–8 min + FAQ de evaluación                                                | DOC     | M    | QA-05      | Ensayo hecho por el equipo                       |

### ✅ M15 — QA & Verificación

| ID    | Tarea                                                                                   | Capa | Est. | Depende de            | Hecho cuando                                       |
| :---- | :-------------------------------------------------------------------------------------- | :--- | :--- | :-------------------- | :------------------------------------------------- |
| QA-01 | Script de verificación: install → build → typecheck → lint → tests de ambos proyectos   | QA   | S    | INF-02                | Un comando valida todo                             |
| QA-02 | Tests e2e del flujo de auth: registro → login → cookie → `/me` → logout                 | QA   | M    | AUTH-B-12             | Suite e2e en verde                                 |
| QA-03 | Tests e2e de partida completa: 2 clientes → lobby → partida → fin → estadísticas        | QA   | L    | GAME-B-13, LOBBY-B-08 | Flujo cubierto de punta a punta                    |
| QA-04 | Cero errores ni warnings en la consola de Chrome en todas las vistas                    | QA   | S    | FE-03                 | Checklist por vista en verde                       |
| QA-05 | Prueba multiusuario: 4 navegadores, partida completa, sin desync ni corrupción          | QA   | L    | GAME-F-12             | Grabado y documentado (**requisito 42**)           |
| QA-06 | Prueba de reconexión: cortar backend, reconectar y recuperar la partida                 | QA   | M    | GAME-B-14             | El jugador vuelve a su partida                     |
| QA-07 | Revisión de seguridad: cookies, headers, helmet, validación de inputs, secretos         | QA   | M    | AUTH-B-11             | Sin hallazgos abiertos                             |
| QA-08 | Rendimiento: 4 clientes, latencia media, tamaño de mensajes y FPS                       | QA   | M    | GAME-F-09             | Números medidos y documentados                     |
| QA-09 | Accesibilidad básica: navegación por teclado y reader + revisión de contraste           | QA   | S    | FE-07                 | Sin bloqueos para teclado                          |
| QA-10 | Checklist final de Definition of Done con evidencia por punto del subject               | QA   | S    | —                     | Cada punto tiene captura o log                     |
| QA-11 | Demo de spectator: entrar a una partida en curso y ver el tablero completo              | QA   | M    | SPEC-F-01             | El espectador ve la partida sin input y sin desync |
| QA-12 | Demo de Practice Mode: jugar 1 vs 1 vs bot en su cola propia, sin tocar lobbies humanos | QA   | M    | AI-06                 | Se juega solo y los lobbies humanos quedan vacíos  |

### 👁️ M16 — Spectador (bonus)

_ Cubre los dos casos que implica el requisito: un jugador eliminado que sigue viendo su partida, y un usuario que entra a un juego ya en curso. Este último caso **exige un snapshot completo al entrar**, no solo deltas por tick, o el espectador ve un tablero vacío._

| ID        | Tarea                                                                                                  | Capa | Est. | Depende de            | Hecho cuando                                                  |
| :-------- | :----------------------------------------------------------------------------------------------------- | :--- | :--- | :-------------------- | :------------------------------------------------------------ |
| SPEC-B-01 | Rol `spectator` en el socket: mismo handshake autenticado, pero sin permiso para emitir input de juego | RT   | M    | RT-03, GAME-B-13      | Un socket spectator no puede ejecutar `move` ni `drop_bomb`   |
| SPEC-B-02 | Endpoint/evento `get_full_state` y emisión del snapshot completo al entrar en una partida en curso     | RT   | M    | SPEC-B-01, RT-08      | Un espectador que entra tarde ve el tablero completo de golpe |
| SPEC-B-03 | Entrar como espectador a una partida en curso desde el lobby (sin ocupar slot de jugador)              | RT   | S    | SPEC-B-01, LOBBY-B-02 | El espectador no cuenta como jugador ni altera el max de 4    |
| SPEC-B-04 | Conversión de jugador eliminado a espectador de su propia partida                                      | RT   | S    | SPEC-B-01, GAME-B-09  | Al morir, el cliente pasa a modo espectador sin salir         |
| SPEC-F-01 | Vista de espectador reutilizando el `GameViewport` de Pixi, con input deshabilitado                    | FE   | M    | SPEC-B-02, GAME-F-01  | La partida se ve igual que como jugador, pero sin controles   |
| SPEC-F-02 | Botón "espectar" en la lista de partidas en curso y en la pantalla de muerte                           | FE   | S    | SPEC-F-01, LOBBY-F-01 | Un usuario autenticado puede ver una partida ajena en un clic |
| SPEC-F-03 | Indicador visual de "espectador" y contador de espectadores en el HUD                                  | FE   | XS   | SPEC-F-01             | El cliente distingue espectador de jugador                    |

### 🟢 §5.1 Tablero de extras (0 puntos, fuera del plan)

#### 🎮 Customización — power-ups (0 pts)

_Recogibles con efecto real en partida. `GAME-B-16` (blast radius, velocidad de tick) **sí** se mantiene en el bloque 5 porque el subject lo nombra como requisito de *clear rules*._

| ID        | Tarea                          | Capa | Est. | Depende de | Hecho cuando               |
| :-------- | :----------------------------- | :--- | :--: | :--------- | :------------------------- |
| GAME-B-17 | Power-ups / bloques especiales | BE   |  M   | GAME-B-16  | Recogibles con efecto real |

#### 🤖 Practice Mode — M11 (0 pts)

_1 vs 1 vs bot en **cola y sala propias**. Nunca rellena lobbies humanos._

| ID    | Tarea                                                                                                    | Capa | Est. | Depende de        | Hecho cuando                                                    |
| :---- | :------------------------------------------------------------------------------------------------------- | :--- | :--: | :---------------- | :-------------------------------------------------------------- |
| AI-01 | Interfaz de bot con el mismo contrato de jugador (entrada y salida)                                      | BE   |  M   | GAME-B-05         | Bot se mueve con las mismas reglas que un humano                |
| AI-02 | Pathfinding A\* o BFS sobre la cuadrícula con obstáculos dinámicos                                       | BE   |  M   | GAME-B-03         | Encuentra rutas válidas                                         |
| AI-03 | Evaluación de peligro: matriz de zonas de explosión con temporizadores de bomba                          | BE   |  L   | GAME-B-07, AI-02  | El bot no muere por no esquivar                                 |
| AI-04 | Selección de objetivo: bloque rompible más cercano, jugador o huida                                      | BE   |  M   | AI-02, AI-03      | Decisiones con sentido                                          |
| AI-05 | Política de decisión (huir > colocar bomba > moverse) con algo de aleatoriedad                           | BE   |  M   | AI-04             | Comportamiento no determinista pero competente                  |
| AI-06 | Modo práctica: cola y sala separadas para 1 vs 1 vs bot — los lobbies humanos nunca se rellenan con bots | BE   |  S   | LOBBY-B-01, AI-01 | Se puede jugar solo vs bot; los lobbies humanos quedan intactos |
| AI-07 | Tests: el bot no se atasca y sobrevive N ticks en mapa dado                                              | QA   |  M   | AI-05             | Tests en verde, sin flakiness                                   |
| AI-08 | Registro de la decisión tomada (motivo + peligro detectado) para poder explicar el comportamiento        | BE   |  S   | AI-05             | Cada movimiento del bot se registra con su razón                |

#### 📊 Gamificación — logros (0 pts)

_Logros y catálogo. El XP / progression ya puntúa dentro del minor de estadísticas._

| ID        | Tarea                                                                                 | Capa   | Est. | Depende de           | Hecho cuando                   |
| :-------- | :------------------------------------------------------------------------------------ | :----- | :--: | :------------------- | :----------------------------- |
| STAT-B-05 | Catálogo de logros + seeding (first_blood, survivor, hat_trick, win_streak, marathon) | DB     |  M   | DB-11                | 5+ logros definidos            |
| STAT-B-06 | Evaluación de logros al terminar partida + evento de logro desbloqueado               | BE, RT |  M   | STAT-B-05, GAME-B-13 | Logro llega al cliente en vivo |
| STAT-B-07 | `GET /api/users/:username/achievements` y propias                                     | BE     |  S   | STAT-B-05            | Logros con fecha de obtención  |
| STAT-F-04 | Vista de logros (bloqueado/desbloqueado) y toast al desbloquear en partida            | FE     |  M   | STAT-B-07, STAT-B-06 | Toast + perfil actualizado     |

#### 🏆 Torneos — M10 (0 pts)

_Bracket de 8 jugadores reutilizando el matchmaking existente._

| ID       | Tarea                                                                        | Capa | Est. | Depende de       | Hecho cuando                      |
| :------- | :--------------------------------------------------------------------------- | :--- | :--: | :--------------- | :-------------------------------- |
| TRN-B-01 | Servicio de torneo: crear, unirse, estados (`OPEN`/`IN_PROGRESS`/`FINISHED`) | BE   |  M   | DB-04, USER-B-01 | Ciclo de vida del torneo completo |
| TRN-B-02 | Inscripción (8 jugadores) y emparejamientos de primera ronda (4 partidas)    | BE   |  M   | TRN-B-01         | Ronda 1 generada automáticamente  |
| TRN-B-03 | Progresión de rondas hasta la final y campeón                                | BE   |  L   | TRN-B-02         | Un ganador tras todas las rondas  |
| TRN-B-04 | Persistencia de rondas y resultados + consulta de historial                  | DB   |  M   | TRN-B-03         | Historial consultable             |
| TRN-B-05 | Notificación de "tu turno" y arranque automático al terminar cada ronda      | RT   |  S   | TRN-B-03         | Los jugadores saben que les toca  |
| TRN-F-01 | Lista de torneos, crear/unirse y contador de participantes                   | FE   |  M   | TRN-B-01         | Visible y usable                  |
| TRN-F-02 | Vista del bracket (rondas, cruces, ganadores)                                | FE   |  M   | TRN-B-03         | Se entiende de un vistazo         |
| TRN-F-03 | Pantalla de espera/turno y resultado final del torneo                        | FE   |  M   | TRN-B-05         | Flujo completo visible            |

#### 💬 Chat avanzado (0 pts)

_Typing indicators, historial paginado y bloqueo de usuarios._

| ID        | Tarea                                                 | Capa | Est. | Depende de           | Hecho cuando                       |
| :-------- | :---------------------------------------------------- | :--- | :--: | :------------------- | :--------------------------------- |
| CHAT-B-04 | Historial de conversación paginado (global y privado) | BE   |  S   | CHAT-B-01            | Scroll hacia arriba carga más      |
| CHAT-B-05 | Indicador de "escribiendo…" con throttle en servidor  | RT   |  S   | CHAT-B-03            | No se inunda por escribir rápido   |
| CHAT-B-07 | Bloquear usuario impide recibir/enviar mensajes       | BE   |  S   | CHAT-B-03            | Bloqueo efectivo en ambos sentidos |
| CHAT-F-05 | Indicador de escribiendo y badge de no leídas         | FE   |  S   | CHAT-B-05, CHAT-B-07 | Señal visible en la lista          |

> **Regla de los extras:** si una de estas tareas no está **completamente funcional**, no puede reclamar un punto substitute. El subject solo cuenta módulos plenos: _non-functional or incomplete modules = 0 points_.

---

## 6. Reglas de coordinación (para que 4 personas no se pisen)

### 6.1 Archivos de un solo escritor

Estos archivos se tocan **una persona a la vez**, avisando en el canal del equipo:

`backend/prisma/schema.prisma` · `backend/src/app.module.ts` · `backend/package.json` · `backend/src/main.ts` ·
`frontend/package.json` · `frontend/src/App.tsx` · `frontend/src/main.tsx` · `frontend/vite.config.ts` ·
`docker-compose.yml` · `docker-compose.dev.yml` · `nginx/nginx.conf` · `Makefile` · `.env.example` · `README.md`

> Regla práctica: la tarea que toca un archivo de esta lista **se hace en un PR corto** (menos de 1 día) y se avisa con un mensaje: _"tomo `app.module.ts` hasta las 14h"_.

### 6.2 Reglas de embudo

1. **WIP = 2.** Nada de abrir 5 tareas y abandonarlas.
2. **Una tarea, un PR.** Si el PR tiene 400 líneas o 3 módulos distintos, se parte.
3. **Nada arranca sin dependencia resuelta.** Si `Depende de` no está _Done_, la tarea se queda en _Blocked_ y se coge otra.
4. **24 h para desbloquear.** Si una tarea está _In progress_ y no ha cambiado en 24 h, se devuelve al tablero.
5. **Revisión en 24 h.** Una tarea _In review_ sin revisión en 24 h pasa a prioridad del Tech Lead.
6. **Refactors con PR propio.** Cambiar `schema.prisma` porque sí, no mezclado con una feature.

### 6.3 Señales de aviso (bloqueos que hay que escalar el mismo día)

- El gateway no puede autenticar el handshake → bloquea M6, M7, M8.
- La migración inicial no está versionada → bloquea todo lo que escriba en BD.
- No hay shared types → el contrato de eventos se duplica y se rompe.
- Un `game_state` por tick satura el proxy → riesgo de caídas en la Bloque 3.

---

## 7. Mapa de puntos del subject 42 → tareas

_Fuente de verdad: `SET-UP.md` §2. Esta tabla es su reflejo task a task._

### Mandatory — 14 puntos (7 Major)

| #   | Módulo (wording del subject)                      | Tipo  |    Pts | Tareas que lo hacen posible                                   |
| :-- | :------------------------------------------------ | :---- | -----: | :------------------------------------------------------------ |
| 1   | Use a framework for both the frontend and backend | Major |      2 | FE-01…FE-05, SHR-04, SHR-05 · backend NestJS + frontend React |
| 2   | Implement real-time features using WebSockets     | Major |      2 | RT-01…RT-11, RT-F-01…RT-F-05                                  |
| 3   | Allow users to interact with other users          | Major |      2 | M8 completo + USER-B-03, USER-B-05, USER-B-06                 |
| 4   | Standard user management and authentication       | Major |      2 | M3 + M4 completos + USER-B-02, USER-B-03, USER-B-08           |
| 5   | Implement a complete web-based game               | Major |      2 | M6 + M13 (motor autoritativo, HUD, condiciones de victoria)   |
| 6   | Remote players                                    | Major |      2 | RT-08, GAME-B-14, GAME-F-05, GAME-F-11, QA-06                 |
| 7   | Multiplayer game with 3 or more players           | Major |      2 | M7 + GAME-B-05, GAME-F-09, QA-03, QA-05                       |
|     | **Subtotal**                                      |       | **14** |                                                               |

### Bonus — 5 puntos (5 Minor)

_Solo se puntúan si los 14 mandatory están validados._

| #   | Módulo (wording del subject)          | Tipo  |   Pts | Tareas que lo hacen posible                                        |
| :-- | :------------------------------------ | :---- | ----: | :----------------------------------------------------------------- |
| 1   | Use an ORM for the database           | Minor |     1 | M2 completo (Prisma + `migrate dev` + `migrate deploy`)            |
| 2   | Support for multiple languages (3+)   | Minor |     1 | FE-06 (EN/ES/IT + switcher en el header + preferencia persistente) |
| 3   | Custom-made design system (10+ comp.) | Minor |     1 | FE-02 (10 componentes) + FE-01 (tokens Tailwind documentados)      |
| 4   | Game statistics and match history     | Minor |     1 | STAT-B-01…STAT-B-04, STAT-F-01, STAT-F-02, STAT-F-03, GAME-B-13    |
| 5   | Implement spectator mode for games    | Minor |     1 | M16 completo (SPEC-B-01…SPEC-B-04, SPEC-F-01…SPEC-F-03)            |
|     | **Subtotal**                          |       | **5** |                                                                    |

| Componente          | Puntos |
| :------------------ | -----: |
| Mandatory (7 Major) |     14 |
| Bonus (5 Minor)     |      5 |
| **Total**           | **19** |

### Extras — 0 puntos, no reclamados

_El bonus ya está tope. Estos extras **no** se listan en el README como módulos; solo se documentan en Features. Sirven como seguro: si un minor de bonus falla en la evaluación, un extra ya construido y **funcional** puede reclamarse en su lugar._

| Extra                                                | Tipo  | Pts si se reclama | Tareas                                         |
| :--------------------------------------------------- | :---- | ----------------: | :--------------------------------------------- |
| Practice Mode — 1 vs 1 vs bot                        | —     |     **0 (nunca)** | AI-01…AI-05, AI-07 · **cola y sala separadas** |
| Game customization options                           | Minor |                 1 | GAME-B-16, GAME-B-17                           |
| Advanced chat features                               | Minor |                 1 | CHAT-B-05, CHAT-B-07, CHAT-F-05                |
| Complete 2FA (TOTP)                                  | Minor |                 1 | AUTH-B-01 + módulo TOTP (sin planificar)       |
| Remote authentication with OAuth 2.0                 | Minor |                 1 | DB-02 + flujo OAuth (sin planificar)           |
| Gamification (achievements, XP, badges)              | Minor |                 1 | STAT-B-05…STAT-B-07, STAT-F-04, STAT-F-05      |
| Public API with secured API key                      | Major |                 2 | Módulo API aparte (sin planificar)             |
| Sistema de torneos (brackets, matchmaking, registro) | Minor |                 1 | TRN-B-01…TRN-B-05, TRN-F-01…TRN-F-03           |

> **Hard rule — Practice Mode:** el bot es un **input producer** que emite los mismos eventos `move`/`drop_bomb` que un humano, y vive en una **cola y sala propias**. Los lobbies humanos **nunca** se rellenan con bots: hacerlo haría parecer falsos los módulos _Remote players_ y _Multiplayer 3+_, y costaría 4 puntos. Sus partidas se marcan `vs Bot` para no contaminar el leaderboard humano.

### Requisitos de evaluación que NO son módulos

_Puntuados por separado en `EVAL.md`. Un módulo no los cubre por arrastre._

| Requisito                                       | Tareas                                 |
| :---------------------------------------------- | :------------------------------------- |
| Styling solution (CSS framework, no CSS solo)   | FE-01                                  |
| Database design (esquema claro y explicable)    | DB-01, DB-03, DB-12 (ERD en el README) |
| Environment variables (`.env` gitignored)       | INF-08, INF-09, CFG-01                 |
| Secure connections (HTTPS + WSS)                | INF-05, INF-07, INF-12                 |
| Form validation (ambos lados)                   | AUTH-B-02, AUTH-B-03, CHAT-F-06        |
| Browser compatibility (sin errores ni warnings) | QA-04                                  |
| Privacy Policy y Terms of Service               | DOC-01                                 |
| Deployment con un solo comando                  | INF-04, INF-06                         |
| Git history (commits de los 4)                  | SHR-06                                 |
| README completo (11 secciones)                  | DOC-02, DOC-03, DOC-04, DOC-05, DOC-06 |
| Contribuciones individuales y live modification | DOC-06, DOC-09                         |

## 8. Riesgos y mitigaciones

| Riesgo                                                                                                 | Impacto     | Mitigación                                                                     | Tarea            |
| :----------------------------------------------------------------------------------------------------- | :---------- | :----------------------------------------------------------------------------- | :--------------- |
| El juego no se puede hacer jugable en la Bloque 3 porque faltan contratos                              | Alto        | Contratos compartidos en la Bloque 1, antes de tocar juego                     | SHR-02           |
| **La validación está desactivada**: `class-validator` instalada pero sin `ValidationPipe` en `main.ts` | **Crítico** | Arreglarlo en la Bloque 0, antes de construir nada encima                      | `AUTH-B-03`      |
| **Fuga de emails** en `GET /api/users`, sin guard                                                      | **Crítico** | Guard + whitelist de campos desde el primer día                                | `USER-B-11`      |
| `argon2` (binario nativo) falla al construir la imagen                                                 | Medio       | `python3/make/g++` ya están en el Dockerfile; verificar en limpio y documentar | INF-13           |
| Desincronización entre clientes                                                                        | Alto        | Servidor autoritativo + GAME-B-11 + QA-05 con 4 navegadores                    | GAME-B-11, QA-05 |
| Volcadas de `game_state` tumban el proxy                                                               | Medio       | Broadcast por delta + tamaño de payload medido                                 | GAME-B-10, QA-08 |
| Migraciones y el volumen viejo de Postgres no cuadran                                                  | Medio       | `prisma migrate deploy` + script de reset                                      | DB-06, DB-07     |
| Conflicto de merges constante en `app.module.ts` y `schema.prisma`                                     | Medio       | Archivos de un solo escritor                                                   | §6.1             |
| El README se deja para el final                                                                        | Alto        | Empezar en la Bloque 0 y ampliar por fases                                     | DOC-02 → DOC-06  |
| Dependencias externas (OAuth 42) no disponibles en la demo                                             | Medio       | Backend preparado con degradación elegante; la demo no depende de OAuth        | —                |

---

## 9. Definición de Hecho del proyecto (la que se evalúa)

- [ ] Clone limpio → un comando → los 4 contenedores `healthy` (`INF-04`, `INF-13`).
- [ ] `https://localhost:8443` carga la app sin errores de consola (`QA-04`).
- [ ] `GET /api/health` responde 200 con estado de BD (`INF-11`).
- [ ] Base de datos creada por **migraciones versionadas** (`DB-05`, `DB-06`).
- [ ] Validación de inputs **activa de verdad** en backend (`AUTH-B-03`) y sin endpoints de debug (`USER-B-00`).
- [ ] Ningún endpoint devuelve datos de otro usuario sin autorización (`USER-B-11`, `AUTH-B-10`).
- [ ] Registro e inicio de sesión con Argon2id y cookie `HttpOnly`+`Secure`+`SameSite` (`AUTH-B-04`…`AUTH-B-06`).
- [ ] Sesión persistente tras recargar (`AUTH-F-03`).
- [ ] WebSocket autenticado vía `wss://localhost:8443/socket.io` (`RT-03`, `INF-07`).
- [ ] Partida de 4 jugadores en 4 navegadores, sin desync, con reconexión (`QA-05`, `QA-06`).
- [ ] Chat, amigos y perfiles funcionando (`M8`, `USER-B-05`).
- [ ] Estadísticas y leaderboard alimentados por partidas reales (`M9`).
- [ ] **Bonus 1 — ORM:** esquema aplicado con migraciones versionadas y `migrate deploy` en producción (`DB-05`, `DB-06`).
- [ ] **Bonus 2 — i18n:** EN/ES/IT cambiables en caliente con el switcher en el header y la preferencia persistente (`FE-06`).
- [ ] **Bonus 3 — Design system:** ≥10 componentes reutilizables y tokens documentados en el README (`FE-01`, `FE-02`).
- [ ] **Bonus 4 — Stats:** W/L, historial paginado, progresión de XP y leaderboard con datos reales (`STAT-F-01`, `STAT-F-02`, `STAT-F-03`, `STAT-F-05`).
- [ ] **Bonus 5 — Spectator:** entrar a una partida en curso y ver el tablero completo sin input (`QA-11`).
- Páginas legales accesibles desde el footer (`DOC-01`).
- [ ] `README.md` con los 11 apartados que pide el subject (`DOC-02`…`DOC-06`).
- [ ] Wiki al día y coherente con el código (`DOC-07`).
- [ ] Cada persona sabe explicar su parte y el conjunto (`DOC-09`).

**Fuera de esta lista:** ninguna tarea extra (`AI-*`, `TRN-*`, `CHAT-B-04/05/07`, `CHAT-F-05`, `STAT-B-05/06/07`, `STAT-F-04`, `GAME-B-17`) es requisito para el Done del proyecto. Viven en §4.1 / §5.1 y no se demuestran en la evaluación salvo que un bonus falle.

---

## 10. Cómo coger trabajo hoy (ejemplo práctico)

1. Abre el tablero, filtra por **Bloque 0** y **Estado: Ready**.
2. Empieza por lo marcado 🔴 si queda alguno libre: `AUTH-B-03`, `USER-B-00`, `USER-B-11`.
3. Coge 2–3 tareas más que no estén en `In progress` y que no dependan de nada pendiente.
4. Crea la rama `feat/infra-inf-04`, avisa en el canal y abre el PR con el criterio de aceptación copiado.
5. Cuando alguien termine la Bloque 0, se pasa a la **Bloque 1** y se repite.
6. Si un módulo entero (p. ej. M9) tiene muchas tareas _Ready_ y ninguna _In progress_, alguien lo toma sin preguntar: **ese es el mecanismo de auto-reparto**.

---

_Documento generado a partir, del schema de Prisma, del compose/Makefile y de la wiki del proyecto (EVAL, MAIN_PLAN,SET_UP, SUBJECT)._
_Nota de vocabulario: los antiguos "rangos/ondas" se llaman ahora **bloques**. No confundirlos con las "fases" de `FASE1.md`, que son otra cosa._
