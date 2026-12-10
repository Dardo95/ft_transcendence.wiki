# TO-DO

Índice rápido. Cada bloque mantiene el orden exacto del plan original.

_Última limpieza: 2026-12-10. Cruzado con `main` @ `e674c76` (PRs hasta `#233` + README `#179` mergeados) y `git log`. **Todo el código está cerrado: queda QA y ensayo de defensa.** Las tareas nuevas de la revisión del juego (`TASKS`) están en el [Bloque 6](#bloque-6)._

## Leyenda

| Emoji | Estado                         |
| ----- | ------------------------------ |
| ✅     | Done / listo para pasar a Done |
| 🟡     | In Progress                    |
| ❌     | Rechazado / no tomar por ahora |
| ⬜     | Pendiente / sin tomar          |
| 🔍     | Sin verificar: falta probarlo en la app o revisarlo a fondo (va en la nota, no sustituye al estado) |

## Integrantes

| Nombre           | ID       |
| ---------------- | -------- |
| Oliver Zamora    | ozamora- |
| Brenda Rivera    | brivera  |
| Raul Perez       | raperez- |
| Eduardo Nogueira | enogueir |

## Index

- [Decisiones tomadas](#decisiones-tomadas)
- [Reparto de lo pendiente](#reparto-de-lo-pendiente)
- [Bloque 0](#bloque-0)
- [Bloque 1](#bloque-1)
- [Bloque 2](#bloque-2)
- [Bloque 3](#bloque-3)
- [Bloque 4](#bloque-4)
- [Bloque 5](#bloque-5)
- [Bloque 6 — Revisión del juego](#bloque-6)
- [Extras (0 puntos)](#extras--fuera-del-plan-0-puntos)
- [Guía rápida](#guía-rápida)

## Puntos reclamados

_Fuente de verdad: `SET-UP.md` §2. Total **19 = 14 mandatory + 5 bonus**._

| Tipo  | Módulos                                                                                                       | Puntos |
| ----- | ------------------------------------------------------------------------------------------------------------- | ------ |
| Major | Frameworks · WebSockets · User interaction · User management · Complete game · Remote players · Multiplayer 3+ | **14** |
| Minor | ORM · i18n (3+ idiomas) · Game customization · Spectator mode · **OAuth 2.0 (Google)**                         | **5**  |
| Extra | Ninguno. **Sin bonus de reserva**: si un bonus falla en la corrección, el total baja a 18                      | **0**  |

**No se reclaman:** Game stats & match history (no se reclama en la evaluación; desde `#208` el backend sí guarda partidas reales, XP y kills como _feature extra_), Design system (hecho sobre shadcn, no es "custom-made"), AI Opponent (el bot es un muñeco estático). ~~2FA~~, ~~Torneos~~, ~~Gamificación~~, ~~Chat avanzado~~ y ~~Public API~~ descartados. En el README van como _Features_, nunca como _Modules_.

## Decisiones tomadas

_Acordadas por el equipo. Las tareas afectadas ya están reescritas en sus bloques._

| Tema                      | Decisión                                                                                                                                                  | Tareas afectadas                                   |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| Chat                      | Un único chat **global**, **no se guarda en BD**, visible **solo en la sala** (no en la partida). El bloqueo **no** filtra el chat global: es público       | CHAT-B-01, CHAT-B-02, CHAT-F-04, LOBBY-F-02        |
| Movimiento                | **Sin diagonales**: con varias teclas pulsadas gana la **última** (hecho en #107)                                                                         | GAME-B-05, GAME-F-06                               |
| Sesión                    | Una sesión en tiempo real por navegador (`sid` en JWT), compartida entre pestañas (`BroadcastChannel`); otro navegador reemplaza la sesión (`SessionReplacedDialog`, unificado en #213). **Hecho (#158)** | AUTH-B-15, RT-05                                   |
| Hardening                 | Rate limit y cabeceras de seguridad en **Nginx**, no en Nest (sin helmet). **Hecho (#146)**                                                               | AUTH-B-11, QA-07                                   |
| Errores de login/registro | Se mantiene lo implementado: duplicado → **409**, credenciales malas → **401** genérico                                                                   | AUTH-B-04, AUTH-B-05                               |
| Formato de errores        | Un **formato único** para HTTP y sockets (`AUTH-B-14`), a partir de los hallazgos de la issue #106. **Hecho (#144)**; chat en front **hecho (#153)**      | AUTH-B-14, CHAT-B-06, CHAT-F-07                    |
| Migraciones               | **No** se usan migraciones: se sigue con `prisma db push`. ⚠️ Tras borrar columnas o tablas, todos hacen `make fclean && make`                             | DB-05, DB-06, DB-13                                |
| Bonus                     | **OAuth** sustituye a **Game stats** como 5.º bonus. Las stats quedan como extra "si sobra tiempo"                                                        | Puntos reclamados, Extras                          |
| OAuth en la corrección    | Se demuestra en el **PC servidor por `localhost`** (Google no acepta IPs como redirect URI). Túnel con dominio fijo solo si sobra tiempo                   | QA-13, INF-14                                      |
| Estadísticas              | Se **reactiva** `StatsPage` como _feature extra_ no reclamada (`STAT-F-01`, asignada a `enogueir`): el backend ya guarda partidas reales, XP y kills y expone `/me/stats` y `/me/matches` (**#208**); la UI **no muestra `score`** (siempre vale `0`) | FE-11, GAME-B-27, GAME-B-28, STAT-F-01 |
| Modo práctica             | El bot se queda **quieto**, pero en la UI se mantiene **"1 vs Bot"** (no se renombra a "muñeco de entrenamiento"; `AI-09` descartada ❌). No se reclama AI Opponent | AI-01, AI-06, AI-09                                |
| Design system             | No se reclama (shadcn). `FE-02` sigue ✅ como tarea                                                                                                        | FE-02                                              |
| Logros                    | Se eliminan del schema y del seed. **Hecho (#140)**                                                                                                       | DB-13                                              |
| Contraseña                | Regla común en back y front: 8–128 caracteres, al menos una letra y un número, en `shared/src/password.ts`. Backend **hecho (#138)** y front **hecho (#153)** | AUTH-B-02, FE-12                                   |
| README y SET-UP           | Se redactan **entre los 4**, cuando el juego esté completo                                                                         | DOC-02..07, DOC-10                                 |
| Fin de partida por tiempo | **Muerte súbita:** al llegar a 0 los muros se cierran en espiral horaria hacia el centro, **casilla a casilla cada 250 ms** (tras 1 s de aviso). Si mueren todos a la vez, empate. | `GAME-B-09`, `GAME-F-15`, `GAME-F-07` |
| 2FA | **Descartado.** Columnas `twoFaSecret`/`twoFaEnabled` y contrato en `shared`/`user.mapper.ts` eliminados en **#155** (`DB-13`); código comentado en `ProfilePagePrivate.tsx` y claves `twoFactor*` en `locales/` eliminados en **#207** (`CLEAN-01`). | `AUTH-F-09`, `CLEAN-01`, `DB-13` |
| Reglas de username | Centralizadas en `@transcendence/shared` (`shared/src/username.ts`: 3–20 caracteres sin espacios) como fuente única de verdad para frontend y backend. **Hecho (#114, #153).** | `FE-12`, `USER-B-14` |
| Barra de XP | Se muestra únicamente en las vistas de perfil (`LevelProgress`), sin indicador compacto en el `Header`/navbar. | `STAT-F-05` |
| Duración y valores de partida | Partida de **90 s**, alcance inicial **1** y **35 %** de power-ups por caja (`shared/src/defaults.ts`, `87f291e` y `efc1e0f`) | `GAME-B-09`, `GAME-B-17` |
| Stats de los rivales (27/11) | **Se deja como está:** en el HUD solo se ven tus stats; de los rivales, nombre y si siguen vivos | `GAME-F-07` |
| Stats como niveles (27/11) | Velocidad, bombas y alcance se muestran como **niveles enteros** (empiezan en 1 y suben 1 por power-up). El valor interno da igual. **Hecho (PR #177)** | `GAME-B-21`, `GAME-F-24` |
| Demo = juego (27/11 → 06/12) | **04/12:** `GAME-F-19` cerrada con el alcance actual (#151, #177). **06/12:** `GAME-B-25` sale de Extras y vuelve a código (incluyendo que la demo consuma el motor compartido de `shared`, sin reabrir `GAME-F-19`) | `GAME-B-25`, `GAME-F-19`, `GAME-F-20` |
| Tiempos en `shared` (27/11 → 06/12) | `SHR-10` cerrada (`PLAYER_HALF_SIZE` en `shared/src/overtime.ts`). **06/12:** `SHR-09` sale de Extras y vuelve a código | `SHR-09`, `SHR-10` |
| Tamaño de mapas (27/11) | Mapas de **cualquier tamaño**, con límites `MAP_LIMITS` (`3..45` × `3..29`) en `shared`. **Hecho (PR #177)** | `GAME-B-22`, `GAME-F-20` |
| Layout en fullscreen (27/11) | Todos los jugadores en **una columna a la derecha** (no en las esquinas). **Hecho (#150)** | `GAME-F-25` |
| Espectador y zoom (30/11) | Vista neutra `SpectatorPage` (marcador con `availableBombs`, sin pill `MAP1`, botón Salir) y botón `Zoom in / Zoom out` unificado en partida, demo y espectador. **Hecho (#150)** | `SPEC-F-04`, `GAME-F-25`, `GAME-F-26` |
| Salida de partida y mecha (30/11) | Modal de confirmación **Sí / No** + `beforeunload` al salir de partida activa, y `defaultFuseTime` centralizado en `shared/src/defaults.ts`. **Hecho (#151)** | `GAME-F-17`, `GAME-F-18` |
| Accesibilidad / teclado (30/11 → 07/12) | **Hecho (#214):** navegación por teclado y ARIA en `SideDrawer`, `Header` (`DropdownMenu`) y `LanguageSwitcher` (`FE-07` #120); `QA-09` (#121) cerrada con el alcance revisado de teclado/contraste | `FE-07`, `QA-09` |
| Revisión i18n (30/11 → 07/12) | `FE-14` (#206, eliminación de anglicismos en ES/IT) **hecho (#213)**. La revisión global final `FE-06` (EN/ES/IT) se deja para el cierre, cuando todas las vistas estén mergeadas | `FE-06`, `FE-14` |
| Duración del JWT (04/12 → 06/12) | **Hecho (#185):** se quita `JWT_EXPIRES_IN`; JWT y cookie quedan fijos a **24 h** desde una sola constante | `AUTH-B-18` |
| Ajuste de alcance (06/12 → 07/12) | **06/12:** `AUTH-B-18`/`USER-B-18` (#185), `GAME-B-26` (#199), `SHR-09` (#203), `FE-04`/`CLEAN-01`/`FE-13`/`GAME-F-28`/`GAME-F-29` (#207), `DB-14`/`GAME-B-27`/`GAME-B-28` (#208) ✅. **07/12:** assets/decoración (#212), `FE-08`/`FE-05`/`GAME-F-11`/`FE-14` + `Custom Dark Theme` + `ProjectPage` Extra Features + overlays/pills/modales unificados (#213) ✅; `FE-07` (#120), `NOTIF-F-01`, sockets persistentes en `AuthenticatedSessionBridge` (`presenceDisconnectGraceMs` 3 s), `useAutoDismiss`, orden de amigos, fix scroll `GlobalChat` y `AboutUs` compacto en #214; `QA-09` (#121) cerrada | `FE-05`, `FE-07`, `FE-08`, `FE-14`, `GAME-F-11`, `NOTIF-F-01`, `QA-09` |
| Rama `feat/f-game-assets` (04/12 → 06/12) | **Hecho (#182 y #207):** sprites direccionales, explosiones, decoración de mesas, `LOBBY-F-05` y `ui_logo_line.svg` mergeados en `main` (#182); `ui_logo_line.svg` conectado en cabeceras y drawer (`FE-13`, #207) | `LOBBY-F-05`, `FE-13`, `GAME-F-21` |
| Issue #106 (04/12 → 06/12) | **Cerrada** en GitHub (resuelta por #144 y #153) | `AUTH-B-14` |

## Reparto de lo pendiente

Orden dentro de cada persona: de arriba (más urgente) a abajo. **La lista de trabajo ordenada sin responsables fijos (código → QA → documentación) está en [[TASKS]].**

### Frontend

| Persona      | Tareas |
| ------------ | ------ |
| **ozamora-** | *(código cerrado: `#230`, `#233`)* |
| **brivera**  | GAME-F-09 🔍 (medir FPS, con `raperez-` en QA-08) |

### Backend

| Persona      | Tareas |
| ------------ | ------ |
| **raperez-** | **QA Realtime & Gameplay** ([[QA_CHECKLIST]]): LOBBY-B-07 🔍 · RT-08 + RT-F-02 🔍 · QA-06 🔍 · QA-11 🔍 · QA-08/GAME-F-09 🔍 · QA-04 (juego/lobby) 🔍 |
| **enogueir** | **QA Infra & Seguridad** ([[QA_CHECKLIST]]): INF-05 + QA-07 🔍 · INF-06 + INF-09 🔍 · QA-04 (auth/perfil) 🔍 · QA-14 🔍 |

### Bloque 6 y tareas de código (10/12 — código cerrado)

_Ya cerradas en `main`: `SPEC-F-04`, `GAME-F-21`, `GAME-F-25`, `GAME-F-26` (#150, #151), `INF-18` (#160), `INF-17` (#162), `GAME-B-21..24`, `GAME-F-20/22/23/24` (#177), `LOBBY-B-05` (#181), `LOBBY-F-05` (#182), `AUTH-B-18` y `USER-B-18` (#185), `feat/frontend-ui` (#186), `GAME-B-26` (#199), `SHR-09` (#203), `FE-04`/`CLEAN-01`/`FE-13`/`GAME-F-28`/`GAME-F-29` (#207), `DB-14`/`GAME-B-27`/`GAME-B-28` (#208), actualización de assets (#212), `FE-08`/`FE-05`/`GAME-F-11`/`FE-14` (#213), `FE-07` (#120)/`NOTIF-F-01`/sockets persistentes (#214), rediseño de Lobby + `FE-15`/`FE-16` (#215), `GAME-B-29` BE (#217), `INF-19` (#211) y `USER-F-11` (#210) (#219), `GAME-B-25` (#220), `STAT-F-01` (#224) y `LOBBY-F-06` (#225), y `SHR-10` / `GAME-F-19` (04/12). Después: `GAME-B-29` FE, `AI-10`, `STAT-B-03`/`STAT-F-03` y pulido UI/demo (#230), `USER-B-19` (#227), `INF-20` (#229), `GAME-F-30` (#231), `FE-17`/`FE-18`/`FE-19`/`CLEAN-02` (#233) y README `DOC-02..06` + `DB-12` + `INF-01/08/12` (#179). `GAME-F-27` y `CLEAN-03` descartadas (09/12)._

| Área | Tareas |
| ---- | ------ |
| Backend / Infra | INF-16 (cada uno en su PC) *(sin código pendiente)* |
| Frontend | QA-04 *(sin código pendiente)* |

### QA, documentación y cierre

| Alcance             | Tareas |
| ------------------- | ------ |
| **Los 4**           | QA-13 (prueba en 42) · QA-05 (≥2 PCs) · QA-10 · DOC-09 (ensayo) · DOC-07 (`HOME` de la wiki) |

⚠️ **Dependencias:** ninguna tarea de código abierta; todo el QA se hace sobre el `main` actual (ver [[QA_CHECKLIST]]).

## Bloque 0

_Base reproducible + cerrar los bugs heredados._

| ID        | Check | Login              | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :-------- | :---- | :----------------- | :---- | :---- | :--- | :--------- | :----------- |
| AUTH-B-03 | ✅ | raperez-, enogueir | Registrar el `ValidationPipe` global en `main.ts` con `whitelist`, `forbidNonWhitelisted`, `transform` | BE | XS | SHR-04 | `POST /api/auth/register` con `{}` o email inválido devuelve **400**, no 201 |
| USER-B-00 | ✅ | raperez- | Eliminar el endpoint de depuración `GET /api/users/first_user` (y `UsersService.getUser`) | BE | XS | — | Ya no existe en `main` ni en el código |
| USER-B-11 | ✅ | enogueir | `GET /api/users` no debe devolver `email`: quitarlo del `select` y paginar | BE | S | — | La respuesta nunca incluye emails, con ni sin sesión |
| CFG-01 | ✅ | raperez-, enogueir | Fallar rápido sin `JWT_SECRET` en producción — _recortado: sin `@nestjs/config`; `resolveJwtSecret()` falla en producción y `make` genera el secreto (PR #34, `7f9a385`)_ | BE | S | SHR-04 | El backend no arranca en producción sin `JWT_SECRET` |
| SHR-01 | ✅ | ozamora- | Decidir y documentar la estrategia de tipos compartidos — paquete `shared/` (PR #58) | BE, FE | XS | — | ADR en la wiki: [[SHARED_TYPES]] |
| SHR-03 | ❌ | — | Fijar convenciones (imports, naming, tests, commits) — _absorbida por `DOC-03` (sección de metodología del README)_ | BE, FE | S | SHR-01 | — |
| SHR-04 | ✅ | enogueir, raperez- | Estructura backend por dominio — _recortado: `src/<módulo>/` (auth, users, chat, lobby, game, realtime, stats, health, database); no hay `src/modules/` ni `common/`_ | BE | S | SHR-03 | `app.module.ts` con módulos reales |
| SHR-06 | ✅ | enogueir, raperez- | Flujo Git: ramas `feat/<modulo>-<id>`, plantilla de PR, 1 revisor, commits convencionales | — | XS | — | Plantilla de PR en `.github` |
| DB-01 | ✅ | — | `User`: `avatarUrl String?` — _recortado: sin `updatedAt` y sin renombrar `password` (con `db push` el renombrado pierde los hashes)_ | DB | S | — | `avatarUrl` en el schema y en uso |
| DB-05 | ❌ | — | Migración inicial versionada — _decisión: se sigue con `db push`_ | DB | M | DB-01 | — |
| DB-06 | ❌ | — | Arranque con `prisma migrate deploy` — _decisión: se sigue con `db push`_ | DB | S | DB-05 | — |
| DB-07 | ✅ | enogueir | Script de reset de BD para dev (`make fclean`) que no dependa del volumen viejo | DB | XS | — | Rebuild limpio y rápido |
| DB-13 | ✅ | enogueir | Limpiar el schema — **hecho (#140 y #155, issues #139 y #154):** fuera `Tournament`, `TournamentMatch`, `ChatMessage`, `Achievement` y `UserAchievement` con sus relaciones y seed (#140); eliminados `twoFaSecret` y `twoFaEnabled` del schema, `seed.mjs`, `user.mapper.ts` y `shared/src/users.ts` (#155). ⚠️ Avisar al equipo: `make clean-db && make` (o `make fclean && make`) tras el pull | DB | XS | — | El schema no tiene 2FA ni tablas sin uso y `make` arranca desde cero |
| DB-14 | ✅ | enogueir | Limpiar campos heredados de la base de datos (issue #187, PR #208): se mantienen `Match`, `MatchPlayer` y `StatsModule` como feature extra no reclamada; eliminados `MatchPlayer.isWinner`, `GameMode` actualizado a `PUBLIC`/`PRIVATE`/`PRACTICE` y eliminada columna `User.isOnline` (`toUserPublic` exige presencia en vivo). ⚠️ Equipo: ejecutar `make clean-db && make` tras el pull | DB, BE | S | DB-13 | El schema y el seed no tienen campos heredados ni duplicados, `make clean-db && make` levanta limpio y `make allcheck` pasa en verde |
| INF-01 | ✅ | — | **Hecho en README (`185f2c5`, PR #179).** Verificar toolchain local (Node 20+, pnpm, Docker) y anotar versiones | INFRA | XS | — | Versiones listas para el README (`DOC-02`) |
| INF-02 | ✅ | ozamora- | Permisos de `node_modules` (volúmenes en compose, `9aaf857`); `build`, `typecheck`, `lint`, `test` en local | INFRA | S | INF-01 | `make allcheck` en verde |
| INF-03 | ✅ | enogueir | `make` y `make dev` funcionan — _la documentación de ambos modos va en `DOC-02`_ | INFRA | XS | INF-02 | Ambos modos levantan |
| INF-04 | ✅ | enogueir | Levantar instalación limpia (`make fclean && make`) y confirmar 4 contenedores `healthy` | INFRA | S | INF-03 | `make ps` muestra los 4 en healthy |
| INF-09 | ⬜ | enogueir | Auditar `.gitignore`: ni `.env`, ni certs, ni `node_modules`, ni logs | INFRA | XS | — | `git status` limpio tras un build completo |
| INF-13 | ✅ | enogueir | Verificar en build limpio que `argon2` compila y carga dentro del contenedor | INFRA | S | INF-04 | `node -e "require('argon2')"` dentro de `ft_backend` funciona |
| QA-01 | ✅ | ozamora- | Script de verificación de ambos proyectos — `make allcheck` (`0847d0a`) | QA | S | INF-02 | Un comando valida todo |
| DOC-02 | ✅ | enogueir, ozamora- | **Mergeado (PR #179, 09/12).** `README.md` raíz (issue #178, PR #179): cabecera obligatoria en cursiva + descripción + instrucciones (`make`, `make dev`) + prerequisites — _revisar y completar al final con `DB-12` y contribuciones individuales_ | DOC | M | INF-01 | Un clone limpio arranca con un comando siguiendo el README |

_Al cerrar este bloque debe quedar resuelta la base técnica: validación activa, sin endpoints de depuración, sin fugas de emails, repo reproducible y build limpio._

## Bloque 1

_Núcleo compartido._

| ID        | Check | Login              | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :-------- | :---- | :----------------- | :---- | :---- | :--- | :--------- | :----------- |
| SHR-02 | ✅ | — | Tipos base en `shared/` — _recortado: `UserPublic`/`UserPrivate`, auth, snapshots de juego y settings; los eventos están documentados en [[SOCKET_EVENTS]]_ | BE, FE | M | SHR-01 | El mismo tipo compila en ambos proyectos |
| SHR-05 | ✅ | ozamora-, brivera | Estructura frontend `src/{api,components,pages,stores,locales,features/*}` (PRs #45 y #105) — _recortado: sin README por carpeta_ | FE | S | SHR-03 | Carpetas creadas y en uso |
| SHR-07 | ❌ | — | Checklist de revisión por capa | — | XS | SHR-06 | — |
| SHR-08 | ✅ | ozamora- | Tablero en GitHub Projects ([ft_bomberman](https://github.com/users/Dardo95/projects/1), issue #19, [[GUIDE_GHPROJECTS]]) enlazado en [[HOME]] | — | XS | SHR-06 | Enlace al tablero en la wiki |
| DB-02 | ✅ | raperez- | Decidir el modelado de OAuth (`oauthProvider`/`oauthId`) | DB | S | DB-01 | Decisión documentada + aplicada |
| DB-03 | ❌ | — | Índices y constraints extra — _no aporta en la evaluación; `ChatMessage` se elimina (`DB-13`)_ | DB | S | DB-01 | — |
| DB-04 | ❌ | — | Tabla de configuración de partida — _la configuración vive en memoria por sesión (`GAME-B-16`)_ | DB | S | DB-01 | — |
| DB-08 | ✅ | enogueir | `PrismaService`: shutdown hooks, aviso de query > 200 ms y `ping()` | DB | S | SHR-04 | Cierre limpio y query lenta visible en log |
| DB-09 | ✅ | — | Servicios de acceso a datos por dominio | DB | M | — | Ningún controlador importa Prisma |
| DB-10 | ✅ | — | Tests de acceso a datos — _recortado: unit con mock (`*.service.spec.ts`); e2e contra Postgres descartado_ | DB | M | DB-09 | `pnpm test` cubre los servicios |
| DB-11 | ✅ | enogueir | Seed de catálogos base — `prisma/seed.mjs` (PRs #75 y #83) | DB | M | — | Seed versionado |
| DB-12 | ✅ | enogueir | **Hecho (`0fd6948`, PR #179):** ERD regenerado desde el schema actual. ERD del esquema en Mermaid (después de `DB-14`) | DOC | S | DB-14 | Diagrama listo para el README (`DOC-04`) |
| AUTH-B-01 | ✅ | — | `@nestjs/jwt` y `cookie-parser` instalados; Passport no se usa (guard propio) | BE | S | — | Deps en `package.json` y módulo importable |
| AUTH-B-02 | ✅ | enogueir | Regla de contraseña común en `shared/src/password.ts` (8–128, al menos una letra y un número, `isValidPasswordFormat`) aplicada en `RegisterDto` y `ChangePasswordDto`, con spec de los DTO (issue #136, PR #138). La parte de front va en `FE-12` | BE | S | AUTH-B-01 | Registro o cambio con `abcdefgh` → 400 |
| AUTH-B-14 | ✅ | enogueir | Formato de error único (issue #142, PR #144): HTTP `{ statusCode, error, message }` con `message` siempre string (filter global); sockets `exception` `{ status: 'error', event, message }` en `/chat` y `/game`; `WsException` en `game-manager.service.ts`; los errores de chat ya no van por `lobby:error`. Front escuchando `exception` en `/chat` **hecho (#153)**. Issue #106: se cierra en GitHub (acordado 04/12) | BE, RT | M | AUTH-B-03 | Ningún endpoint ni evento devuelve dos formatos distintos de error |
| FE-01 | ✅ | ozamora-, brivera | Tailwind instalado y configurado | FE | S | — | Clases utilitarias funcionando |
| RT-01 | ✅ | raperez- | Instalar `@nestjs/websockets`, `@nestjs/platform-socket.io`, `socket.io` | RT | S | — | Gateway mínimo levanta y acepta conexiones |
| INF-06 | ⬜ | enogueir | Unificar el nombre del servicio de BD — _el compose ya usa `postgres`; revisar Makefile y wiki_ | INFRA | XS | — | Un solo nombre en todo el repo |
| INF-07 | ✅ | enogueir | Nginx para WS de larga duración y `client_max_body_size 3m` (PR #77) | INFRA | XS | RT-01 | Partida de 5+ min sin cortes de socket |
| INF-08 | ✅ | — | **Hecho en README (`185f2c5`, PR #179).** Documentar variables por servicio y qué es obligatorio en producción | INFRA | S | — | Tabla var → servicio → obligatoriedad (para el README) |
| INF-11 | ✅ | enogueir | `GET /api/health` hace `SELECT 1` y responde 503 si la BD cae | INFRA | S | DB-08 | Respuesta incluye estado de DB |
| INF-12 | ✅ | — | **Hecho en README (`185f2c5`, PR #179).** Documentar limitaciones de los certificados autofirmados y cómo regenerarlos | INFRA | XS | — | Sección "HTTPS en local" |

## Bloque 2

_Auth end-to-end + shell de la app._

| ID        | Check | Login             | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :-------- | :---- | :---------------- | :---- | :---- | :--- | :--------- | :----------- |
| AUTH-B-04 | ✅ | — | `register` con transacción y mensaje estable — duplicado → **409** (ver Decisiones) | BE | M | AUTH-B-03 | Registro OK, duplicado con 409 y usuario persistido solo con hash |
| AUTH-B-05 | ✅ | — | `POST /api/auth/login` con **401** genérico, sin filtrar si el usuario existe | BE | M | AUTH-B-04 | Credenciales malas → 401 genérico |
| AUTH-B-06 | ✅ | raperez- | JWT en cookie `HttpOnly` + `Secure` (prod) + `SameSite=Lax` + `Path=/` — ver `AUTH-B-17` | BE | M | AUTH-B-05 | `Set-Cookie` correcto en la respuesta |
| AUTH-B-07 | ✅ | — | `JwtAuthGuard` propio que lee el token de las cookies | BE | M | AUTH-B-06 | Ruta protegida sin cookie → 401 |
| AUTH-B-08 | ✅ | — | `GET /api/users/me` y `POST /api/auth/logout` | BE | S | AUTH-B-07 | `/me` devuelve solo campos públicos |
| AUTH-B-09 | ✅ | — | `GET /api/auth/session` → `{ user: UserPrivate \| null }` | BE | XS | AUTH-B-07 | 200 siempre |
| AUTH-B-10 | ✅ | — | `@CurrentUser()` — _recortado: guard por controlador, sin `@Public()` ni guard global_ | BE | S | AUTH-B-07 | Todos los controladores privados llevan `@UseGuards` |
| AUTH-B-11 | ✅ | enogueir | Hardening **en Nginx** (issue #145, PR #146 mergeada): `limit_req` 10/min por IP (burst 5) solo en `POST /api/auth/login` y `/register` (con y sin `/` final), 429 en JSON con el formato de `AUTH-B-14`; cabeceras con `always` (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, CSP con `wss:`, `blob:` y `'unsafe-eval'` para Pixi); `server_tokens off`; sin HSTS a propósito 🔍 _confirmar en `QA-07` con `make`_ | INFRA | S | AUTH-B-05 | 429 tras N intentos en `/api/auth/`; cabeceras presentes en todas las rutas y sin errores de CSP en consola |
| AUTH-B-12 | ✅ | — | Tests unitarios (hash/verify, DTOs) — _recortado: e2e descartado_ | QA | M | AUTH-B-08 | Unit en verde en `make allcheck` |
| AUTH-B-13 | ❌ | — | Código `SESSION_EXPIRED` — _un 401 que lleva al login limpio es suficiente_ | BE | XS | — | — |
| AUTH-B-15 | ✅ | enogueir, ozamora- | Una sesión en tiempo real por navegador, compartida por sus pestañas (issue #157, PR #158 mergeada): `sid` aleatorio por login en el JWT; `SocketRegistryService` mantiene todos los sockets de la sesión activa; otro navegador dispara `session:replaced` con `SessionReplacedDialog` (recuperar / cerrar sesión, unificado en #213) y sincronización entre pestañas con `BroadcastChannel` | BE, RT | M | AUTH-B-07, RT-05 | Varias pestañas del mismo navegador conviven sin expulsarse; otro navegador toma el relevo con diálogo |
| AUTH-B-18 | ✅ | enogueir | Quitado `JWT_EXPIRES_IN` (backend y `.env.example`); JWT y cookie quedan fijos a **24 h** desde una sola constante (issue #183, PR #185) | BE | XS | AUTH-B-17 | No existe `JWT_EXPIRES_IN`; JWT y cookie caducan a las 24 h desde la misma constante |
| AUTH-B-17 | ✅ | enogueir | JWT por defecto a `24h`, igual que el `maxAge` de la cookie (issue #137, PR #138). Queda `AUTH-B-18` para cuando `JWT_EXPIRES_IN` se cambia en el `.env` | BE | XS | AUTH-B-06 | JWT y cookie caducan a la vez |
| AUTH-F-01 | ✅ | ozamora-, brivera | Instalar `zustand`, `react-router-dom`, `socket.io-client` | FE | S | — | Deps instaladas y build en verde |
| AUTH-F-02 | ✅ | brivera, ozamora- | `apiFetch` con `VITE_API_URL`, `credentials:'include'` y manejo de 401 | FE | S | SHR-05 | Ningún componente hace `fetch` a pelo |
| AUTH-F-03 | ✅ | ozamora-, brivera | `useAuthStore` + `checkAuth()` en el arranque | FE | M | AUTH-F-02 | F5 mantiene la sesión si la cookie es válida |
| AUTH-F-04 | ✅ | brivera | Página de login con validación, carga, error y foco | FE | M | AUTH-F-03 | Login válido → ruta de juego |
| AUTH-F-05 | ✅ | — | Página de registro con validación y errores del servidor traducidos | FE | M | AUTH-B-04 | Errores del backend se muestran sin crashear |
| AUTH-F-06 | ✅ | ozamora- | `<ProtectedRoute>` + `?redirect=` con sanitización anti open-redirect y `useAuthRedirect` en `LoginForm`, `RegisterForm` y `PublicOnlyRoute` (issue #163, PR #166) | FE | S | AUTH-F-04 | Ruta protegida sin sesión → `/login` y vuelve al destino |
| AUTH-F-07 | ✅ | ozamora- | Sesión expirada: `apiFetch` (401) y `useSocketStore` (`Unauthorized`) llaman a `expireSession()`, limpian stores (`resetUserStores`), desconectan sockets, enseñan toast traducido deduplicado y vuelven a `/login` (issue #164, PR #166) | FE | S | AUTH-F-03 | El usuario vuelve a login limpio |
| AUTH-F-08 | ✅ | ozamora- | Test manual documentado en PR #166 (issue #165): registro → login → F5 → sesión persistente, cookie `HttpOnly` no visible en JS, logout/login y `?redirect=` verificados en `https://localhost:8443` | QA | XS | AUTH-F-06 | Checklist en verde |
| AUTH-F-09/10 | ❌ | — | Pantallas de 2FA — _descartado; el código comentado se borra en `CLEAN-01`_ | FE | — | — | — |
| FE-02 | ✅ | ozamora-, brivera | 13 primitivas + `alert-dialog` y `sonner` — **no se reclama como módulo** (shadcn) | FE | S | FE-01 | Componentes reutilizables usados en la app |
| FE-03 | ✅ | — | Layout shell: Navbar + Footer con enlaces legales + contenedor responsive | FE | M | FE-02 | Navegación real en todas las vistas |
| FE-04 | ✅ | ozamora- | Router con 404 (`NotFoundPage`, #125) y `ErrorBoundary` + `RouteErrorBoundary` globales con UI EN/ES/IT, botones de recarga/inicio y tests (`ErrorBoundary.spec.tsx`, issue #189, PR #207) | FE | XS | SHR-05 | URL desconocida → 404; un error de render no deja la página en blanco |
| FE-05 | ✅ | ozamora- | Estados de carga y manejo global de errores en Lobby, Matchmaking, Friends, Game y Spectator (issue #195, PR #213) + avisos inline con auto-ocultado (`useAutoDismiss`, 5 s en `shared/src/timings.ts`, PR #214) | FE | S | FE-04 | Ninguna acción deja la UI colgada |
| FE-08 | ✅ | ozamora- | Responsive en escritorio, tablet y móvil en todas las vistas, `MapSelector` horizontal compacto y `ProjectPage` responsive (issue #194, PR #213) + `AboutUsPage` compacto en escritorio (PR #214) | FE | S | FE-03 | Sin desbordes horizontales |
| FE-09 | ✅ | — | Sustituir el starter de Vite por el shell real | FE | S | FE-03 | No queda rastro de "Get started" |
| FE-10 | ✅ | ozamora-, brivera | Branding: `ft_bomberman` y `favicon.svg` | FE | XS | FE-03 | Identidad del proyecto en el navegador |
| RT-02 | ✅ | raperez- | Gateways `/chat` y `/game` con connect/disconnect | RT | M | RT-01 | Reconexión y cierre sin fugas |
| RT-03 | ✅ | raperez- | Handshake autenticado con la cookie (`WsJwtAuthService`) | RT | M | AUTH-B-07 | Socket sin cookie válida no entra |
| RT-04 | ❌ | — | `ping`/`pong` y `server_time` — _la interpolación cubre la latencia para Remote players_ | RT | S | — | — |
| RT-05 | ✅ | enogueir, ozamora- | Registro de sockets por usuario y presencia (issue #157, PR #158): `SocketRegistryService` mantiene todos los sockets de la sesión activa del navegador (`sid`); `ChatGateway` usa salas `user:<id>` y el usuario pasa a offline solo al cerrarse su última pestaña | RT | M | RT-02 | Varias pestañas comparten presencia y lobby; desconectar la última pasa a offline |
| RT-06 | ✅ | raperez- | Validación de payloads WS: el gateway de `/game` rechaza lo que no es un objeto (`game.gateway.ts:742`) y valida la forma con `parseInput`, `readString` y `readBoolean`; `/chat` valida `chat:send` y las acciones del lobby. Un payload inválido acaba en `exception` (`AUTH-B-14`) | RT | S | AUTH-B-03 | Payload inválido → error, no excepción |
| RT-07 | ✅ | raperez- | Errores de WS sin tumbar el gateway: `WsExceptionsFilter` en `/chat` y `/game` (PR #144); un error inesperado se registra en el log y llega como `Internal server error`. El rate limit del chat es `CHAT-B-06` | RT | S | RT-02 | Errores visibles en log, sin tumbar el gateway |
| RT-08 | 🟡 | raperez- | Reconexión y resync 🔍 _probar corte real de red con el cliente_. El F5 en el lobby ya tiene gracia en `/chat` (#104) y `presenceDisconnectGraceMs` ampliada a 3 s + sockets persistentes entre layouts en `AuthenticatedSessionBridge` (PR #214) | RT | M | RT-05 | Cliente reconectado ve el estado correcto |
| RT-09 | ❌ | — | Tests e2e de gateway — _se cubre con pruebas manuales (QA-05, QA-06)_ | QA | M | — | — |
| RT-10 | ❌ | — | Instrumentación y métricas | RT | S | — | — |
| RT-11 | ✅ | enogueir | Contrato de eventos en [[SOCKET_EVENTS]]; actualizarlo cuando cambien eventos | DOC | S | — | Tabla en wiki |
| RT-F-01 | ✅ | raperez- | `useSocketStore` con `/chat` y `/game` creados una sola vez | FE | M | AUTH-F-01 | Un solo socket por pestaña |
| RT-F-02 | 🟡 | raperez- | Conectar solo con sesión (`AuthenticatedSessionBridge` en `App.tsx`, PR #214); reconexión con backoff 🔍 _comprobar cortando la red_ | FE | S | RT-F-01 | Reconecta solo tras caída de red |
| RT-F-03 | ❌ | — | Indicador online/offline en la Navbar | FE | S | — | — |
| RT-F-04 | ❌ | — | Hook `useSocketEvent` | FE | S | — | — |
| RT-F-05 | ❌ | — | Medidor de latencia en `?debug=1` — _`?debug=1` muestra FPS, suficiente_ | FE | XS | — | — |
| USER-B-01 | ✅ | enogueir | `UsersModule` + `UsersService` con DTOs sin fugas (PR #43) | BE | M | SHR-04 | Módulo registrado en `app.module.ts` |
| USER-B-02 | ✅ | ozamora- | `GET/PATCH /api/users/me`; `PATCH` reemite la cookie y refresca los sockets | BE | M | USER-B-01 | Editar perfil persiste y se refleja en `/me` |
| USER-B-03 | ✅ | enogueir | `GET /api/users/:username` perfil público (PR #43) | BE | S | USER-B-01 | 404 si no existe; nunca filtra email |
| INF-05 | ⬜ | enogueir | Verificar HTTPS y WSS a través de Nginx (8443) con curl y navegador | INFRA | S | INF-04 | `curl -k https://localhost:8443/api/health` → 200 |
| INF-10 | ✅ | enogueir | `make seed` + `prisma/seed.mjs` (PR #75) | INFRA | M | DB-11 | `make seed` deja datos de prueba |
| QA-02 | ❌ | — | Tests e2e del flujo de auth — _cubierto por la prueba manual `AUTH-F-08`_ | QA | M | — | — |
| DOC-01 | ✅ | ozamora-, brivera | `/terms` y `/privacy` con contenido real en EN/ES/IT y enlaces en el footer (PRs #91 y #93) | FE, DOC | M | FE-03 | Ambas visibles desde el footer, con texto propio |

## Bloque 3

_Vertical jugable mínima._

| ID         | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :--------- | :---- | :---- | :---- | :---- | :--- | :--------- | :----------- |
| GAME-B-01 | ✅ | raperez- | `GameManagerService` + `GameLoop` | BE | M | SHR-04 | Se pueden crear y destruir partidas |
| GAME-B-02 | ✅ | raperez- | Mapas fijos en `backend/maps/*.txt` cargados por `MapRegistryService` | BE | M | GAME-B-01 | Mapas reproducibles |
| GAME-B-03 | ✅ | raperez- | `game-board.ts` + `collision-geometry.ts` | BE | M | GAME-B-02 | Consultas de tile tipadas y testables |
| GAME-B-04 | ✅ | raperez- | Paso fijo a 20 Hz con acumulador y límite de catch-up | BE | M | GAME-B-01 | Tick constante, sin timers huérfanos |
| GAME-B-05 | ✅ | raperez- | Movimiento validado en servidor, **sin diagonales**: más de una dirección → `INVALID_MOVEMENT` (PR #107, issue #102) | BE | L | GAME-B-03 | No se atraviesan muros ni se mueve en diagonal |
| GAME-B-06 | ✅ | raperez- | Bombas: límite, temporizador y cruz con alcance (`bomb-system.ts`) | BE | L | GAME-B-04 | Alcance correcto en cada dirección |
| GAME-B-07 | ✅ | raperez- | Explosiones con cadenas (`explosion-system.ts`) | BE | L | GAME-B-06 | Cadena correcta y test de casos límite |
| GAME-B-08 | ✅ | raperez- | Casos límite: bomba bajo el jugador, doble explosión, jugador atrapado — specs añadidos en `explosion-system.spec.ts` y `game-engine.spec.ts` (issue #167, PR #168) | BE | M | GAME-B-07 | Sin crashes ni estados imposibles |
| GAME-B-09 | ✅ | raperez- | Fin de partida con **muerte súbita** (issue #108, PR #109): al acabar `matchDurationMs` pasa a `OVERTIME` y los muros se cierran en espiral horaria hacia el centro, una casilla cada 250 ms tras 1 s de aviso (`overtime-system.ts`); el muro mata al jugador y borra bombas, power-ups y llamas; si mueren todos a la vez, empate. La duración bajó a **90 s** (`efc1e0f`) | BE | M | GAME-B-07 | Al acabarse el tiempo los muros se cierran; la partida termina con ganador, o empate si mueren a la vez |
| GAME-B-10 | ✅ | raperez- | `game:state` por tick + `game:started` / `game:finished` | RT | M | GAME-B-04 | El cliente se reconstruye solo con lo recibido |
| GAME-B-11 | ✅ | raperez- | `parseInput` valida la forma; el cliente solo manda intención | BE | M | GAME-B-05 | Payload manipulado se rechaza |
| GAME-B-12 | ✅ | raperez- | Specs por sistema con reloj inyectado | QA | L | — | Casos cubiertos sin esperas reales |
| GAME-B-18 | ✅ | raperez- | Abandono y desconexión (issue #110, PR #116): `game:abandon` elimina al instante (las otras pestañas pasan a espectador); al desconectar, gracia de 30 s (`GAME_DISCONNECT_GRACE_MS`) con `game:playerDisconnected` / `game:playerReconnected`; si no vuelve, eliminado. El eliminado queda libre para otra partida | BE, RT | M | GAME-B-09 | Abandonar o no volver libera al jugador para otra partida; cerrar una pestaña no mata la partida si otra sigue jugando |
| GAME-B-19 | ✅ | raperez- | "Mi partida activa": `GET /api/users/me/active-game` → `{ gameId \| null }`, incluida Práctica (issue #123, PR #124) | BE | XS | — | El front puede saber si tengo una partida en curso y su `gameId` |
| GAME-F-01 | ✅ | brivera | `GameViewport` con Pixi (PR #84, refactor #105) — _la prueba final con 4 jugadores es `QA-05`_ | FE | M | RT-F-01 | Canvas único, se destruye al salir |
| GAME-F-02 | ✅ | brivera | Escena del mapa (PRs #84, #105 y #109) — _la prueba final es `QA-05`_ | FE | M | GAME-F-01 | Mapa visible y escalable |
| GAME-F-03 | ✅ | brivera | Render de jugadores interpolado (PR #84) — _la prueba final es `QA-05`_ | FE | M | GAME-F-01 | Los 4 jugadores se distinguen |
| GAME-F-04 | ✅ | brivera | Bombas y explosiones (PR #84) — _la prueba final es `QA-05`_ | FE | M | GAME-F-03 | Animaciones sincronizadas con el server |
| GAME-F-05 | ✅ | brivera | Interpolación entre estados (`players/interpolation.ts`) — _la prueba final es `QA-05`_ | FE | M | GAME-F-03 | Movimiento fluido con latencia |
| GAME-F-06 | ✅ | raperez- | Input de teclado, **gana la última tecla** (PR #107, `keyboard.ts`) | FE | M | GAME-F-01 | Dos flechas a la vez mueven solo en la última pulsada |
| GAME-F-07 | ✅ | brivera | HUD: bombas, alcance, velocidad, tiempo, jugadores y aviso de **muerte súbita** con reloj `+MM:SS` en ventana y fullscreen (#109, #132) 🔍 _se confirma en QA-05_ | FE | M | GAME-F-03 | HUD refleja el estado real |
| GAME-F-08 | ✅ | raperez-, brivera | Pantallas de muerte, victoria, derrota y **empate** (PR #84 y #107) | FE | S | GAME-F-07 | Flujo de fin de partida completo |
| GAME-F-09 | 🟡 | brivera | Rendimiento: FPS con `?debug=1`, pool de explosiones 🔍 _medir en QA-08_ | FE | M | GAME-F-04 | 60 FPS estables con 4 jugadores |
| GAME-F-10 | ❌ | — | Escala del canvas y assets de mejor calidad (opcional) | FE | S | — | — |
| GAME-F-11 | ✅ | ozamora- | `ReconnectingOverlay` traducido en partida activa durante una caída temporal de red/socket, unificado con el resto de overlays del canvas (issue #196, PR #213) | FE | S | RT-08 | Al perder conexión en partida aparece el aviso traducido y desaparece al recuperar el snapshot |
| GAME-F-12 | ❌ | — | Prueba de 4 clientes — _absorbida por `QA-05`_ | QA | M | — | — |
| GAME-F-13 | ✅ | brivera | Demo llevada a Rules con bots, cajas y power-ups; `/game/<id>` sin partida → "partida no encontrada"; carpeta `features/game/` reorganizada (PR #105) | FE | L | — | La demo vive en Rules y `/game` ya no cae a la demo |
| GAME-F-14 | ❌ | — | Bots de la demo que huyen y persiguen _(mejora posterior)_ | FE | M | — | — |
| GAME-F-15 | ✅ | brivera | Muerte súbita en pantalla: muros que caen desde el snapshot, banners de aviso y la misma espiral en la demo de Rules (issue #111, PRs #109 y #132) | FE | M | GAME-B-09 | Los muros que caen se ven en tiempo real en todos los clientes |
| GAME-F-16 | ✅ | ozamora- | Lobby con partida en curso (incluida Práctica): banner y botón "Ir a partida en curso" (issue #122, PR #125) | FE | S | GAME-B-19 | Con una partida activa no se puede lanzar otra y se vuelve a ella en un clic |
| GAME-F-17 | ✅ | brivera | Confirmación al salir de la partida: modal "¿Abandonar partida? Sí / No" + `beforeunload` antes de `engine.abandon()`, también al cerrar sesión o navegar fuera (issue #133, PR #151) | FE | S | GAME-B-18 | Nadie abandona una partida sin querer |
| GAME-F-18 | ✅ | brivera | Mecha de la demo unificada con `GAME_DEFAULTS.defaultFuseTime` en `shared/src/defaults.ts` + feedback visual de power-ups/bombas rechazadas en HUD (issue #133, PR #151) | FE | XS | — | La demo y el juego real explotan igual |
| LOBBY-B-01 | ✅ | raperez- | Grupo con anfitrión en memoria (`LobbyService`) | BE | M | RT-02 | Estructura probada |
| LOBBY-B-02 | ✅ | raperez- | Crear, unirse por invitación y salir — _recortado: sin listado de salas, se entra por matchmaking_ | RT | M | LOBBY-B-01 | 5.º jugador rechazado con error claro |
| LOBBY-B-03 | ✅ | raperez-, brivera | Arranque con cuenta atrás de 15 s en el matchmaking — _recortado: sin ready/unready_ | RT | S | LOBBY-B-02 | Cuenta atrás y arranque |
| LOBBY-B-10 | ✅ | enogueir | Solo el host puede lanzar la partida privada (issue #130, PR #131) | RT | XS | LOBBY-B-02 | Un miembro que no es host recibe un error claro |
| LOBBY-F-01 | ✅ | ozamora-, brivera | Lobby con matchmaking PUBLIC/PRIVATE/PRACTICE — _recortado: sin vista de listado de salas_ | FE | M | LOBBY-B-02 | Refleja cambios sin recargar |
| LOBBY-F-02 | ✅ | ozamora- | Sala de espera con slots, host y cuenta atrás — _recortado: sin ready; chat global en la sala_ | FE | M | LOBBY-B-03 | Se ve quién está y cuántos faltan |

## Bloque 4

_Chat básico, amigos, perfiles. Las estadísticas ya no puntúan: están en Extras._

| ID         | Check | Login    | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :--------- | :---- | :------- | :---- | :---- | :--- | :--------- | :----------- |
| CHAT-B-01 | ✅ | raperez- | Chat **global** en memoria, sin BD | BE, RT | M | RT-02 | Los conectados reciben los mensajes |
| CHAT-B-02 | ✅ | raperez- | Broadcast con validación de 1–500 caracteres; el front lo pinta como texto | RT | S | CHAT-B-01 | Límite aplicado y texto saneado |
| CHAT-B-03 | ❌ | — | Mensajes privados 1-a-1 — _decisión: solo chat global_ | RT | M | — | — |
| CHAT-B-06 | ✅ | enogueir | Rate limit de `chat:send`: un mensaje cada 500 ms por usuario (`ChatRateLimiter`), se olvida al desconectar; el exceso se rechaza por `exception` (issue #143, PR #144) | BE | XS | AUTH-B-14 | Enviar en bucle devuelve error y no inunda el chat |
| CHAT-F-01 | ✅ | raperez- | `useChatStore` + `chatApi` | FE | S | AUTH-F-02 | Estado accesible desde cualquier vista |
| CHAT-F-02 | ✅ | raperez-, ozamora- | `GlobalChat` con autoscroll y estado vacío (PR #93) | FE | M | CHAT-B-02 | Mensajes nuevos sin recargar |
| CHAT-F-03 | ❌ | — | Chat privado — _decisión: solo chat global_ | FE | M | — | — |
| CHAT-F-04 | ✅ | ozamora- | El chat global sustituye al de `ChatLobby` — _recortado: solo en la sala, no en la partida_ | FE | S | CHAT-F-02 | Un solo chat (el global) en la sala |
| CHAT-F-07 | ✅ | ozamora- | El socket `/chat` escucha `exception` (`{ status, event, message }`) y enseña los errores de `chat:send` (texto inválido, rate limit) traducidos en EN/ES/IT, con tests en `useChatStore.spec.ts`, `GlobalChat.spec.tsx` y `chatErrorMessage.spec.ts` (issue #152, PR #153) | FE | XS | AUTH-B-14 | Mandar mensajes en bucle enseña un aviso traducido |
| CHAT-F-06 | ✅ | ozamora- | Renderizado seguro: `GlobalChat.spec.tsx` comprueba que `<script>`, `<img onerror>` y `javascript:` se pintan como texto (issue #117, PR #141) | QA | XS | CHAT-F-02 | Un `<script>` enviado aparece como texto |
| USER-B-04 | ✅ | enogueir | `GET /api/users?q=&page=&limit=` (PR #49) | BE | S | USER-B-01 | Responde paginado |
| USER-B-05 | ✅ | enogueir | `FriendshipService`: solicitar, aceptar, rechazar, eliminar, bloquear, desbloquear (PR #49) | BE | M | — | Máquina de estados completa |
| USER-B-06 | ✅ | enogueir, ozamora- | `GET /api/users/me/friends` con online/offline/in_game (PRs #49 y #71) | BE | S | USER-B-05 | Lista con estado real |
| USER-B-07 | ✅ | ozamora- | Presencia: online al conectar y offline con gracia | BE | S | RT-05 | Sin usuarios "online" eternos |
| USER-B-08 | ✅ | enogueir | Subida de avatar png/jpeg/webp, máx. 2 MB, en `/api/uploads/` (PR #81) | BE | M | USER-B-02 | Avatar visible; archivo inválido → 400 |
| USER-B-09 | ✅ | enogueir | Reglas de username (`username.rules.ts`) | BE | S | USER-B-02 | Duplicados o inválidos → 400/409 |
| USER-B-10 | ❌ | — | Tests e2e de amistades — _hay unit en `friendships.service.spec.ts`_ | QA | M | — | — |
| USER-B-12 | ✅ | enogueir | `GET /api/users/me/blocked` (issue #94, PR #95) | BE | S | USER-B-05 | Lista de bloqueados |
| USER-B-13 | ✅ | enogueir | `PATCH /api/users/me/password` con la contraseña actual (issue #96, PR #100) | BE | S | USER-B-02 | Cambio de contraseña verificado |
| USER-B-14 | ✅ | enogueir | Reglas de username unificadas: registro, perfil, Google, DTOs (issue #97, PR #100) | BE | S | USER-B-09 | Mismas reglas en todos los flujos |
| USER-B-15 | ✅ | enogueir | Refrescar JWT e identidad del socket tras cambiar el username (issue #98, PR #100) — _el backend funciona (el lobby ya ve el nombre nuevo); el fallo del perfil es de front: `USER-F-10`_ | BE, RT | S | USER-B-02 | El nombre nuevo se ve sin volver a entrar |
| USER-F-10 | ✅ | ozamora- | Bug del perfil tras renombrar: redirige a `/profile` antes de `checkAuth()` (issue #112, PR #115) | FE | XS | USER-B-15 | Cambiar el nombre desde `/profile/<nombre>` deja en tu perfil, sin 404 |
| USER-B-16 | ✅ | enogueir | Cambiar el email exige la contraseña actual (issue #99, PR #100) | BE | S | USER-B-02 | Sin contraseña correcta → error |
| USER-B-18 | ✅ | enogueir | `UpdateProfileDto.username` usa `USERNAME_MAX_LENGTH` (20) de `@transcendence/shared`, igual que el resto de DTOs (issue #184, PR #185) | BE | XS | USER-B-14 | Un username de 21+ caracteres se corta en el DTO |
| USER-B-17 | ✅ | enogueir | Solicitudes de amistad cruzadas: se acepta la `PENDING` contraria en vez de crear otra fila, y las solicitudes se serializan (issue #134, PR #135) | BE | XS | USER-B-05 | Dos usuarios que se piden amistad a la vez acaban con una sola fila `ACCEPTED` |
| USER-B-19 | ✅ | enogueir | Al cambiar o borrar el avatar solo se elimina el archivo si lo subió el mismo usuario (PR #227) | BE | XS | USER-B-08 | Nunca se borra el avatar de otro usuario |
| USER-F-01 | ✅ | ozamora- | Perfil público `/profile/:username` con avatar, nivel, amistad y bloqueo (PR #89) — _recortado: sin estadísticas (no se reclaman)_ | FE | M | USER-B-03 | Perfil accesible desde el chat y los amigos |
| USER-F-02 | ✅ | ozamora- | Perfil propio editable inline: username, email, contraseña y avatar con recorte (PRs #93 y #104) | FE | M | USER-B-02 | Cambios reflejados sin recargar |
| USER-F-03 | ✅ | ozamora- | Stores y servicios por feature (`features/friends`, `features/auth`) — _recortado: sin `useUsersStore` único_ | FE | S | AUTH-F-02 | Sin fetches sueltos en componentes |
| USER-F-04 | ✅ | ozamora- | Lista de amigos con punto online/offline por socket | FE | M | USER-B-06 | El estado cambia sin recargar |
| USER-F-05 | ✅ | ozamora- | Añadir amigo: buscar → enviar solicitud → ver pendientes | FE | M | USER-B-05 | Solicitud y aceptación reflejadas en la UI |
| USER-F-06 | ✅ | ozamora- | Fallback de avatar con estilos unificados en `layoutStyles` (PR #104) — _recortado: sin componente `Avatar` dedicado_ 🔍 _comprobar en QA-04 que nunca se ve un icono roto_ | FE | S | USER-B-08 | Nunca se ve un icono roto |
| USER-F-07 | ✅ | ozamora- | Estados de carga, vacío y error en perfil, amigos, solicitudes y bloqueados, con Reintentar (issue #119, PR #141) | FE | S | USER-F-01 | Ninguna vista queda en blanco |
| USER-F-09 | ✅ | ozamora- | UI de bloqueo/desbloqueo y lista de bloqueados (issue #103, PR #104) | FE | M | USER-B-12 | Bloquear y desbloquear desde perfil y amigos |
| LOBBY-B-04 | ✅ | raperez- | Transferencia de host al salir: el siguiente miembro pasa a ser host (`lobby.service.ts:187-191`) y los demás reciben `lobby:updated` — _recortado: sin kick_ | RT | S | LOBBY-B-02 | El host puede salir sin bloquear la sala |
| LOBBY-B-05 | ✅ | raperez- | Desconexión en sala: liberar slot y estado para el resto — verificado y cubierto con `backend/test/chat.gateway.e2e-spec.ts` (PR #181, `4587ad8`) | RT | S | LOBBY-B-02 | Los demás siguen jugando |
| LOBBY-B-06 | ❌ | — | Matchmaking por nivel/XP | RT | M | — | — |
| LOBBY-B-07 | 🟡 | raperez- | Invitaciones directas a partida 🔍 _probar invitar y unirse con dos cuentas_ | RT | S | LOBBY-B-02 | Receptor se une con un clic |
| LOBBY-B-09 | ✅ | enogueir | `lobby:invite` busca el username sin distinguir mayúsculas (issue #129, PR #131) | RT | XS | LOBBY-B-07 | Invitar a `Raul` encuentra a `raul` |
| LOBBY-B-08 | ✅ | raperez- | Transición sala → partida y unión a la room — _recortado: sin `Match` en BD (stats no se reclaman)_ | BE, RT | M | GAME-B-01 | Todos los clientes entran en la misma partida |
| LOBBY-F-03 | ✅ | ozamora- | `ConnectingToMatchBanner` con bloqueo de doble clic, timeout de 15 s, errores traducidos, Reintentar y `lobby:sync` si la sala ya no existe (issue #118, PR #141) | FE | S | LOBBY-F-01 | Error de sala no deja la pantalla en blanco |
| LOBBY-F-04 | ✅ | raperez-, ozamora- | Invitaciones entrantes y unirse en un clic | FE | S | LOBBY-B-07 | Notificación visible y accionable |
| LOBBY-B-11 | ✅ | enogueir | `lobby:left` solo a quien sale y antes de `lobby:state`; fuera `user:left_lobby` (issue #128, PR #131) | RT | XS | — | Al salir ves "Has salido del lobby" y tu lobby individual; los demás ven la sala actualizada |
| GAME-B-14 | ✅ | raperez- | Reconexión a partida en curso: `game:join` devuelve el snapshot y cancela la gracia de desconexión (PR #116) 🔍 _probar en QA-06_ | RT | M | RT-08 | El jugador vuelve a su partida |
| GAME-B-15 | ✅ | raperez- | Limpieza de partidas terminadas: `removeFinishedSession()` se llama en `onTick` (PR #107) | BE | S | GAME-B-09 | Sin partidas terminadas en memoria |
| QA-03 | ❌ | — | Tests e2e de partida completa — _se cubre con QA-05 manual_ | QA | L | — | — |
| QA-04 | ⬜ | — | Cero errores ni warnings en la consola de Chrome en todas las vistas (lobby, juego, Rules). Sitios a mirar: carga de assets (`GameScene.ts:164`, `textures.ts`), destrucción de Pixi en StrictMode (`GameEngine.ts:395`), fetch del avatar (`GameSidebar.tsx:100`) y sockets | QA | S | AUTH-B-14 | Checklist por vista en verde |

## Bloque 5

_Los **5 bonus**, el pulido y el README de evaluación._

**⚠️ `SPEC-*` y `GAME-B-16` requieren una partida jugable. Sin eso valen 0.**

### Bonus spectator (1 pt)

| ID        | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :-------- | :---- | :---- | :---- | :---- | :---: | :--------- | :----------- |
| SPEC-B-01 | ✅ | ozamora- | `game:input` exige ser participante; el espectador no puede mover ni poner bombas | RT | M | RT-03 | Un socket spectator no puede ejecutar `move` ni `drop_bomb` |
| SPEC-B-02 | ✅ | ozamora- | `game:join` con `spectator: true` responde con el snapshot completo | RT | M | SPEC-B-01 | Un espectador que entra tarde ve el tablero completo |
| SPEC-B-03 | ✅ | ozamora- | Entrar como espectador sin ocupar slot — acepta cualquier estado salvo `FINISHED` (incluido `COUNTDOWN`) — _recortado: se entra desde la lista de amigos (`SPEC-F-02`); sin contador de espectadores_ | RT | S | SPEC-B-01 | El espectador no cuenta como jugador |
| SPEC-B-04 | ✅ | raperez- | Jugador eliminado sigue viendo su partida: morir no saca el socket de `match:<gameId>`; solo sale con `game:abandon` o al entrar en otra partida (`game.gateway.ts`). Al morir ya no puede volver como jugador, solo como espectador (PR #116) | RT | S | SPEC-B-01 | Al morir, el cliente sigue viendo la partida sin input |
| SPEC-F-01 | ✅ | ozamora-, brivera | Vista de espectador con `GameViewport` y controles deshabilitados (`2f49e1d`) | FE | M | SPEC-B-02 | Se ve igual que como jugador, sin controles |
| SPEC-F-02 | ✅ | ozamora- | Botón "espectar" en la lista de amigos cuando el amigo está en partida — _recortado: sin lista de partidas en curso_ | FE | S | SPEC-F-01 | Un usuario puede ver una partida ajena en un clic |
| SPEC-F-03 | ✅ | ozamora- | Indicador visual de espectador — _recortado: sin contador de espectadores_. Botón de salida y vista neutra cerrados en `SPEC-F-04` (PR #150) | FE | XS | SPEC-F-01 | El cliente distingue espectador de jugador |

### Bonus i18n (1 pt)

| ID    | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :---- | :---- | :---- | :---- | :---- | :---: | :--------- | :----------- |
| FE-06 | ✅ | ozamora-, brivera | **Cerrada sin código (09/12):** escaneo limpio; el cambio de idioma en caliente se comprueba en `QA-10`. EN/ES/IT + `useLanguageStore` + switcher — limpieza de 54 claves sin uso, `brand.ts` y `locales.spec.ts` en PR #207; `FE-14` (#206, sin anglicismos ES/IT) ✅ en PR #213; queda **revisión final** 🔍 _probar cambio en caliente en todas las vistas cuando todo esté cerrado_ | FE | M | FE-02 | Tres idiomas cambiables en caliente, la preferencia persiste y no quedan textos fijos |

### Bonus game customization (1 pt)

| ID        | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :-------- | :---- | :---- | :---- | :---- | :---: | :--------- | :----------- |
| GAME-B-16 | ✅ | ozamora- | Ajustes por partida: bombas iniciales, velocidad, mecha y mapa (`game-settings.ts`, `3693d90`) — _recortado: el blast radius solo sube con power-ups; sin tick rate configurable_ | BE | M | GAME-B-06 | La configuración aplica en partida |
| GAME-B-17 | ✅ | raperez-, brivera | Power-ups: bomba extra, alcance y velocidad (`powerup-system.ts`) | BE, FE | M | GAME-B-16 | Recogibles con efecto real |

### Bonus OAuth (1 pt)

| ID        | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :-------- | :---- | :---- | :---- | :---- | :---: | :--------- | :----------- |
| AUTH-B-16 | ✅ | raperez-, ozamora-, enogueir | Login con Google con `state` anti-CSRF, email verificado y vínculo con cuenta existente | BE | M | AUTH-B-06 | Entrar con Google crea o vincula la cuenta y deja la cookie |
| QA-13 | ⬜ | Los 4 | Prueba del viernes en 42: `git clone` en una carpeta vacía + `make` en un PC limpio + login con Google por `localhost` en ese PC; desde otro PC por IP, el botón de Google no rompe nada (como mucho error y vuelta al login) | QA | S | AUTH-B-16 | Todo en verde; si el botón rompe por IP, ocultarlo fuera de localhost |

### Pulido y requisitos que no son módulos

| ID        | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :-------- | :---- | :---- | :---- | :---- | :---: | :--------- | :----------- |
| FE-11 | ✅ | ozamora- | Enlace y ruta de Estadísticas comentados; `ProjectPage` enseña OAuth en vez de Game stats (issue #113, PR #115) | FE | XS | — | No hay forma de llegar a `StatsPage` desde la UI |
| FE-12 | ✅ | ozamora- | Validación en todos los formularios — usernames con la regla de shared en `AddFriendCard` e `InviteFriendToLobbyForm` (PR #115); `validateNewPassword()` actualizado a `isValidPasswordFormat` y constantes de `@transcendence/shared` en registro y cambio de contraseña (issue #114, PR #153) | FE | XS | AUTH-B-02 | Ningún formulario envía un username o una contraseña que el backend vaya a rechazar por formato |
| FE-13 | ✅ | ozamora- | Logo "ft_bomberman" en una sola línea: `ui_logo_line.svg` conectado en `Header`, `HeaderPublic` y `SideDrawer`, manteniendo `ui_logo.svg` en `LandingPage` (issue #191, PR #207) | FE | XS | — | El logo no se parte en ningún ancho |
| CLEAN-01 | ✅ | ozamora- | Limpieza para la evaluación: `http_tests.txt` y READMEs de plantilla (`8fde70f`), `twoFaEnabled` en `shared`/`user.mapper.ts` (PR #155, `enogueir`), y restos comentados de 2FA en `ProfilePagePrivate.tsx`, claves `twoFactor*` en `locales/*/profile.ts`, `createLobby` en `useLobbyStore.ts` y `.make/*` en `.gitignore` (issue #190, PR #207) | FE, BE | S | — | Ni rastro de 2FA ni código muerto; `make allcheck` en verde |

### Cierre y evaluación

| ID     | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :----- | :---- | :---- | :---- | :---- | :---: | :--------- | :----------- |
| QA-05 | ⬜ | Los 4 | Prueba multiusuario: 4 navegadores (al menos 2 PCs distintos), partida completa hasta el final | QA | L | GAME-B-09 | Sin desync ni corrupción; resultado anotado (fecha, PCs, qué falló). Una grabación de pantalla es opcional, como respaldo |
| QA-06 | ⬜ | — | Prueba de reconexión: cortar la red o el backend, reconectar y recuperar la partida | QA | M | GAME-B-14 | El jugador vuelve a su partida |
| QA-07 | ⬜ | — | Revisión de seguridad: cookies, cabeceras y rate limit de Nginx, validación de inputs, secretos | QA | M | AUTH-B-11 | Sin hallazgos abiertos |
| QA-08 | ⬜ | — | Rendimiento: 4 clientes, FPS con `?debug=1` y tamaño de mensajes | QA | M | GAME-F-09 | Números medidos y anotados |
| QA-10 | ⬜ | Los 4 | Checklist final de Definition of Done con evidencia por punto del subject | QA | S | — | Cada punto tiene captura o log |
| QA-11 | ⬜ | — | Demo de spectator: entrar a una partida en curso y ver el tablero completo _(desbloqueada con `SPEC-F-04`, PR #150)_ | QA | M | SPEC-F-04 | El espectador ve la partida sin input y sin desync |
| QA-12 | ❌ | — | Demo de Practice Mode contra bot — _el bot es un muñeco estático_ | QA | M | — | — |
| INF-15 | ✅ | enogueir | `.mailmap` en la raíz para unificar las identidades de git (issue #126, PR #127) | DOC | XS | — | `git shortlog -sn` muestra 4 personas |
| DOC-03 | ✅ | Los 4 | **Hecho en README (PR #179, 09/12).** README: roles del equipo, metodología (incluye las convenciones de `SHR-03`) y herramientas de PM | DOC | S | DOC-02 | Responde a las preguntas de evaluación |
| DOC-04 | ✅ | Los 4 | **Hecho en README (PR #179, 09/12).** README: ERD del esquema y features mapeadas a cada responsable | DOC | M | DB-12 | Diagrama + tabla de features |
| DOC-05 | ✅ | Los 4 | **Hecho en README (PR #179, 09/12).** README: tabla módulo → puntos, justificación técnica y uso de IA. Contar lo que hay de verdad: snapshot completo por sala a 20 Hz (no deltas), chat global solo en tiempo real, bot no reclamado, rate limit y cabeceras en Nginx | DOC | M | — | Las 12 entradas (7 Major + 5 Minor) con su justificación |
| DOC-06 | ✅ | Los 4 | **Hecho en README (PR #179, 09/12).** README: contribuciones individuales y retos superados (un párrafo por persona) | DOC | M | — | Uno por persona, específico |
| DOC-07 | ⬜ | Los 4 | Wiki: `HOME` con el estado real y enlaces — _recortado: ROADMAP y FASE1 ya están en `old/`_ | DOC | S | DOC-02 | La wiki no contradice el código |
| DOC-08 | ❌ | — | Guía de contribución — _absorbida por `DOC-03`_ | DOC | S | — | — |
| DOC-09 | ⬜ | Los 4 | Ensayo de defensa: guion de demo de 5–8 min + FAQ (incluye por qué OAuth se enseña en localhost) | DOC | M | QA-05 | Ensayo hecho por el equipo |
| DOC-10 | ✅ | enogueir | Actualizar `SET-UP.md` §2: sale Game stats, entra OAuth, sale Design system como seguro (2026-11-20) | DOC | S | — | SET-UP y TO-DO dicen lo mismo |

_Al cerrar este bloque: los 7 Major validados en demo, los 5 Minor de bonus funcionando y el README con las 11 secciones del subject._

## Bloque 6

_Revisión del juego del 27/11 y ajustes del 06/12–08/12 (lista `TASKS`). **08/12:** `GAME-B-25` (#220), `STAT-F-01` (#224) y `LOBBY-F-06` (#225) cerradas en `main`; **09/12:** `GAME-B-29` FE, `AI-10` y `STAT-B-03`/`STAT-F-03` (#230), `GAME-F-30` (#231) y `CLEAN-02` (#233) cerradas; `FE-06` cerrada sin código; `GAME-F-27` y `CLEAN-03` descartadas. **Bloque cerrado.**_

> "Sistema de comisiones" en las notas se lee como **sistema de colisiones**.

### Backend

| ID        | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :-------- | :---- | :---- | :---- | :---- | :--- | :--------- | :----------- |
| SHR-09 | ✅ | raperez- | **Tiempos y límites en `shared`** (issue #201, PR #203): constantes centralizadas en `shared/src/timings.ts` y `shared/src/limits.ts` y consumidas por backend y frontend | BE, FE | M | — | `grep` de esos valores solo los encuentra en `shared` |
| SHR-10 | ✅ | — | **`PLAYER_HALF_SIZE` en `shared`** — _cerrada con el alcance actual (04/12):_ `PLAYER_HALF_SIZE` (0.3), `EPSILON` y `overlapsTile` se quedan en `shared/src/overtime.ts` y backend y demo los importan de ahí (PR #151). No se mueven a otro archivo ni se toca `COLLISION_EPSILON` | BE, FE | S | — | Backend y demo usan el mismo `PLAYER_HALF_SIZE` (0.3) de `shared` |
| GAME-B-21 | ✅ | ozamora- | **Stats como niveles:** el snapshot manda velocidad como nivel entero (`1..MAX_SPEED_LEVEL`), con conversión centralizada en `shared` (issue #170, (PR #177)) | BE | S | — | Coger un power-up de velocidad sube el nivel de 1 a 2 |
| GAME-B-22 | ✅ | ozamora- | **Mapas de cualquier tamaño:** `parseMapText` y `MAP_LIMITS` (`3..45` × `3..29`) en `@transcendence/shared`; el servidor valida al arrancar y rechaza mapas fuera de límites con error claro (issue #172, (PR #177)) | BE | S | SHR-09 | Un mapa de 21×15 carga y uno demasiado grande no deja arrancar |
| GAME-B-23 | ✅ | ozamora- | **Mapas pequeño, mediano y grande** en `backend/maps/`: Classic (`13×11`), Maze (`17×13`) y Four Sections (`25×17`, rediseñado en `3109c58`), volumen `backend/maps` montado en `docker-compose.dev.yml` y nombres/dimensiones actualizados en `MapSelector` (issue #174, (PR #177)) | BE | S | GAME-B-22 | Los 3 mapas tienen tamaños distintos |
| GAME-B-24 | ✅ | ozamora- | **Símbolo nuevo para el borde:** terrenos y símbolos unificados (`.` `FLOOR`, `#` `WALL`, `O` `DESTRUCTIBLE`, `X` `INDESTRUCTIBLE`) en `shared`, backend y overtime (issue #173, (PR #177)) | BE | XS | — | El snapshot distingue el borde de los muros interiores |
| GAME-B-25 | ✅ | raperez- | **Motor puro en `shared` (y consumo desde la demo)** _(PR #220, `f23ea9f`)_: lógica pura de movimiento (`GAME-B-26`), colisiones, explosiones con cadena y power-ups en `shared/src/physics.ts`, consumida por el backend y la demo de `RulesPage` con `shared-physics.spec.ts` | BE, FE | L | GAME-B-26 | El backend y la demo importan la lógica desde `shared/` sin cambiar el comportamiento y los specs pasan en verde |
| GAME-B-26 | ✅ | raperez- | **Corrección de movimiento en esquinas (corner sliding)** y prioridades de entrada en `movement-system.ts`, `game.gateway.ts`, `keyboard.ts` y `demoPilot.ts` (issue #188, PR #199) | BE | S | — | Rozar la esquina de un pilar, caja o bomba desliza suavemente al jugador al pasillo sin atascarse ni atravesar muros |
| GAME-B-27 | ✅ | enogueir | **Guardar partidas terminadas en la BD** (issue #198, PR #208; feature extra no reclamada, sustituye a `GAME-B-13` y `STAT-B-04`): `MatchRecorderService` guarda `Match`/`MatchPlayer` para humanos (sin `PRACTICE`/bots), `eliminatedAtMs` para resultado/posición, XP (`+40`/`+20`/`+5`), quita `MatchStatus`/`status`/`maxPlayers` y hace `finishedAt` obligatorio | DB, BE | M | DB-14 | Tras una partida real, `/me/stats` y `/me/matches` la devuelven con resultado, posición y XP correctos |
| GAME-B-28 | ✅ | enogueir | **Contar las kills de cada jugador** (issue #202, PR #208; feature extra no reclamada): cada explosión recuerda al dueño de la bomba y suma kill en `MatchPlayer.kills` (suicidio, muerte súbita y desconexión no cuentan; en cadenas cuenta el dueño de la explosión que impacta) | BE | S | GAME-B-27 | Tras una partida real, `GET /api/users/me/matches` muestra las kills correctas por jugador |
| GAME-B-29 | ✅ | raperez-, ozamora- | **Demo mergeada en PR #230 (09/12).** **Overtime: `WALL` sobrescribe también `INDESTRUCTIBLE`** *(antes `GAME-B-27`)*: backend (`overtime-system.ts`) ✅ en `#217`, spec ✅ en `#220`, demo (`demoOvertime.ts` + `demoWorld.ts`) en PR `#230` *(nota: `wallLayer` se mantiene bajo `playerLayer` en `GameScene.ts` para no tapar los name tags de fila 1; `rebuildObstacles()` ya elimina mesas/decoración al pasar a `WALL`)* | BE, FE | XS | GAME-B-24 | Al cerrarse el overtime en partida y demo, el muro tapa mesas/pilares indestructibles sin ocultar etiquetas de jugadores |
| INF-16 | ⬜ | Los 4 | **`.env` propio sin `changeme`** (cada uno en su PC, no va en PR): contraseña de Postgres y `DATABASE_URL`, y credenciales de Google con callback `https://localhost:8443/...` (_variables sin uso de 42, GitHub y 2FA ya limpiadas de `.env.example` por `ozamora-` en (PR #162)_). Opcional: que `make` genere también `POSTGRES_PASSWORD` como hace con `JWT_SECRET`. ⚠️ Cambiar la contraseña de la BD obliga a `make fclean` | INFRA | XS | — | `grep changeme .env` no devuelve nada |
| INF-17 | ✅ | enogueir, ozamora- | **Relink del Makefile:** stamps en `.make/` (ignorado por git y Docker) por imagen y `up`; si no hay cambios, un segundo `make` devuelve `Nothing to be done for 'all'` (issue #161, (PR #162)) | INFRA | S | — | `make` dos veces seguidas: la segunda no hace nada |
| INF-18 | ✅ | enogueir | **Nginx re-resuelve `backend` y `frontend` tras un rebuild** (issue #159, PR #160 mergeada): `resolver 127.0.0.11` y `upstream` con `resolve` | INFRA | XS | — | Recrear `backend` y `frontend` sin reiniciar nginx no da 502 |
| INF-20 | ✅ | enogueir | CSP de Nginx: `data:` en `connect-src` para el worker de PixiJS (PR #229) | INFRA | XS | AUTH-B-11 | Sin errores de CSP en consola al cargar la partida |
| INF-19 | ✅ | ozamora- | **`make allcheck` seguro en paralelo** (issue #211): añadido `.NOTPARALLEL: allcheck` en el `Makefile` para evitar warnings falsos de lint en `game-settings.ts` y `movement-system.ts` al ejecutar `make -j` (el lint leía `shared/dist` mientras se recompilaba) | INFRA | XS | — | `make -j allcheck` corre los checks en orden y pasa sin warnings falsos |

### Frontend

| ID        | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :-------- | :---- | :---- | :---- | :---- | :--- | :--------- | :----------- |
| GAME-F-19 | ✅ | brivera, ozamora- | **Demo igual que el juego** — _cerrada con el alcance actual (04/12):_ en PR #151 se arreglaron hitbox `0.3`, mecha (`GAME-F-18`) y el bug del power-up de velocidad; en PR #177 se alineó la velocidad por niveles y `demoMap` en `shared`. La migración completa al motor compartido queda integrada en `GAME-B-25` | FE | L | — | Lo que pasa en la demo pasaría igual en una partida real |
| GAME-F-20 | ✅ | ozamora- | **Canvas y cámara para cualquier mapa:** `demoMap` (`17×12`) en `shared/src/demo-map.ts` usando `parseMapText` (fuera `testMap`), foco de cámara centrado, reencuadre dinámico ante cambios de tamaño de tablero y fix del canvas tras fullscreen (issue #176, (PR #177)) | FE | M | GAME-B-22 | Mapas pequeños y grandes se ven bien en ventana y fullscreen |
| GAME-F-21 | ✅ | brivera | **Player kawaii y assets de juego:** sprites cabezones de los 4 colores + bomba y power-ups (PR #151), sprites y explosiones direccionales + decoración de mesas (PR #182, `f99e236`) y texturas de bordes de muro + nuevas decoraciones de mesa + renovación de tiles/power-ups/bomba (PR #212, `1d0394c`) | FE | M | — | Los 4 colores con el nuevo diseño |
| GAME-F-22 | ✅ | ozamora- | **Borde como en la demo:** `TileType` unificado 1 a 1 con `TerrainType`; render de `WALL` (`tile_wall.png`) distinto de `INDESTRUCTIBLE` (`tile_table.png`) y `DESTRUCTIBLE` (`crate_wood.png`) (issue #175, (PR #177)) | FE | S | GAME-B-24 | El borde de la partida real se ve como el de la demo |
| GAME-F-23 | ✅ | ozamora- | **Animación 3, 2, 1** (`3 → 2 → 1 → GO!`) sincronizada con `countdownRemainingMs` en partida real, espectador y demo local en EN/ES/IT (issue #169, (PR #177)) | FE | S | — | Se ve la cuenta atrás en todos los clientes y en la demo |
| GAME-F-24 | ✅ | ozamora- | **HUD con niveles:** velocidad (y el resto) como niveles enteros 1, 2, 3… sin decimales en HUD (ventana, fullscreen, espectador), lobby y demo (issue #171, (PR #177)) | FE | XS | GAME-B-21 | El HUD cuenta los power-ups cogidos |
| GAME-F-25 | ✅ | ozamora- | **Fullscreen:** todas las tarjetas de jugador en una columna a la derecha en `FullscreenHud.tsx` (issue #148, PR #150) | FE | S | — | Las 4 tarjetas en una columna |
| GAME-F-26 | ✅ | ozamora- | **Botón para quitar el zoom** (`Zoom in / Zoom out`) en `GameTopBar` con anillo de foco del color del roster en partida, demo y espectador (issue #149, PR #150) | FE | S | SPEC-F-04 | Un clic alterna entre seguir al jugador y ver todo el mapa |
| SPEC-F-04 | ✅ | ozamora- | 🐞 **Bug del espectador resuelto:** `SpectatorPage` neutra con `GameTopBar` (sin `MAP1`), marcador con `availableBombs`, botón Salir, fullscreen y `EndScreenOverlay` (issue #147, PR #150) | FE | S | — | El espectador ve la barra de arriba y puede salir |
| LOBBY-F-05 | ✅ | brivera, ozamora- | **Fotos de los mapas** en el selector del lobby — nombres y dimensiones reales (Classic `13×11`, Maze `17×13`, Four Sections `25×17`) en PR #177 y `3109c58`; miniaturas `map1/2/3_lobby.png` en `MapSelector.tsx` mergeadas en PR #182 (`f99e236`) | FE | XS | GAME-B-23 | Cada mapa enseña su captura y su nombre real |
| GAME-F-27 | ❌ | ozamora- | **Descartada (09/12):** en la LAN de 42 la interpolación ya va fluida y el riesgo de desync es alto. **Predicción local y reconciliación de movimiento** (issue #197, recuperada de Extras el 06/12): añadir número de secuencia al input y aplicar predicción local del jugador propio con la lógica de `GAME-B-25` + reconciliación con el snapshot del servidor | FE, RT | L | GAME-B-25 | El jugador propio responde al instante y sin saltos |
| GAME-F-28 | ✅ | ozamora- | **Unificar mensajes finales de ganador (partida, demo y espectador)** mediante `EndScreenResult` y `EndScreenOverlay` en EN/ES/IT con tests unitarios (issue #192, PR #207) | FE | XS | — | Demo, partida real y espectador comparten el mismo criterio y formato de pantalla final en los 3 idiomas |
| GAME-F-29 | ✅ | ozamora- | **Botón "Empezar demo" antes de arrancar en `RulesPage`:** `DemoStartOverlay` mantiene la demo pausada (sin capturar teclado) hasta pulsar "Empezar demo" y lanza `3-2-1-GO!` sin recrear Pixi (issue #193, PR #207) | FE | S | — | Al abrir `RulesPage` la demo queda pausada con overlay y no captura teclado hasta pulsar "Empezar demo" |
| GAME-F-30 | ✅ | ozamora-, brivera | **Hecho (PR #231, 09/12):** animación de power-ups, sombras, y-sort del mundo y texturas de muro en overtime (la sombra del jugador se quitó, `bb8bfbf`). **Animación de power-ups y sombra animada de jugadores en partida** (issue #204): módulo puro de curvas/animación en `features/game/` (con tests), flote suave + halo respirando + sombra en `PowerUpLayer.ts`, y sombra elíptica animada bajo los pies en `PlayerSprite.ts` | FE | S | — | Los power-ups flotan/respiran suavemente, los jugadores tienen sombra animada en partida y demo, y se mantienen 60 FPS |
| CLEAN-02 | ✅ | ozamora- | **Hecho en versión reducida (PR #233):** `ProfilePageUnkown` → `ProfilePageUnknown` y fuera `InviteFriendToLobbyForm`; sin mover carpetas. **Reorganizar carpetas de frontend por módulo y limpiar componente sin uso** (issue #200): mover `useLobbyStore` a `features/lobby/store/`, separar perfil a `features/profile/components/` (renombrar `ProfilePageUnkown.tsx` → `ProfilePageUnknown.tsx`) y eliminar `InviteFriendToLobbyForm.tsx` | FE | S | — | Imports actualizados, `make allcheck` en verde y cada módulo con su carpeta clara |
| CLEAN-03 | ❌ | ozamora- | **Descartada (09/12):** 0 impacto en la evaluación y riesgo de conflictos antes de QA. **Reorganizar la capa React de `features/game`** (issue #205): dividir la capa React en `components/`, `overlays/`, `sidebar/` y `hud/` sin tocar PixiJS ni la demo | FE | S | — | Capa React de `features/game/` separada por responsabilidad y `make allcheck` en verde |
| FE-14 | ✅ | ozamora- | **Traducción sin anglicismos en español e italiano** (issue #206, PR #213): `SOCKET CONECTADO/CONNESSO`, `Potenciadores/Potenziamenti`, `Sala de espera/Sala d'attesa`, `Emparejamiento/Abbinamento`, `AboutUs`, `notFound`, `Rules`, `Project`, `Legal` y ajustes gramaticales en IT | FE | XS | — | ES e IT sin anglicismos innecesarios, coherentes en toda la app y con `locales.spec.ts` + `make allcheck` en verde |
| STAT-F-01 | ✅ | brivera | **`StatsPage` real y reactivación de `/stats`** (issue #209, PR #224; _feature extra no reclamada_): `/stats` y `SideDrawer` reactivados, resumen + historial paginado + stats en perfil público, `MAP_NAMES` compartido, borrado de `MatchPlayer.score` (⚠️ `make clean-db && make && make seed`), EN/ES/IT y 14 tests | FE | M | GAME-B-27, GAME-B-28 | `/stats` accesible desde `SideDrawer`, muestra datos reales e historial paginado sin `score`, en EN/ES/IT y con tests y `make allcheck` en verde |
| LOBBY-F-06 | ✅ | brivera | **Etiqueta `SOCKET ONLINE/OFFLINE` sin race condition** (issue #223, PR #225): `LobbyPage` lee `gameSocket.connected` vía `useSyncExternalStore` + 2 tests de regresión | FE | XS | — | Recargar en `/lobby` siempre refleja el estado real del socket `/game` |
| USER-F-11 | ✅ | ozamora- | **Presencia en vivo en perfiles y lista de amigos** (issue #210): listeners de `useFriendsStore` movidos a `AuthenticatedSessionBridge` (`App.tsx`) con actualización optimista en `friend:status`, perfil público (`ProfilePagePublic`) con estado en vivo `online`/`in_game`/`offline` (`UI.badge.statusInGame`) + `onSpectate` en `ProfilePagePrivate` y spec (`ProfilePagePublic.spec.tsx`) | FE | XS | USER-F-04 | Al conectar/desconectar o entrar en partida un amigo, su estado cambia al instante en perfiles y lista de amigos sin F5 |

_La consola limpia es `QA-04`; la confirmación al abandonar es `GAME-F-17` (✅ #151)._

## Extras — fuera del plan (0 puntos)

_No suman puntos. Se cogen solo si todo lo anterior está validado. En el README van en Features, **nunca** en Modules._

### Modo práctica — 1 vs Bot

| ID    | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :---- | :---- | :---- | :---- | :---- | :---: | :--------- | :----------- |
| AI-01 | ✅ | raperez- | El bot existe como jugador — _recortado: muñeco estático, no se mueve_ | BE | M | GAME-B-05 | El muñeco aparece en la partida y puede morir |
| AI-06 | ✅ | raperez- | Modo `PRACTICE` con cola propia; los lobbies humanos nunca se rellenan con bots | BE | S | AI-01 | Se juega solo contra el muñeco; los lobbies humanos quedan intactos |
| AI-09 | ❌ | — | Renombrar "1 vs Bot" a "muñeco de entrenamiento" — _decisión (30/11): no se hace, se deja "1 vs Bot"_ | FE | XS | AI-06 | — |
| AI-10 | ✅ | ozamora- | **Práctica configurable (1–3 bots + Estáticos/Activos)** _(PR #230; Feature Extra, 0 pts; no se reclama AI Opponent)_: selector de `1`–`3` bots y `Estáticos`/`Activos` en tarjetas gemelas (`GameSettingsCard`), IA compartida con evasión de bombas (`shared/src/bot-ai.ts`) usada en Práctica y demo de Rules, y referencias `"1 vs Bot"` actualizadas en EN/ES/IT | BE, FE, DOC | M | AI-06 | En Práctica se eligen 1–3 bots estáticos o activos, el servidor los ejecuta correctamente y ningún texto asume "1 vs Bot" fijo |
| AI-02..05, AI-07, AI-08 | ❌ | — | Pathfinding, peligro, objetivos, política, tests y registro de decisiones del bot | BE | — | — | — |

### Estadísticas e historial (no se reclama; solo si sobra tiempo)

| ID        | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :-------- | :---- | :---- | :---- | :---- | :---: | :--------- | :----------- |
| STAT-B-01 | ✅ | enogueir, raperez- | Servicio de estadísticas con victorias, derrotas y **empates** (PRs #83 y #107) | BE | M | — | Cálculo correcto con datos de prueba |
| STAT-B-02 | ✅ | enogueir | `GET /api/users/:username/stats`, `/me/stats` y `/me/matches` (PR #83) | BE | S | STAT-B-01 | Endpoints responden y paginan |
| STAT-B-08 | ✅ | raperez- | Empate en BD y stats: `MatchPlayerResult.DRAW` (PR #107) | DB, BE | S | — | Un empate cuenta como empate |
| STAT-F-05 | ✅ | ozamora- | `LevelProgress` en el perfil propio y público — _decidido no ponerlo en la navbar_ (desde #208 el XP ya se actualiza con partidas reales) | FE | S | — | Barra de progreso visible |
| GAME-B-13 | ❌ | — | _Sustituida el 06/12 por `GAME-B-27` (#198) y `GAME-B-28` (#202) en [Bloque 6](#bloque-6) (✅ #208)_ | DB, BE | M | GAME-B-09 | Ver `GAME-B-27` y `GAME-B-28` |
| STAT-B-03 | ✅ | ozamora- | `GET /api/stats/global` _(PR #230; totales globales de la arena + clasificación Top 10, 0 cambios de schema; junto a `STAT-F-01`/`STAT-F-03` deja el Minor *Game statistics & match history* listo como colchón +1 pt)_ | BE | S | GAME-B-27 | Totales globales y Top 10 ordenados con tests |
| STAT-B-04 | ❌ | — | _Absorbida el 06/12 por `GAME-B-27` (#198: +40 victoria, +20 empate, +5 derrota, ✅ #208)_ | BE | S | GAME-B-27 | Ver `GAME-B-27` |
| STAT-F-01 | — | brivera | _Promovida a [Bloque 6](#bloque-6): ✅ PR #224 (`StatsPage` real + `/stats` y `SideDrawer`, sin `score`)_ | FE | M | GAME-B-27 | Ver [Bloque 6](#bloque-6) |
| STAT-F-03 | ✅ | ozamora- | Resumen global + Leaderboard Top 10 en `StatsPage` resaltando tu fila + `PlayerStatsSummary` (con barra W/D/L) y enlace `/stats` en `ProfilePagePrivate` + `seed.mjs` con XP coherente (PR #230) | FE | S | STAT-B-03, STAT-F-01 | Ranking visible con datos reales y fila propia resaltada |

### Otros extras (ordenados de más a menos recomendados si sobra tiempo)

| ID     | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :----- | :---- | :---- | :---- | :---- | :---: | :--------- | :----------- |
| NOTIF-F-01 | ✅ | ozamora- | Notificaciones globales con toasts `sonner` destacados abajo a la derecha (`15 s` en `shared/src/timings.ts`, botón `×`, acción "Ver en la sala" protegida por `useMatchGuardStore` y autocierre al entrar en `/lobby`) para `lobby:invitation` y `friend:incoming_request` fuera del lobby (PR #214 mergeada) | FE | S | — | Una invitación o solicitud se ve en cualquier vista |
| QA-14 | ⬜ | — | **Colchón rápido Subject §IV.2 (+1 pt Minor potencial) — Compatibilidad con navegadores adicionales:** probar todas las vistas y Pixi/WebSockets en al menos 2 navegadores extra (Firefox y Edge/Safari), corregir cualquier incompatibilidad menor y documentar pruebas/limitaciones en `README.md` | QA, FE, DOC | XS–S | QA-04 | Flujo completo validado en Chrome + 2 navegadores adicionales y documentado en el README |
| GDPR-01 | ❌ | — | **Descartado (08/12):** Exportación de datos y borrado de cuenta (GDPR básico) — no se implementa | BE, FE | S–M | USER-B-02 | — |
| FE-15 | ✅ | ozamora- | **Sistema de color global Naranja + Cian (`--primary` / `--secondary` / `--tertiary`):** tokens renombrados en `index.css`, `layoutStyles.ts` y primitivas `shadcn` a `--primary` (Naranja · Juego/Marca/Demo/Política), `--secondary` (Cian eléctrico · Social/Comunidad/Espectador/Términos/Crear cuenta, sustituyendo `--info`) y `--tertiary` (Zinc 800 · antiguo `--secondary`, superficies/botones neutros y mensajes de Sistema en chat), logrando un reparto equilibrado ~50/50 en toda la app — ver mapa en [[FRONTEND_STYLE]] (`feat/lobby-redesign`) | FE | M | — | Toda la app diferencia Juego (naranja), Social/Comunidad (cian) y superficies neutras (`tertiary`) sin romper botones ni contrastes |
| FE-16 | ✅ | ozamora- | **Pulido compacto de `AboutUsPage` sin scroll:** `margin`/`padding` compactados en `AboutUsPage.tsx` y `layoutStyles.ts` (`pageTight`, `containerTight`, `grid2Tight`, `headerCompact`, `sectionCompact`, `socialGrid`) y ~1 línea extra de contribuciones recientes por integrante en EN/ES/IT manteniendo la página entera visible sin scroll en 1080p (`feat/lobby-redesign`) | FE | XS | — | Las 4 tarjetas muestran la línea adicional de contribuciones y `/about-us` cabe completo en 1080p sin scroll |
| FE-17 | ✅ | ozamora- | **Hecho (`94b5ca5`, PR #233).** **Scroll arriba al pulsar enlaces del footer (`FooterPublic` y `Footer`):** al hacer clic en cualquier `<Link>` del footer (público o privado), ejecutar `window.scrollTo({ top: 0, behavior: 'auto' })` (incluso si se pulsa el enlace de la ruta actual) | FE | XS | — | Al navegar desde el footer (estando o no loggeado), la página aparece siempre arriba del todo |
| FE-18 | ✅ | ozamora- | **Hecho (`48818bc`, PR #233):** unfriend con `ConfirmDialog` y `ProfileStatsSection` común. **Unfriend + rediseño simétrico de `ProfilePagePublic` y `ProfilePagePrivate` (`ProfileStatsSection`):** en `ProfilePagePublic`, si `isFriend`, badge `Amigos` en Card 1 izquierda y botón `Eliminar amigo` con `ConfirmDialog` (`removeFriend`) a la derecha; mover `"Registered on"` a Card 1 junto a `#id` en **ambos** perfiles (`ProfilePagePublic` y `ProfilePagePrivate`), dejando Card 2 (`UI.card.sectionLarge`) idéntica en los dos: `LevelProgress` directo arriba + separador `border-t` + `ProfileStatsSection` (`Statistics` + botón `View full stats` a `/stats` + `PlayerStatsSummary`) | FE | S | — | Se puede hacer unfriend desde `/profile/:username`, ambos perfiles muestran `"Registered on"` en Card 1 y comparten exactamente la misma Card 2 (`LevelProgress` + `ProfileStatsSection`) |
| FE-19 | ✅ | ozamora- | **Hecho (PR #233).** **Experimento visual de Card 1 en `ProfilePagePublic` (colocación de cabecera):** Avatar a la izquierda + bloque de info (`Player Profile`, `username`, `#id`, `Registered on`) en escritorio (`md:`/`lg:`) — centrando avatar e info en móvil y *split-view* igual que `ProfilePagePrivate` — y barra inferior (`border-t pt-4`) con Estado/`Amigos` a la izquierda y botones de acción en fila horizontal (`flex-row`, centrados en móvil/split) a la derecha | FE | XS | FE-18 | Cabecera de `ProfilePagePublic` compacta y alineada a la izquierda en escritorio, centrada en móvil/*split-view*, y con barra inferior equilibrada |
| GAME-F-32 | ⬜ | — | **Extras rápidos de UX/Juego (0 pts):** efectos de sonido sintetizados con Web Audio API + toggle silencio en `GameTopBar`, contador de espectadores en directo (`N viendo`) y botón "Revancha" en `EndScreenOverlay` para partidas Privadas/Práctica | FE, BE | S | — | Audio activable/silenciable, contador de espectadores sincronizado y revancha rápida funcionando |
| GAME-F-31 | ⬜ | — | Pulido de fluidez de movimiento y dirección del sprite *(re-evaluar tras la animación de caminar y `GAME-F-27`)*: en `PlayerSprite.ts`, margen de gracia (~100 ms) antes de volver a *idle* ante jitter de red, conservar la fase del ciclo al girar y evitar micro-giros de `directionFromDelta`; en `movement-system.ts`, si el *snap* de esquina de 4 px sigue notándose *twitchy*, cambiarlo por deslizamiento gradual en el eje perpendicular | FE, BE | S | GAME-B-26 | Giros en esquinas y animación de caminar fluidos sin micro-saltos ni parpadeos de dirección |
| INF-14 | ⬜ | enogueir | Túnel con dominio fijo (p. ej. Cloudflare Tunnel) para registrar en Google una redirect URI que no dependa de la IP del PC | INFRA | M | QA-13 | Login con Google desde un PC que no es el servidor |
| FE-07 | ✅ | ozamora- | Accesibilidad básica — navegación por teclado y ARIA en `SideDrawer` (`Escape`, `role="dialog"`, `aria-modal`, *focus trap*, retorno de foco), `Header` (Radix `DropdownMenu`) y `LanguageSwitcher` (`DropdownMenuItem`) (issue #120, #214) | FE | M | FE-02 | Menús y drawer navegables con teclado |
| QA-09 | ✅ | ozamora- | Accesibilidad (QA final): revisión de teclado en drawer/menús y contraste dark theme cerrada con alcance revisado junto a `FE-07` (issue #121, PR #214) | QA | S | FE-07 | Sin bloqueos para teclado |
| GAME-B-20 | ❌ | — | No reenviar el mapa completo en cada tick (deltas) — _opcional; en el README se explica que se manda el snapshot completo_ | RT | M | — | — |

### Descartados

| Grupo | IDs | Motivo |
| :---- | :-- | :----- |
| Torneos | ❌ TRN-B-01..05, TRN-F-01..03 | Muy grande, no puntúa. Las tablas se borran en `DB-13` |
| Gamificación — logros | ❌ STAT-B-05..07, STAT-F-04 | Depende de guardar partidas; no puntúa |
| Chat avanzado | ❌ CHAT-B-04, CHAT-B-05, CHAT-B-07, CHAT-F-05 | Decisión: solo chat global, sin BD. El bloqueo no filtra el chat global (es público) |
| Public API | ❌ — | Nunca hubo tareas ni código |
| 2FA | ❌ AUTH-F-09/10 | Descartado; limpieza en `DB-13` y `CLEAN-01` |
| Renombrado práctica | ❌ AI-09 | Decisión (30/11): se deja "1 vs Bot" en la UI |

## Guía rápida

1. Mira el [Reparto](#reparto-de-lo-pendiente) y entra al bloque de tu tarea.
2. Recorre cada bloque de arriba a abajo: el orden ya está pensado para desbloquear trabajo sin saltos.
3. Usa `✅` cuando una tarea esté lista o cerrada, `🟡` cuando esté en progreso y `❌` si se rechaza o se aparca.
4. Rellena `Login` con la persona que la está llevando.
5. Antes de mover una tarea a Done, revisa que cumple literalmente el campo `Hecho cuando`.
6. Si una tarea depende de algo anterior, no la tomes todavía aunque esté visible.
7. Si una persona tiene una tarea en marcha, no le asignes otra hasta que libere WIP.
