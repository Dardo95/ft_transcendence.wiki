# TO-DO

Índice rápido. Cada bloque mantiene el orden exacto del plan original.

_Última limpieza: 2026-11-20. Cruzado con `main` @ `6f489e8`, PRs, issues, `git log` y la guía de pendientes del 13/11._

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
- [Extras (0 puntos)](#extras--fuera-del-plan-0-puntos)
- [Guía rápida](#guía-rápida)

## Puntos reclamados

_Fuente de verdad: `SET-UP.md` §2. Total **19 = 14 mandatory + 5 bonus**._

| Tipo  | Módulos                                                                                                       | Puntos |
| ----- | ------------------------------------------------------------------------------------------------------------- | ------ |
| Major | Frameworks · WebSockets · User interaction · User management · Complete game · Remote players · Multiplayer 3+ | **14** |
| Minor | ORM · i18n (3+ idiomas) · Game customization · Spectator mode · **OAuth 2.0 (Google)**                         | **5**  |
| Extra | Ninguno. **Sin bonus de reserva**: si un bonus falla en la corrección, el total baja a 18                      | **0**  |

**No se reclaman:** Game stats & match history (las partidas no se guardan en BD), Design system (hecho sobre shadcn, no es "custom-made"), AI Opponent (el bot es un muñeco estático). ~~2FA~~, ~~Torneos~~, ~~Gamificación~~, ~~Chat avanzado~~ y ~~Public API~~ descartados. En el README van como _Features_, nunca como _Modules_.

## Decisiones tomadas

_Acordadas por el equipo. Las tareas afectadas ya están reescritas en sus bloques._

| Tema                      | Decisión                                                                                                                                                  | Tareas afectadas                                   |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| Chat                      | Un único chat **global**, **no se guarda en BD**, visible **solo en la sala** (no en la partida). El bloqueo **no** filtra el chat global: es público       | CHAT-B-01, CHAT-B-02, CHAT-F-04, LOBBY-F-02        |
| Movimiento                | **Sin diagonales**: con varias teclas pulsadas gana la **última** (hecho en #107)                                                                         | GAME-B-05, GAME-F-06                               |
| Sesión                    | ⏳ **En discusión** (enogueir): varias pestañas del mismo navegador sí, pero no dos navegadores/PCs a la vez. Hoy una pestaña nueva expulsa a la anterior | AUTH-B-15, RT-05                                   |
| Hardening                 | Rate limit y cabeceras de seguridad en **Nginx**, no en Nest (sin helmet)                                                                                 | AUTH-B-11, QA-07                                   |
| Errores de login/registro | Se mantiene lo implementado: duplicado → **409**, credenciales malas → **401** genérico                                                                   | AUTH-B-04, AUTH-B-05                               |
| Formato de errores        | Un **formato único** para HTTP y sockets (`AUTH-B-14`), a partir de los hallazgos de la issue #106                                                        | AUTH-B-14, CHAT-B-06                               |
| Migraciones               | **No** se usan migraciones: se sigue con `prisma db push`. ⚠️ Tras borrar columnas o tablas, todos hacen `make fclean && make`                             | DB-05, DB-06, DB-13                                |
| Bonus                     | **OAuth** sustituye a **Game stats** como 5.º bonus. Las stats quedan como extra "si sobra tiempo"                                                        | Puntos reclamados, Extras                          |
| OAuth en la corrección    | Se demuestra en el **PC servidor por `localhost`** (Google no acepta IPs como redirect URI). Túnel con dominio fijo solo si sobra tiempo                   | QA-13, INF-14                                      |
| Estadísticas              | Se **oculta** el enlace a la página de stats (hoy es estática)                                                                                            | FE-11                                              |
| Modo práctica             | El bot se queda **quieto**: se presenta como "muñeco de entrenamiento"                                                                                    | AI-01, AI-06, AI-09                                |
| Design system             | No se reclama (shadcn). `FE-02` sigue ✅ como tarea                                                                                                        | FE-02                                              |
| Logros                    | Se eliminan del schema y del seed                                                                                                                         | DB-13                                              |
| Contraseña                | Regla común en back y front: 8–128 caracteres, al menos una letra y un número                                                                             | AUTH-B-02, FE-12                                   |
| README y SET-UP           | Se redactan **entre los 4**, cuando el juego esté completo                                                                         | DOC-02..07, DOC-10                                 |
| Fin de partida por tiempo | **Muerte súbita:** al llegar a 0 los muros se cierran en espiral horaria hacia el centro, **casilla a casilla cada 250 ms** (tras 1 s de aviso). Si mueren todos a la vez, empate. | `GAME-B-09`, `GAME-F-15`, `GAME-F-07` |
| 2FA | **Descartado de la UI y del scope evaluable**, pero se conserva el código comentado en `PrivateProfileView.tsx`, las claves `twoFactor*` en `locales/` y `twoFaEnabled` en `shared`/`user.mapper.ts` por si se retoma en el futuro. | `AUTH-B-15`, `AUTH-F-09`, `CLEAN-01`, `DB-13` |
| Reglas de username | Centralizadas en `@transcendence/shared` (`shared/src/username.ts`: 3–20 caracteres sin espacios) como fuente única de verdad para frontend y backend. **Hecho (#114).** | `FE-12`, `USER-B-14` |
| Barra de XP | Se muestra únicamente en las vistas de perfil (`LevelProgress`), sin indicador compacto en el `Header`/navbar. | `STAT-F-05` |

## Reparto de lo pendiente

Orden dentro de cada persona: de arriba (más urgente) a abajo.

### Frontend

| Persona      | Tareas |
| ------------ | ------ |
| **brivera**  | GAME-F-15 (muerte súbita en pantalla) · GAME-F-17 (modal al salir de la partida) · AI-09 · FE-04 · AUTH-F-06 · AUTH-F-07 · GAME-F-18 · FE-13 · FE-05 · FE-08 · cerrar con QA-05 los 🔍 de GAME-F-01..05/07/09 |
| **ozamora-** | USER-F-10 (bug del perfil tras renombrar) · FE-11 · CLEAN-01 · FE-12 · GAME-F-16 (botón "Ir a partida en curso") · CHAT-F-06 · LOBBY-F-03 · FE-06 🔍 · USER-F-07 · FE-07 · AUTH-F-08 |

### Backend

| Persona      | Tareas |
| ------------ | ------ |
| **raperez-** | GAME-B-09 (muerte súbita) · GAME-B-18 (abandono y desconexión) · GAME-B-19 (mi partida activa) · GAME-B-14 + GAME-F-11 · GAME-B-08 · SPEC-B-04 🔍 · LOBBY-B-04/05/07 🔍 · RT-06/07/08 + RT-F-02 🔍 |
| **enogueir** | LOBBY-B-11 (bug `lobby:left`) · AUTH-B-02 · AUTH-B-14 → CHAT-B-06 · AUTH-B-11 · AUTH-B-17 · LOBBY-B-09 · LOBBY-B-10 · DB-13 · USER-B-17 · INF-15 · INF-01/05/06/08/09/12 · DB-12 · AUTH-B-15 + RT-05 (en discusión) |

### QA, documentación y cierre

| Persona             | Tareas |
| ------------------- | ------ |
| **brivera**         | QA-05 · QA-08 · QA-11 · QA-04 |
| **raperez-**        | QA-06 |
| **enogueir**        | QA-07 |
| **ozamora-**        | QA-09 |
| **Los 4**           | QA-13 (prueba del viernes en 42) · QA-10 · DOC-09 · DOC-02..07 (README, al final) |

⚠️ **Dependencias entre capas:** GAME-F-15 necesita GAME-B-09 · GAME-F-16 necesita GAME-B-19 · GAME-F-17 necesita GAME-B-18 · la parte de front de AUTH-B-02 (`validateNewPassword`) va con FE-12 · CHAT-B-06 va después de AUTH-B-14 · QA-04 va después de AUTH-B-14.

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
| DB-13 | ⬜ | enogueir | Limpiar el schema: quitar `twoFaSecret`, `twoFaEnabled` y los modelos sin uso `Tournament`, `TournamentMatch`, `ChatMessage`, `Achievement` y `UserAchievement` (con sus relaciones en `User`), y **quitar los logros de `prisma/seed.mjs`** (array `achievements` y su bucle `upsert`). Coordinar con `CLEAN-01` (`twoFaEnabled` en shared y mapper). ⚠️ Avisar al equipo: `make fclean && make` tras el pull | DB | XS | — | El schema no tiene 2FA ni tablas sin uso y `make` arranca desde cero |
| INF-01 | ⬜ | enogueir | Verificar toolchain local (Node 20+, pnpm, Docker) y anotar versiones | INFRA | XS | — | Versiones listas para el README (`DOC-02`) |
| INF-02 | ✅ | ozamora- | Permisos de `node_modules` (volúmenes en compose, `9aaf857`); `build`, `typecheck`, `lint`, `test` en local | INFRA | S | INF-01 | `make allcheck` en verde |
| INF-03 | ✅ | enogueir | `make` y `make dev` funcionan — _la documentación de ambos modos va en `DOC-02`_ | INFRA | XS | INF-02 | Ambos modos levantan |
| INF-04 | ✅ | enogueir | Levantar instalación limpia (`make fclean && make`) y confirmar 4 contenedores `healthy` | INFRA | S | INF-03 | `make ps` muestra los 4 en healthy |
| INF-09 | ⬜ | enogueir | Auditar `.gitignore`: ni `.env`, ni certs, ni `node_modules`, ni logs | INFRA | XS | — | `git status` limpio tras un build completo |
| INF-13 | ✅ | enogueir | Verificar en build limpio que `argon2` compila y carga dentro del contenedor | INFRA | S | INF-04 | `node -e "require('argon2')"` dentro de `ft_backend` funciona |
| QA-01 | ✅ | ozamora- | Script de verificación de ambos proyectos — `make allcheck` (`0847d0a`) | QA | S | INF-02 | Un comando valida todo |
| DOC-02 | ⬜ | Los 4 | `README.md` raíz (**hoy está vacío**): cabecera obligatoria en cursiva + descripción + instrucciones (`make`, `make dev`) + prerequisites — _al final, con el juego completo_ | DOC | M | INF-01 | Un clone limpio arranca con un comando siguiendo el README |

_Al cerrar este bloque debe quedar resuelta la base técnica: validación activa, sin endpoints de depuración, sin fugas de emails, repo reproducible y build limpio._

## Bloque 1

_Núcleo compartido._

| ID        | Check | Login              | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :-------- | :---- | :----------------- | :---- | :---- | :--- | :--------- | :----------- |
| SHR-02 | ✅ | — | Tipos base en `shared/` — _recortado: `UserPublic`/`UserPrivate`, auth, snapshots de juego y settings; los eventos están documentados en [[SOCKET_EVENTS]]_ | BE, FE | M | SHR-01 | El mismo tipo compila en ambos proyectos |
| SHR-05 | ✅ | ozamora-, brivera | Estructura frontend `src/{api,components,pages,stores,locales,features/*}` (PRs #45 y #105) — _recortado: sin README por carpeta_ | FE | S | SHR-03 | Carpetas creadas y en uso |
| SHR-07 | ❌ | — | Checklist de revisión por capa | — | XS | SHR-06 | — |
| SHR-08 | 🟡 | — | Tablero en GitHub Projects — 🔍 _parece existir (issue #19, [[GUIDE_GHPROJECTS]]): poner el enlace en `HOME` y pasar a ✅_ | — | XS | SHR-06 | Enlace al tablero en la wiki |
| DB-02 | ✅ | raperez- | Decidir el modelado de OAuth (`oauthProvider`/`oauthId`) | DB | S | DB-01 | Decisión documentada + aplicada |
| DB-03 | ❌ | — | Índices y constraints extra — _no aporta en la evaluación; `ChatMessage` se elimina (`DB-13`)_ | DB | S | DB-01 | — |
| DB-04 | ❌ | — | Tabla de configuración de partida — _la configuración vive en memoria por sesión (`GAME-B-16`)_ | DB | S | DB-01 | — |
| DB-08 | ✅ | enogueir | `PrismaService`: shutdown hooks, aviso de query > 200 ms y `ping()` | DB | S | SHR-04 | Cierre limpio y query lenta visible en log |
| DB-09 | ✅ | — | Servicios de acceso a datos por dominio | DB | M | — | Ningún controlador importa Prisma |
| DB-10 | ✅ | — | Tests de acceso a datos — _recortado: unit con mock (`*.service.spec.ts`); e2e contra Postgres descartado_ | DB | M | DB-09 | `pnpm test` cubre los servicios |
| DB-11 | ✅ | enogueir | Seed de catálogos base — `prisma/seed.mjs` (PRs #75 y #83) | DB | M | — | Seed versionado |
| DB-12 | ⬜ | enogueir | ERD del esquema en Mermaid (después de `DB-13`) | DOC | S | DB-13 | Diagrama listo para el README (`DOC-04`) |
| AUTH-B-01 | ✅ | — | `@nestjs/jwt` y `cookie-parser` instalados; Passport no se usa (guard propio) | BE | S | — | Deps en `package.json` y módulo importable |
| AUTH-B-02 | 🟡 | enogueir, raperez- | DTOs: `LoginDto` y `RegisterDto` con `@IsUsername()` hechos. Falta: **regla de complejidad** de contraseña (8–128, al menos una letra y un número) en `RegisterDto.password` y `ChangePasswordDto.newPassword` con un decorador común (`password.rules.ts`, como `username.rules.ts`) + **spec de los DTO** (`register.dto.spec.ts`). El front tiene que aplicar la misma regla en `validateNewPassword()` (`frontend/src/features/auth/utils/validation.ts`) | BE, FE | S | AUTH-B-01 | Tests de DTO válidos e inválidos en verde; registro o cambio con `abcdefgh` → 400 en back y error en el formulario |
| AUTH-B-14 | ⬜ | enogueir | Formato de error uniforme `{ statusCode, error, message }`: filter global HTTP + `WsException` en vez de `Error` en `game-manager.service.ts` + el front escucha `exception` en ambos sockets + los errores de chat dejan de ir por `lobby:error`. Ver hallazgos de la issue #106 (cerrarla al terminar) | BE, RT, FE | M | AUTH-B-03 | Ningún endpoint ni evento devuelve dos formatos distintos de error |
| FE-01 | ✅ | ozamora-, brivera | Tailwind instalado y configurado | FE | S | — | Clases utilitarias funcionando |
| RT-01 | ✅ | raperez- | Instalar `@nestjs/websockets`, `@nestjs/platform-socket.io`, `socket.io` | RT | S | — | Gateway mínimo levanta y acepta conexiones |
| INF-06 | ⬜ | enogueir | Unificar el nombre del servicio de BD — _el compose ya usa `postgres`; revisar Makefile y wiki_ | INFRA | XS | — | Un solo nombre en todo el repo |
| INF-07 | ✅ | enogueir | Nginx para WS de larga duración y `client_max_body_size 3m` (PR #77) | INFRA | XS | RT-01 | Partida de 5+ min sin cortes de socket |
| INF-08 | ⬜ | enogueir | Documentar variables por servicio y qué es obligatorio en producción | INFRA | S | — | Tabla var → servicio → obligatoriedad (para el README) |
| INF-11 | ✅ | enogueir | `GET /api/health` hace `SELECT 1` y responde 503 si la BD cae | INFRA | S | DB-08 | Respuesta incluye estado de DB |
| INF-12 | ⬜ | enogueir | Documentar limitaciones de los certificados autofirmados y cómo regenerarlos | INFRA | XS | — | Sección "HTTPS en local" |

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
| AUTH-B-11 | ⬜ | enogueir | Hardening **en Nginx**: `limit_req` en `/api/auth/` (comprobar que no afecta a `/socket.io/`) + cabeceras con `add_header ... always`. Cuidado con: la herencia de `add_header` (que salgan en `/`, `/api/` y `/socket.io/`); HSTS sin él o con `max-age` corto; CSP probada vista por vista (debe permitir `wss:`, Pixi con `blob:` y workers, las fuentes y el login de Google). Probar siempre con `make` (en `make dev` no hay Nginx) | INFRA | S | AUTH-B-05 | 429 tras N intentos en `/api/auth/`; cabeceras presentes en todas las rutas y sin errores de CSP en consola |
| AUTH-B-12 | ✅ | — | Tests unitarios (hash/verify, DTOs) — _recortado: e2e descartado_ | QA | M | AUTH-B-08 | Unit en verde en `make allcheck` |
| AUTH-B-13 | ❌ | — | Código `SESSION_EXPIRED` — _un 401 que lleva al login limpio es suficiente_ | BE | XS | — | — |
| AUTH-B-15 | 🟡 | enogueir | Una sesión por navegador: varias pestañas sí, dos navegadores/PCs no (p. ej. id de sesión por login dentro del JWT; chat, lobby y presencia aceptan varios sockets por usuario) — ⏳ **en discusión** | BE, RT | M | AUTH-B-07, RT-05 | Por definir tras la discusión |
| AUTH-B-17 | ⬜ | enogueir | Alinear la expiración del JWT (`'7d'` en `auth.module.ts:25`) con el `maxAge` de la cookie (1 d) | BE | XS | AUTH-B-06 | JWT y cookie caducan a la vez |
| AUTH-F-01 | ✅ | ozamora-, brivera | Instalar `zustand`, `react-router-dom`, `socket.io-client` | FE | S | — | Deps instaladas y build en verde |
| AUTH-F-02 | ✅ | brivera, ozamora- | `apiFetch` con `VITE_API_URL`, `credentials:'include'` y manejo de 401 | FE | S | SHR-05 | Ningún componente hace `fetch` a pelo |
| AUTH-F-03 | ✅ | ozamora-, brivera | `useAuthStore` + `checkAuth()` en el arranque | FE | M | AUTH-F-02 | F5 mantiene la sesión si la cookie es válida |
| AUTH-F-04 | ✅ | brivera | Página de login con validación, carga, error y foco | FE | M | AUTH-F-03 | Login válido → ruta de juego |
| AUTH-F-05 | ✅ | — | Página de registro con validación y errores del servidor traducidos | FE | M | AUTH-B-04 | Errores del backend se muestran sin crashear |
| AUTH-F-06 | 🟡 | brivera | `<ProtectedRoute>` + `?redirect=` — falta el `?redirect=` en `ProtectedRoute.tsx:14` y leerlo tras el login | FE | S | AUTH-F-04 | Ruta protegida sin sesión → `/login` y vuelve al destino |
| AUTH-F-07 | 🟡 | brivera | Sesión expirada: al recibir 401 se limpia el store y vuelve a login 🔍 _probarlo borrando la cookie en el navegador_ | FE | S | AUTH-F-03 | El usuario vuelve a login limpio |
| AUTH-F-08 | ⬜ | ozamora- | Test manual documentado: registro → login → F5 → sesión persistente (cookie HttpOnly no visible en JS) | QA | XS | AUTH-F-06 | Checklist en verde |
| AUTH-F-09/10 | ❌ | — | Pantallas de 2FA — _descartado; el código comentado se borra en `CLEAN-01`_ | FE | — | — | — |
| FE-02 | ✅ | ozamora-, brivera | 13 primitivas + `alert-dialog` y `sonner` — **no se reclama como módulo** (shadcn) | FE | S | FE-01 | Componentes reutilizables usados en la app |
| FE-03 | ✅ | — | Layout shell: Navbar + Footer con enlaces legales + contenedor responsive | FE | M | FE-02 | Navegación real en todas las vistas |
| FE-04 | 🟡 | brivera | Router con 404 y error boundary — `NotFoundPage` hecha; falta el error boundary (`errorElement` o componente de clase) | FE | XS | SHR-05 | URL desconocida → 404; un error de render no deja la página en blanco |
| FE-05 | 🟡 | brivera | Estados de carga y manejo global de errores 🔍 _revisar en el navegador_ | FE | S | FE-04 | Ninguna acción deja la UI colgada |
| FE-08 | 🟡 | brivera | Responsive en móvil y tablet 🔍 _probar_ | FE | S | FE-03 | Sin desbordes horizontales |
| FE-09 | ✅ | — | Sustituir el starter de Vite por el shell real | FE | S | FE-03 | No queda rastro de "Get started" |
| FE-10 | ✅ | ozamora-, brivera | Branding: `ft_bomberman` y `favicon.svg` | FE | XS | FE-03 | Identidad del proyecto en el navegador |
| RT-02 | ✅ | raperez- | Gateways `/chat` y `/game` con connect/disconnect | RT | M | RT-01 | Reconexión y cierre sin fugas |
| RT-03 | ✅ | raperez- | Handshake autenticado con la cookie (`WsJwtAuthService`) | RT | M | AUTH-B-07 | Socket sin cookie válida no entra |
| RT-04 | ❌ | — | `ping`/`pong` y `server_time` — _la interpolación cubre la latencia para Remote players_ | RT | S | — | — |
| RT-05 | 🟡 | enogueir | Registro de sockets por usuario y presencia — hoy **un socket `/chat` por usuario** (`session:replaced`) — ⏳ ligado a `AUTH-B-15` | RT | M | RT-02 | Por definir tras la discusión |
| RT-06 | 🟡 | raperez- | Validación de payloads WS 🔍 _sin revisar_ | RT | S | AUTH-B-03 | Payload inválido → error, no excepción |
| RT-07 | 🟡 | raperez- | Errores de WS sin tumbar el gateway 🔍 _sin revisar_ — el formato lo unifica `AUTH-B-14`; el rate limit del chat es `CHAT-B-06` | RT | S | RT-02 | Errores visibles en log, sin tumbar el gateway |
| RT-08 | 🟡 | raperez- | Reconexión y resync 🔍 _probar desconexión y vuelta con el cliente_. El F5 en el lobby ya tiene un tiempo de gracia en `/chat` (#104): comprobar que no te saca del grupo ni cancela el matchmaking | RT | M | RT-05 | Cliente reconectado ve el estado correcto |
| RT-09 | ❌ | — | Tests e2e de gateway — _se cubre con pruebas manuales (QA-05, QA-06)_ | QA | M | — | — |
| RT-10 | ❌ | — | Instrumentación y métricas | RT | S | — | — |
| RT-11 | ✅ | enogueir | Contrato de eventos en [[SOCKET_EVENTS]]; actualizarlo cuando cambien eventos | DOC | S | — | Tabla en wiki |
| RT-F-01 | ✅ | raperez- | `useSocketStore` con `/chat` y `/game` creados una sola vez | FE | M | AUTH-F-01 | Un solo socket por pestaña |
| RT-F-02 | 🟡 | raperez- | Conectar solo con sesión; reconexión con backoff 🔍 _comprobar cortando la red_ | FE | S | RT-F-01 | Reconecta solo tras caída de red |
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
| GAME-B-08 | ⬜ | raperez- | Casos límite: bomba bajo el jugador, doble explosión, jugador atrapado — _revisar los specs y añadir los que falten_ | BE | M | GAME-B-07 | Sin crashes ni estados imposibles |
| GAME-B-09 | 🟡 | raperez- | Fin de partida con **muerte súbita** — victoria/empate por supervivientes hechos (`victory-system.ts`). Falta: al llegar a 0 `matchDurationMs` (180 s, hoy sin usar) pasar a `OVERTIME` (el estado ya existe en `shared/src/game.ts` y el motor lo trata como activo) y cerrar los muros hacia el centro, **anillo a anillo, uno cada 3–4 s** (decidido 2026-11-20); el muro que cae mata al jugador de esa casilla y borra bombas/power-ups | BE | M | GAME-B-07 | Al acabarse el tiempo los muros se cierran; la partida termina con ganador, o empate si mueren a la vez |
| GAME-B-10 | ✅ | raperez- | `game:state` por tick + `game:started` / `game:finished` | RT | M | GAME-B-04 | El cliente se reconstruye solo con lo recibido |
| GAME-B-11 | ✅ | raperez- | `parseInput` valida la forma; el cliente solo manda intención | BE | M | GAME-B-05 | Payload manipulado se rechaza |
| GAME-B-12 | ✅ | raperez- | Specs por sistema con reloj inyectado | QA | L | — | Casos cubiertos sin esperas reales |
| GAME-B-18 | ⬜ | raperez- | Abandono frente a desconexión: un evento para **abandonar** (derrota inmediata: el jugador queda eliminado) y, al **desconectarse**, un tiempo de gracia; si no vuelve, queda eliminado. Hoy quien sale sigue "vivo y quieto" y el servidor le responde `already has an active game` hasta que acaba la partida (en Práctica contra el muñeco, hasta que exista `GAME-B-09`) | BE, RT | M | GAME-B-09 | Abandonar o no volver libera al jugador para otra partida; cerrar una pestaña no mata la partida si otra sigue jugando |
| GAME-B-19 | ⬜ | raperez- | "Mi partida activa": exponer `getActiveGameIdForUser()` (ya existe en `game-manager.service.ts`) por REST o socket, incluida Práctica | BE | XS | — | El front puede saber si tengo una partida en curso y su `gameId` |
| GAME-F-01 | 🟡 | brivera | `GameViewport` con Pixi (PR #84, refactor #105) 🔍 _se cierra con QA-05_ | FE | M | RT-F-01 | Canvas único, se destruye al salir |
| GAME-F-02 | 🟡 | brivera | Escena del mapa 🔍 _se cierra con QA-05_ | FE | M | GAME-F-01 | Mapa visible y escalable |
| GAME-F-03 | 🟡 | brivera | Render de jugadores interpolado 🔍 _se cierra con QA-05_ | FE | M | GAME-F-01 | Los 4 jugadores se distinguen |
| GAME-F-04 | 🟡 | brivera | Bombas y explosiones 🔍 _se cierra con QA-05_ | FE | M | GAME-F-03 | Animaciones sincronizadas con el server |
| GAME-F-05 | 🟡 | brivera | Interpolación entre estados 🔍 _se cierra con QA-05_ | FE | M | GAME-F-03 | Movimiento fluido con latencia |
| GAME-F-06 | ✅ | raperez- | Input de teclado, **gana la última tecla** (PR #107, `keyboard.ts`) | FE | M | GAME-F-01 | Dos flechas a la vez mueven solo en la última pulsada |
| GAME-F-07 | 🟡 | brivera | HUD: vida, bombas, alcance, tiempo y jugadores 🔍 — añadir aviso de "muerte súbita" cuando el tiempo llegue a 0 | FE | M | GAME-F-03 | HUD refleja el estado real |
| GAME-F-08 | ✅ | raperez-, brivera | Pantallas de muerte, victoria, derrota y **empate** (PR #84 y #107) | FE | S | GAME-F-07 | Flujo de fin de partida completo |
| GAME-F-09 | 🟡 | brivera | Rendimiento: FPS con `?debug=1`, pool de explosiones 🔍 _medir en QA-08_ | FE | M | GAME-F-04 | 60 FPS estables con 4 jugadores |
| GAME-F-10 | ❌ | — | Escala del canvas y assets de mejor calidad (opcional) | FE | S | — | — |
| GAME-F-11 | ⬜ | raperez- | Overlay de "reconectando…" durante una caída de red (junto a QA-06) | FE | S | RT-08 | El jugador no pierde la partida en silencio |
| GAME-F-12 | ❌ | — | Prueba de 4 clientes — _absorbida por `QA-05`_ | QA | M | — | — |
| GAME-F-13 | ✅ | brivera | Demo llevada a Rules con bots, cajas y power-ups; `/game/<id>` sin partida → "partida no encontrada"; carpeta `features/game/` reorganizada (PR #105) | FE | L | — | La demo vive en Rules y `/game` ya no cae a la demo |
| GAME-F-14 | ❌ | — | Bots de la demo que huyen y persiguen _(mejora posterior)_ | FE | M | — | — |
| GAME-F-15 | ⬜ | brivera | Render de la muerte súbita: muros que van cayendo desde el snapshot del servidor + aviso visual | FE | M | GAME-B-09 | Los muros que caen se ven en tiempo real en todos los clientes |
| GAME-F-16 | ⬜ | ozamora- | Lobby con partida en curso (incluida Práctica): desactivar `GameConfig` y mostrar el botón "Ir a partida en curso" | FE | S | GAME-B-19 | Con una partida activa no se puede lanzar otra y se vuelve a ella en un clic |
| GAME-F-17 | ⬜ | brivera | Modal al salir o cerrar sesión en mitad de una partida: "abandonar" (derrota) o "dejarla en segundo plano" | FE | S | GAME-B-18 | Nadie abandona una partida sin querer |
| GAME-F-18 | ⬜ | brivera | Unificar la mecha de la demo (`FUSE_MS = 2500` en `demoBombs.ts`) con la del servidor (3 s) | FE | XS | — | La demo y el juego real explotan igual |
| LOBBY-B-01 | ✅ | raperez- | Grupo con anfitrión en memoria (`LobbyService`) | BE | M | RT-02 | Estructura probada |
| LOBBY-B-02 | ✅ | raperez- | Crear, unirse por invitación y salir — _recortado: sin listado de salas, se entra por matchmaking_ | RT | M | LOBBY-B-01 | 5.º jugador rechazado con error claro |
| LOBBY-B-03 | ✅ | raperez-, brivera | Arranque con cuenta atrás de 15 s en el matchmaking — _recortado: sin ready/unready_ | RT | S | LOBBY-B-02 | Cuenta atrás y arranque |
| LOBBY-B-10 | ⬜ | enogueir | Solo el host puede lanzar la partida privada: hoy `requestPrivateMatch()` en `matchmaking.service.ts` no comprueba quién la lanza | RT | XS | LOBBY-B-02 | Un miembro que no es host recibe un error claro |
| LOBBY-F-01 | ✅ | ozamora-, brivera | Lobby con matchmaking PUBLIC/PRIVATE/PRACTICE — _recortado: sin vista de listado de salas_ | FE | M | LOBBY-B-02 | Refleja cambios sin recargar |
| LOBBY-F-02 | ✅ | ozamora- | Sala de espera con slots, host y cuenta atrás — _recortado: sin ready; chat global en la sala_ | FE | M | LOBBY-B-03 | Se ve quién está y cuántos faltan |

## Bloque 4

_Chat básico, amigos, perfiles. Las estadísticas ya no puntúan: están en Extras._

| ID         | Check | Login    | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :--------- | :---- | :------- | :---- | :---- | :--- | :--------- | :----------- |
| CHAT-B-01 | ✅ | raperez- | Chat **global** en memoria, sin BD | BE, RT | M | RT-02 | Los conectados reciben los mensajes |
| CHAT-B-02 | ✅ | raperez- | Broadcast con validación de 1–500 caracteres; el front lo pinta como texto | RT | S | CHAT-B-01 | Límite aplicado y texto saneado |
| CHAT-B-03 | ❌ | — | Mensajes privados 1-a-1 — _decisión: solo chat global_ | RT | M | — | — |
| CHAT-B-06 | ⬜ | enogueir | Throttle por usuario en `chat:send` (`chat.gateway.ts:444`): máx. ~2 mensajes/s con un `Map<userId, lastMessageAt>`; limpiar al desconectar; error con el formato de `AUTH-B-14` | BE | XS | AUTH-B-14 | Enviar en bucle devuelve error y no inunda el chat ni la BD |
| CHAT-F-01 | ✅ | raperez- | `useChatStore` + `chatApi` | FE | S | AUTH-F-02 | Estado accesible desde cualquier vista |
| CHAT-F-02 | ✅ | raperez-, ozamora- | `GlobalChat` con autoscroll y estado vacío (PR #93) | FE | M | CHAT-B-02 | Mensajes nuevos sin recargar |
| CHAT-F-03 | ❌ | — | Chat privado — _decisión: solo chat global_ | FE | M | — | — |
| CHAT-F-04 | ✅ | ozamora- | El chat global sustituye al de `ChatLobby` — _recortado: solo en la sala, no en la partida_ | FE | S | CHAT-F-02 | Un solo chat (el global) en la sala |
| CHAT-F-06 | 🟡 | ozamora- | Renderizado seguro — React escapa por defecto; falta un test que pinte `<script>` como texto | QA | XS | CHAT-F-02 | Un `<script>` enviado aparece como texto |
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
| USER-F-10 | ⬜ | ozamora- | 🐞 Bug: si estás en `/profile/<tu-nombre>` y te lo cambias, `ProfilePage` deja de reconocerte (compara el `:username` viejo de la URL con el nuevo) y pide `/users/<viejo>` → "usuario no encontrado". Al cambiar el username, redirigir a `/profile` (`navigate('/profile', { replace: true })` **antes** de `checkAuth()`) | FE | XS | USER-B-15 | Cambiar el nombre desde `/profile/<nombre>` deja en tu perfil, sin 404 |
| USER-B-16 | ✅ | enogueir | Cambiar el email exige la contraseña actual (issue #99, PR #100) | BE | S | USER-B-02 | Sin contraseña correcta → error |
| USER-B-17 | ⬜ | enogueir | Solicitudes de amistad cruzadas: si ya hay una `PENDING` en sentido contrario, aceptarla en vez de crear otra fila (hoy `request()` hace `findBetween` + `create` sin transacción) | BE | XS | USER-B-05 | Dos usuarios que se piden amistad a la vez acaban con una sola fila `ACCEPTED` |
| USER-F-01 | ✅ | ozamora- | Perfil público `/profile/:username` con avatar, nivel, amistad y bloqueo (PR #89) — _recortado: sin estadísticas (no se reclaman)_ | FE | M | USER-B-03 | Perfil accesible desde el chat y los amigos |
| USER-F-02 | ✅ | ozamora- | Perfil propio editable inline: username, email, contraseña y avatar con recorte (PRs #93 y #104) | FE | M | USER-B-02 | Cambios reflejados sin recargar |
| USER-F-03 | ✅ | ozamora- | Stores y servicios por feature (`features/friends`, `features/auth`) — _recortado: sin `useUsersStore` único_ | FE | S | AUTH-F-02 | Sin fetches sueltos en componentes |
| USER-F-04 | ✅ | ozamora- | Lista de amigos con punto online/offline por socket | FE | M | USER-B-06 | El estado cambia sin recargar |
| USER-F-05 | ✅ | ozamora- | Añadir amigo: buscar → enviar solicitud → ver pendientes | FE | M | USER-B-05 | Solicitud y aceptación reflejadas en la UI |
| USER-F-06 | ✅ | ozamora- | Fallback de avatar con estilos unificados en `layoutStyles` (PR #104) — _recortado: sin componente `Avatar` dedicado_ 🔍 _comprobar en QA-04 que nunca se ve un icono roto_ | FE | S | USER-B-08 | Nunca se ve un icono roto |
| USER-F-07 | 🟡 | ozamora- | Estados de carga, vacío y error en las vistas de usuario 🔍 _revisar_ | FE | S | USER-F-01 | Ninguna vista queda en blanco |
| USER-F-09 | ✅ | ozamora- | UI de bloqueo/desbloqueo y lista de bloqueados (issue #103, PR #104) | FE | M | USER-B-12 | Bloquear y desbloquear desde perfil y amigos |
| LOBBY-B-04 | 🟡 | raperez- | Kick, transferencia de host y reasignación de slots 🔍 _probar con dos cuentas_ | RT | S | LOBBY-B-02 | El host puede salir sin bloquear la sala |
| LOBBY-B-05 | 🟡 | raperez- | Desconexión en sala: liberar slot y estado para el resto 🔍 _probar_ | RT | S | LOBBY-B-02 | Los demás siguen jugando |
| LOBBY-B-06 | ❌ | — | Matchmaking por nivel/XP | RT | M | — | — |
| LOBBY-B-07 | 🟡 | raperez- | Invitaciones directas a partida 🔍 _probar invitar y unirse con dos cuentas_ | RT | S | LOBBY-B-02 | Receptor se une con un clic |
| LOBBY-B-09 | ⬜ | enogueir | `lobby:invite` (`chat.gateway.ts:232`): cambiar `findUnique({ where: { username } })` por `findFirst` con `mode: 'insensitive'` | RT | XS | LOBBY-B-07 | Invitar a `Raul` encuentra a `raul` |
| LOBBY-B-08 | ✅ | raperez- | Transición sala → partida y unión a la room — _recortado: sin `Match` en BD (stats no se reclaman)_ | BE, RT | M | GAME-B-01 | Todos los clientes entran en la misma partida |
| LOBBY-F-03 | ⬜ | ozamora- | Pantalla de "conectando a partida" y errores de sala recuperables | FE | S | LOBBY-F-01 | Error de sala no deja la pantalla en blanco |
| LOBBY-F-04 | ✅ | raperez-, ozamora- | Invitaciones entrantes y unirse en un clic | FE | S | LOBBY-B-07 | Notificación visible y accionable |
| LOBBY-B-11 | ⬜ | enogueir | 🐞 Bug: el front escucha `lobby:left` (`useLobbyStore.ts:137`, pone `lobby: null` y el aviso "Has salido del lobby") pero el backend nunca lo emite; emite `user:left_lobby` a los que se quedan, y eso no lo escucha nadie. Arreglo en **backend**: en `handleLeaveLobby` emitir `lobby:left` **solo a quien sale** y **antes** de `lobby:state`; quitar los dos `user:left_lobby` (`chat.gateway.ts:132` y `:421`), porque `lobby:updated` ya avisa a los demás. ⚠️ No mandar `lobby:left` a los que se quedan: les borraría su lobby | RT | XS | — | Al salir ves "Has salido del lobby" y tu lobby individual; los demás ven la sala actualizada |
| GAME-B-14 | 🟡 | raperez- | Reconexión a partida en curso — `game:join` devuelve el snapshot; falta el tiempo de gracia (va con `GAME-B-18` y QA-06) | RT | M | RT-08 | El jugador vuelve a su partida |
| GAME-B-15 | ✅ | raperez- | Limpieza de partidas terminadas: `removeFinishedSession()` se llama en `onTick` (PR #107) | BE | S | GAME-B-09 | Sin partidas terminadas en memoria |
| QA-03 | ❌ | — | Tests e2e de partida completa — _se cubre con QA-05 manual_ | QA | L | — | — |
| QA-04 | ⬜ | brivera | Cero errores ni warnings en la consola de Chrome en todas las vistas | QA | S | AUTH-B-14 | Checklist por vista en verde |

## Bloque 5

_Los **5 bonus**, el pulido y el README de evaluación._

**⚠️ `SPEC-*` y `GAME-B-16` requieren una partida jugable. Sin eso valen 0.**

### Bonus spectator (1 pt)

| ID        | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :-------- | :---- | :---- | :---- | :---- | :---: | :--------- | :----------- |
| SPEC-B-01 | ✅ | ozamora- | `game:input` exige ser participante; el espectador no puede mover ni poner bombas | RT | M | RT-03 | Un socket spectator no puede ejecutar `move` ni `drop_bomb` |
| SPEC-B-02 | ✅ | ozamora- | `game:join` con `spectator: true` responde con el snapshot completo | RT | M | SPEC-B-01 | Un espectador que entra tarde ve el tablero completo |
| SPEC-B-03 | ✅ | ozamora- | Entrar como espectador sin ocupar slot — acepta cualquier estado salvo `FINISHED` (incluido `COUNTDOWN`) — _recortado: se entra desde la lista de amigos (`SPEC-F-02`); sin contador de espectadores_ | RT | S | SPEC-B-01 | El espectador no cuenta como jugador |
| SPEC-B-04 | 🟡 | raperez- | Jugador eliminado sigue viendo su partida 🔍 _comprobar que al morir no te saca de la partida_ | RT | S | SPEC-B-01 | Al morir, el cliente sigue viendo la partida sin input |
| SPEC-F-01 | ✅ | ozamora-, brivera | Vista de espectador con `GameViewport` y controles deshabilitados (`2f49e1d`) | FE | M | SPEC-B-02 | Se ve igual que como jugador, sin controles |
| SPEC-F-02 | ✅ | ozamora- | Botón "espectar" en la lista de amigos cuando el amigo está en partida — _recortado: sin lista de partidas en curso_ | FE | S | SPEC-F-01 | Un usuario puede ver una partida ajena en un clic |
| SPEC-F-03 | ✅ | ozamora- | Indicador visual de espectador (overlay) — _recortado: sin contador de espectadores_ 🔍 _comprobar que hay botón para volver al lobby_ | FE | XS | SPEC-F-01 | El cliente distingue espectador de jugador |

### Bonus i18n (1 pt)

| ID    | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :---- | :---- | :---- | :---- | :---- | :---: | :--------- | :----------- |
| FE-06 | 🟡 | ozamora-, brivera | EN/ES/IT + `useLanguageStore` + switcher 🔍 _probar el cambio en caliente en todas las vistas, incluida la partida, y buscar textos sin traducir fuera de `locales/`_ | FE | M | FE-02 | Tres idiomas cambiables en caliente, la preferencia persiste y no quedan textos fijos |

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
| FE-07 | 🟡 | ozamora- | Accesibilidad básica — falta teclado completo en drawer/dropdown 🔍 _probar toda la navegación con teclado_ | FE | M | FE-02 | Se navega todo con teclado |
| FE-11 | ⬜ | ozamora- | Ocultar del menú el enlace a Estadísticas (la página es estática) | FE | XS | — | No hay forma de llegar a `StatsPage` desde la UI |
| FE-12 | 🟡 | ozamora- | Validación en todos los formularios — **hechos** con `validation.ts`: login, registro, username y email del perfil, cambio de contraseña, avatar; el chat global limita a 1–500. **Faltan dos:** `AddFriendCard.tsx` (envía la solicitud sin `validateUsername`) e `InviteFriendToLobbyForm.tsx` (solo `trim()` y `maxLength={32}`, cuando el máximo es 20). Usar `validateUsername()` y `maxLength={USERNAME_MAX_LENGTH}` en los dos y mostrar el error traducido. Cuando cambie `AUTH-B-02`, actualizar `validateNewPassword()` | FE | XS | — | Ningún formulario envía un username o una contraseña que el backend vaya a rechazar por formato |
| FE-13 | ⬜ | brivera | Logo "ft_bomberman" en una sola línea 🔍 _revisar en Header, HeaderPublic y LandingPage_ | FE | XS | — | El logo no se parte en ningún ancho |
| CLEAN-01 | ⬜ | ozamora- | Limpieza para la evaluación: código comentado de 2FA (`PrivateProfileView.tsx:93` y `:312`) y claves `twoFactor*` en `locales/*/profile.ts`; `twoFaEnabled` en `shared/src/users.ts` y `user.mapper.ts` (coordinado con `DB-13`); `frontend/src/http_tests.txt`; `createLobby` sin uso en `useLobbyStore.ts`; READMEs de plantilla de `frontend/` y `backend/` | FE, BE | S | — | Ni rastro de 2FA, archivos de prueba ni plantillas; `make allcheck` en verde |

### Cierre y evaluación

| ID     | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :----- | :---- | :---- | :---- | :---- | :---: | :--------- | :----------- |
| QA-05 | ⬜ | brivera | Prueba multiusuario: 4 navegadores (al menos 2 PCs distintos), partida completa hasta el final | QA | L | GAME-B-09 | Sin desync ni corrupción; resultado anotado (fecha, PCs, qué falló). Una grabación de pantalla es opcional, como respaldo |
| QA-06 | ⬜ | raperez- | Prueba de reconexión: cortar la red o el backend, reconectar y recuperar la partida | QA | M | GAME-B-14 | El jugador vuelve a su partida |
| QA-07 | ⬜ | enogueir | Revisión de seguridad: cookies, cabeceras y rate limit de Nginx, validación de inputs, secretos | QA | M | AUTH-B-11 | Sin hallazgos abiertos |
| QA-08 | ⬜ | brivera | Rendimiento: 4 clientes, FPS con `?debug=1` y tamaño de mensajes | QA | M | GAME-F-09 | Números medidos y anotados |
| QA-09 | ⬜ | ozamora- | Accesibilidad: teclado y lector + contraste | QA | S | FE-07 | Sin bloqueos para teclado |
| QA-10 | ⬜ | Los 4 | Checklist final de Definition of Done con evidencia por punto del subject | QA | S | — | Cada punto tiene captura o log |
| QA-11 | ⬜ | brivera | Demo de spectator: entrar a una partida en curso y ver el tablero completo | QA | M | SPEC-F-01 | El espectador ve la partida sin input y sin desync |
| QA-12 | ❌ | — | Demo de Practice Mode contra bot — _el bot es un muñeco estático_ | QA | M | — | — |
| INF-15 | ⬜ | enogueir | `.mailmap` en la raíz del repo para unificar las identidades de git (p. ej. `Dardo95`/`Eduardo Nogueira Santo-Tomas`, `RaulPerezDEV`/`raperez-`/`Raúl José Pérez Medina`, `briveraarg`/`Bren Rivera`, `OliverKingz`/`Oliver Zamora`) | DOC | XS | — | `git shortlog -sn` muestra 4 personas |
| DOC-03 | ⬜ | Los 4 | README: roles del equipo, metodología (incluye las convenciones de `SHR-03`) y herramientas de PM | DOC | S | DOC-02 | Responde a las preguntas de evaluación |
| DOC-04 | ⬜ | Los 4 | README: ERD del esquema y features mapeadas a cada responsable | DOC | M | DB-12 | Diagrama + tabla de features |
| DOC-05 | ⬜ | Los 4 | README: tabla módulo → puntos, justificación técnica y uso de IA. Contar lo que hay de verdad: snapshot completo por sala a 20 Hz (no deltas), chat global solo en tiempo real, bot no reclamado, rate limit y cabeceras en Nginx | DOC | M | — | Las 12 entradas (7 Major + 5 Minor) con su justificación |
| DOC-06 | ⬜ | Los 4 | README: contribuciones individuales y retos superados (un párrafo por persona) | DOC | M | — | Uno por persona, específico |
| DOC-07 | ⬜ | Los 4 | Wiki: `HOME` con el estado real y enlaces — _recortado: ROADMAP y FASE1 ya están en `old/`_ | DOC | S | DOC-02 | La wiki no contradice el código |
| DOC-08 | ❌ | — | Guía de contribución — _absorbida por `DOC-03`_ | DOC | S | — | — |
| DOC-09 | ⬜ | Los 4 | Ensayo de defensa: guion de demo de 5–8 min + FAQ (incluye por qué OAuth se enseña en localhost) | DOC | M | QA-05 | Ensayo hecho por el equipo |
| DOC-10 | ✅ | enogueir | Actualizar `SET-UP.md` §2: sale Game stats, entra OAuth, sale Design system como seguro (2026-11-20) | DOC | S | — | SET-UP y TO-DO dicen lo mismo |

_Al cerrar este bloque: los 7 Major validados en demo, los 5 Minor de bonus funcionando y el README con las 11 secciones del subject._

## Extras — fuera del plan (0 puntos)

_No suman puntos. Se cogen solo si todo lo anterior está validado. En el README van en Features, **nunca** en Modules._

### Modo práctica — muñeco de entrenamiento

| ID    | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :---- | :---- | :---- | :---- | :---- | :---: | :--------- | :----------- |
| AI-01 | ✅ | raperez- | El bot existe como jugador — _recortado: muñeco estático, no se mueve_ | BE | M | GAME-B-05 | El muñeco aparece en la partida y puede morir |
| AI-06 | ✅ | raperez- | Modo `PRACTICE` con cola propia; los lobbies humanos nunca se rellenan con bots | BE | S | AI-01 | Se juega solo contra el muñeco; los lobbies humanos quedan intactos |
| AI-09 | ⬜ | brivera | Renombrar en la UI (EN/ES/IT) "práctica contra bot" a "muñeco de entrenamiento" | FE | XS | AI-06 | Nadie espera un bot que se mueva |
| AI-02..05, AI-07, AI-08 | ❌ | — | Pathfinding, peligro, objetivos, política, tests y registro de decisiones del bot | BE | — | — | — |

### Estadísticas e historial (no se reclama; solo si sobra tiempo)

| ID        | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :-------- | :---- | :---- | :---- | :---- | :---: | :--------- | :----------- |
| STAT-B-01 | ✅ | enogueir, raperez- | Servicio de estadísticas con victorias, derrotas y **empates** (PRs #83 y #107) | BE | M | — | Cálculo correcto con datos de prueba |
| STAT-B-02 | ✅ | enogueir | `GET /api/users/:username/stats`, `/me/stats` y `/me/matches` (PR #83) | BE | S | STAT-B-01 | Endpoints responden y paginan |
| STAT-B-08 | ✅ | raperez- | Empate en BD y stats: `MatchPlayerResult.DRAW` (PR #107) | DB, BE | S | — | Un empate cuenta como empate |
| STAT-F-05 | ✅ | ozamora- | `LevelProgress` en el perfil propio y público — _decidido no ponerlo en la navbar_ (el XP solo viene del seed) | FE | S | — | Barra de progreso visible |
| GAME-B-13 | ⬜ | — | Persistir resultado al terminar: `Match`, `MatchPlayer`, kills (del dueño de la bomba), ganador o empate, XP — hoy no se guarda nada | DB, BE | M | GAME-B-09 | El historial aparece en el perfil |
| STAT-B-03 | ⬜ | — | `GET /api/leaderboard` | BE | S | GAME-B-13 | Ranking con paginación |
| STAT-B-04 | ⬜ | — | XP y subida de nivel al ganar | BE | S | GAME-B-13 | XP sube solo al ganar |
| STAT-F-01..03 | ⬜ | — | `StatsPage` con datos reales y empates, historial paginado y leaderboard con tu fila resaltada (y volver a mostrar el enlace, `FE-11`) | FE | M | STAT-B-03 | Datos reales en la página |

### Otros extras (solo si sobra tiempo)

| ID     | Check | Login | Tarea | Capas | Est. | Depende de | Hecho cuando |
| :----- | :---- | :---- | :---- | :---- | :---: | :--------- | :----------- |
| INF-14 | ⬜ | enogueir | Túnel con dominio fijo (p. ej. Cloudflare Tunnel) para registrar en Google una redirect URI que no dependa de la IP del PC | INFRA | M | QA-13 | Login con Google desde un PC que no es el servidor |
| NOTIF-F-01 | ⬜ | — | Notificaciones globales con toasts (`sonner`, ya montado) para invitaciones y solicitudes fuera del lobby | FE | S | — | Una invitación se ve en cualquier vista |
| GAME-B-20 | ❌ | — | No reenviar el mapa completo en cada tick (deltas) — _opcional; en el README se explica que se manda el snapshot completo_ | RT | M | — | — |

### Descartados

| Grupo | IDs | Motivo |
| :---- | :-- | :----- |
| Torneos | ❌ TRN-B-01..05, TRN-F-01..03 | Muy grande, no puntúa. Las tablas se borran en `DB-13` |
| Gamificación — logros | ❌ STAT-B-05..07, STAT-F-04 | Depende de guardar partidas; no puntúa |
| Chat avanzado | ❌ CHAT-B-04, CHAT-B-05, CHAT-B-07, CHAT-F-05 | Decisión: solo chat global, sin BD. El bloqueo no filtra el chat global (es público) |
| Public API | ❌ — | Nunca hubo tareas ni código |
| 2FA | ❌ AUTH-F-09/10 | Descartado; limpieza en `DB-13` y `CLEAN-01` |

## Guía rápida

1. Mira el [Reparto](#reparto-de-lo-pendiente) y entra al bloque de tu tarea.
2. Recorre cada bloque de arriba a abajo: el orden ya está pensado para desbloquear trabajo sin saltos.
3. Usa `✅` cuando una tarea esté lista o cerrada, `🟡` cuando esté en progreso y `❌` si se rechaza o se aparca.
4. Rellena `Login` con la persona que la está llevando.
5. Antes de mover una tarea a Done, revisa que cumple literalmente el campo `Hecho cuando`.
6. Si una tarea depende de algo anterior, no la tomes todavía aunque esté visible.
7. Si una persona tiene una tarea en marcha, no le asignes otra hasta que libere WIP.
