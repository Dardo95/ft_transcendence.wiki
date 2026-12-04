# Tareas pendientes y bloques de ejecución

> **Sincronizado: 2026-12-04** con `main` @ `8f0846d`, PRs mergeados (hasta `#168`), **PRs abiertos `#162` y `#177` (contados como ✅)**, rama activa `feat/f-game-assets` (`#156`) e issues (hasta `#176`).
>
> *Estado maestro de todos los bloques:* [[TO-DO]] · *Resumen estratégico, riesgos y decisiones:* [[PENDING]].

---

## 1. Lo que falta — Ruta mínima por prioridad

### ⚡ Fase 0 — Documentación y QA acelerados con IA (Copilot + edición humana)

*Trabajo que podemos generar/automatizar en su mayor parte con Copilot/IA desde ya y luego revisar entre los 4.*

- [ ] **`DOC-02` · `DOC-03` · `DOC-04` · `DOC-05` · `DOC-06` (`README.md` raíz — Los 4 + Copilot):** hoy `README.md` tiene 1 sola línea **sin cursiva**. Debe estar en inglés, empezar exactamente por `*This project has been created as part of the 42 curriculum by brivera, raperez-, enogueir, ozamora-.*` e incluir las 11 secciones obligatorias de `SUBJECT.md` Cap. VI:
  - `DOC-02`: Description, Instructions (prerrequisitos, `.env`, `make`, `make dev`) y Resources / AI usage.
  - `DOC-03`: Team Information (PO `brivera`, PM `ozamora-`, Tech Lead `enogueir`, Full Stack `raperez-`), Project Management (metodología, convenciones de `SHR-03`, GitHub Issues/Projects, Discord/WhatsApp).
  - `DOC-04`: Technical Stack justificado, Database Schema (ERD) y Features List mapeada a cada responsable.
  - `DOC-05`: Modules (tabla de los 7 Major = 14 pts + 5 Minor = 5 pts = 19 pts con justificación técnica honesta: snapshot completo a 20 Hz por sala, chat global en memoria solo en sala, `prisma db push`, rate limit/headers en Nginx, OAuth demostrado en `localhost`, bot `"1 vs Bot"` y stats solo en *Features*).
  - `DOC-06`: Individual Contributions (un párrafo específico y verificable por persona + retos superados — **edición humana obligatoria**).
- [ ] **`DB-12` (ERD del esquema en Mermaid — IA + revisión):** generar diagrama Mermaid directo desde `backend/prisma/schema.prisma` (`User`, `Match`, `MatchPlayer`, `Friendship` + enums) para incrustar en `README.md` (`DOC-04`).
- [ ] **`INF-01` · `INF-08` · `INF-12` (datos técnicos de infra para el README — IA + revisión):**
  - `INF-01`: versiones exactas de Node (20+), pnpm y Docker.
  - `INF-08`: tabla variable → servicio → obligatoriedad en producción (cruzada con `.env.example` limpio de PR `#162` y `docker-compose.yml`).
  - `INF-12`: sección breve "HTTPS en local" (limitaciones de certificados autofirmados y cómo regenerarlos con `make`).
- [ ] **`DOC-09` (guion base de defensa + FAQ — Los 4 + IA):** generar con IA un guion de demo de 5–8 min y FAQ (OAuth en `localhost`, esquema `Match`/`MatchPlayer`, snapshot 20 Hz, Argon2id + cookies HttpOnly + Nginx, `db push`), y hacer ensayo rápido en voz alta antes de la evaluación.
- [ ] **`QA-10` (plantilla de checklist final DoD — Los 4 + IA):** generar tabla 1 a 1 con cada ítem de `EVAL.md` para ir marcando evidencias/capturas durante la sesión de QA en 42.

---

### 🔴 Crítico / Bloqueante (hacer sí o sí para aprobar y no perder módulos)

- [ ] **Trámite Git — Mergear `PR #162` (`INF-17`) y `PR #177` (`GAME-B-21..24`, `GAME-F-20/22/23/24`):** sin mergear a `main` no cuentan en la evaluación (`EVAL.md`: solo se evalúa el repo clonado).
- [ ] **`README.md` completo (`DOC-02`..`06`, `DB-12`, `INF-01`, `INF-08`, `INF-12` — Los 4 + Copilot):** bloqueante en *README Verification* y *Module Points* (`EVAL.md`). Ver detalle en Fase 0.
- [ ] **`INF-16` (`.env` propio sin `changeme` — Los 4, cada uno en su PC):** contraseña de Postgres en `POSTGRES_PASSWORD` y `DATABASE_URL`, y credenciales de Google con callback `https://localhost:8443/api/auth/google/callback` (variables de 42/GitHub/2FA ya borradas de `.env.example` en `PR #162`). Confirmar cero secretos trackeados en git (`EVAL.md`: fallo inmediato si se filtra algo).
- [ ] **`QA-13` (prueba limpia en PC de 42 — Los 4):** `git clone` en carpeta vacía → `make` en un solo comando (y 2.º `make` → `Nothing to be done for 'all'`) → login con Google por `https://localhost:8443` en el PC servidor → desde otro PC por IP, confirmar que el botón de Google no rompe la app. *(Blinda Deployment + Bonus OAuth = 1 pt sin reserva).*
- [ ] **`QA-04` (consola de Chrome limpia):** cero errores ni warnings en consola recorriendo login, lobby, partida, espectador y Rules **sobre `make` (con Nginx y CSP activos, no solo `make dev`)**. Revisar carga de assets (`GameScene.ts`, `textures.ts`), StrictMode Pixi, avatar y sockets. *(Blinda Browser Compatibility en `EVAL.md`).*
- [ ] **`QA-05` (prueba multiusuario en ≥2 PCs — Los 4):** 3–4 cuentas reales en **al menos 2 PCs distintos**, partida completa hasta muerte súbita/ganador, sin desync ni corrupción. *(Blinda Major Remote players + Major Multiplayer 3+ = 4 pts críticos).*
- [ ] **`QA-06` (prueba de reconexión):** cortar red o reiniciar `backend` durante una partida activa, reconectar dentro de la gracia de 30 s (`GAME-B-14`, `GAME-B-18`) y comprobar resync completo del tablero. *(Blinda Major Remote players = 2 pts).*
- [ ] **`QA-11` (demo de Spectator mode):** entrar como espectador a una partida ya empezada desde la lista de amigos, comprobar tablero completo en tiempo real, `GameTopBar`, zoom, fullscreen, sin input y salida limpia. *(Blinda Bonus Spectator = 1 pt sin reserva).*
- [ ] **`FE-06` (pasada final de i18n EN/ES/IT — IA + verificación):** script/auditoría de claves faltantes y textos literales en `frontend/src/` (especialmente vistas nuevas de `#150`, `#151`, `#166`, `#177`) + prueba manual de cambio en caliente en todas las vistas y persistencia tras F5. *(Blinda Bonus i18n = 1 pt sin reserva).*
- [ ] **`QA-07` + `INF-05` (seguridad + HTTPS/WSS sobre `make`):**
  - `INF-05`: `curl -k https://localhost:8443/api/health` → `200`, y verificar WSS en DevTools.
  - `QA-07`: confirmar `429` JSON tras exceder rate limit en `POST /api/auth/login` y `/register` (`AUTH-B-11`), cabeceras de seguridad presentes (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, CSP sin bloqueos), cookies `HttpOnly`/`SameSite=Lax`/`Secure`, validación de inputs (vacíos, formatos inválidos, XSS/SQLi) y cero secretos en repo.

---

### 🟠 Imprescindible para la defensa (alto impacto / poco esfuerzo)

- [ ] **`CLEAN-01` (limpieza de código muerto y restos de 2FA, ~10 min):**
  - Borrar líneas comentadas de 2FA en `frontend/src/features/auth/components/ProfilePagePrivate.tsx` (`:113-115` y `:332-334`).
  - Borrar claves `twoFactor`, `twoFactorEnabled`, `twoFactorDisabled` en `frontend/src/locales/{en,es,it}/profile.ts`.
  - Borrar `createLobby` sin uso en `frontend/src/features/chat/store/useLobbyStore.ts` (`:36` y `:176`).
  - *(Nota: `twoFaEnabled` en `shared/src/users.ts` y `user.mapper.ts` ya fue eliminado en `#155`.)*
- [ ] **`USER-B-18` (coherencia de validación de username, ~5 min):** cambiar `@MaxLength(64)` por `@MaxLength(USERNAME_MAX_LENGTH)` (`20`, importado de `@transcendence/shared`) en `backend/src/users/dto/update-profile.dto.ts:6`.
- [ ] **`FE-04` (Error Boundary global, ~15 min):** añadir un `ErrorBoundary` mínimo envolviendo las rutas en `frontend/src/App.tsx` (la página 404 ya existe en `#125`) para que un error de render nunca deje pantalla blanca en la demo.
- [ ] **`FE-08` (verificación responsive móvil y tablet, ~20 min):** probar en Chrome DevTools (desktop + móvil/tablet) las pantallas principales y corregir cualquier desborde horizontal evidente (`EVAL.md` exige probar ≥2 tamaños de pantalla).
- [ ] **`LOBBY-B-05` · `LOBBY-B-07` · `RT-08` · `RT-F-02` (pruebas con 2 cuentas):** verificar en la sesión de QA: desconexión en sala libera slot (`LOBBY-B-05`), invitación directa y unión en un clic (`LOBBY-B-07`), F5 en lobby mantiene grupo/matchmaking (`RT-08`) y reconexión con backoff tras corte de red (`RT-F-02`).
- [ ] **`DOC-09` (ensayo real de defensa en equipo — Los 4, ~20–30 min):** repasar el guion de 5–8 min y acordar quién responde sobre cada módulo, seguridad, esquema Prisma y posible *live modification*.

---

### ⚡ Quick wins (80–90% hechos, remate en minutos)

- [ ] **`SHR-08` (2 min):** añadir enlace al tablero de GitHub Projects en `wiki/HOME.md` → ✅.
- [ ] **`INF-06` (5 min):** `docker-compose.yml`, `docker-compose.dev.yml` y `Makefile` ya usan `postgres`; confirmar con `grep` que no quedan referencias antiguas en docs activas → ✅.
- [ ] **`INF-09` (2 min):** `.gitignore` ya cubre `.env`, `certs/`, `node_modules/`, `*.log`, `dist/` (y `.make/` en `PR #162`); confirmar `git status` limpio tras `make` → ✅.
- [ ] **`AUTH-B-18` (10 min):** en `backend/src/auth/auth-cookie.ts:12`, derivar `maxAge` de `JWT_EXPIRES_IN` (o decidir en equipo fijar ambos a `24h` y quitar la variable de `.env.example`).
- [ ] **Cerrar Issue `#106` en GitHub (1 min):** ya resuelta íntegramente en PRs `#144` y `#153`.
- [ ] **`LOBBY-F-05` (miniaturas de mapas, ~10 min, 🟡 issue `#156`):** nombres y dimensiones reales ya están hechos en `PR #177`; solo faltan las capturas `map2_lobby.png` y `map3_lobby.png` para `MapSelector.tsx` (hoy los 3 usan `map1_lobby.png`).

---

### 🟢 Pulido / 🔵 Extra *(NO hacer salvo que sobre tiempo — decisiones de recorte/descarte pendientes de equipo)*

- [ ] **`SHR-10` (🟡 parcial):** `PLAYER_HALF_SIZE` (`0.3`) ya está en `shared/src/overtime.ts` y lo usan backend y demo (`#151`). *Propuesta equipo: dar por cerrada sin mover de archivo ni tocar `COLLISION_EPSILON`.*
- [ ] **`GAME-F-19` (🟡 parcial):** hitbox `0.3`, mecha, power-up de velocidad, niveles enteros y `demoMap` ya están alineados (`#151`, `PR #177`). *Propuesta equipo: cerrar con el alcance actual sin hacer `GAME-B-25`.*
- [ ] **`GAME-B-25` (L):** extraer motor puro (movimiento/colisiones/explosiones/power-ups) a `shared`. *Propuesta equipo: ❌ descartar (sin Issue/PR/commits, alto riesgo de regresiones).*
- [ ] **`GAME-F-27` (L):** predicción local y reconciliación del jugador propio. *Propuesta equipo: ❌ descartar (sin Issue/PR/commits, la interpolación ya cubre Remote players).*
- [ ] **`SHR-09` (M):** centralizar todos los tiempos y límites en `shared`. *Propuesta equipo: ❌ descartar (refactor puro, sin Issue/PR/commits).*
- [ ] **`GAME-F-11` (S):** overlay *"reconectando…"* durante corte de red. *Propuesta equipo: opcional / ❌ si `QA-06` funciona limpio.*
- [ ] **`FE-13` (🟡 issue `#156`):** logo `ft_bomberman` en una línea en Header/Landing.
- [ ] **`FE-05`:** revisión global de estados de carga en navegador (ya cubierto en perfil/amigos `#141` y lobby `#141`).
- [ ] **`GAME-F-09` + `QA-08`:** medición formal de 60 FPS (`?debug=1`) y tamaño de mensajes. *Propuesta equipo: comprobar rápidamente durante `QA-05`.*
- [ ] **`DOC-07` (Los 4):** puesta al día completa de la wiki. *Propuesta equipo: limitar a `HOME.md` (`SHR-08`) y corregir `SET-UP.md:246` (`AI-09`).*
- [ ] **Rama `feat/f-game-assets` (🟡 issue `#156`, rama activa de `brivera` sin PR):** sprites direccionales, explosiones direccionales y decoración de mesas. ⚠️ *Toca `GameScene.ts` (conflicto con `PR #177`): decidir en equipo si se rebasa hoy o se aparca.*
- [ ] **Extras (0 pts):** `GAME-B-13`, `STAT-B-03/04`, `STAT-F-01..03` (persistir partidas/stats), `FE-07` (`#120`) + `QA-09` (`#121`) (accesibilidad teclado, ya en Extras), `INF-14` (túnel dominio fijo), `NOTIF-F-01` (toasts globales).

---

## 2. Agrupación por contexto (Críticos + Imprescindibles + Quick wins)

*Mismos ítems 🔴 + 🟠 + ⚡ de arriba, agrupados en **8 bloques coherentes** por contexto/archivos para cogerlos en paralelo sin pisarse (sin reparto individual fijo; marcados solo los bloques que requieren a **Los 4**).*

### Grupo 0 — Trámite Git, GitHub y enlaces (5 min)
> **Contexto:** GitHub PRs/Issues y wiki. Desbloquea que `main` tenga todo el código final.
* Mergear **`PR #162`** (`INF-17`) y **`PR #177`** (`GAME-B-21..24`, `GAME-F-20/22/23/24`).
* Cerrar **Issue `#106`** (resuelta por `#144` y `#153`).
* **`SHR-08`:** añadir enlace a GitHub Projects en `wiki/HOME.md`.
* *(Opcional 1 min)* Alinear `wiki/SET-UP.md:246` (quitar mención obsoleta a `AI-09`).

### Grupo 1 — ⚡ Fase 0: `README.md` y documentación con Copilot + revisión (en paralelo desde ya; edición final: Los 4)
> **Contexto:** `README.md`, `backend/prisma/schema.prisma`, `.env.example`, `docker-compose.yml`, `wiki/`.
* **`DOC-02` · `DOC-03` · `DOC-04` · `DOC-05` · `DOC-06`:** borrador íntegro en inglés con Copilot + edición humana obligatoria de **Los 4** (en especial línea 1 en cursiva, *Individual Contributions* y honestidad técnica).
* **`DB-12`:** ERD en Mermaid generado desde `schema.prisma` e insertado en `README.md`.
* **`INF-01` · `INF-08` · `INF-12`:** versiones toolchain, tabla de variables por servicio y sección "HTTPS en local" dentro del `README.md`.
* **`QA-10` (plantilla)** y **`DOC-09` (borrador guion + FAQ):** preparados con IA para usarlos en el Grupo 6 y Grupo 7.

### Grupo 2 — Micro-fixes de Backend & Higiene de Repo (1 PR pequeño, ~20 min)
> **Contexto:** `backend/src/users/dto/`, `backend/src/auth/`, `.gitignore`, `Makefile`, `docker-compose*.yml`.
* **`USER-B-18`:** `UpdateProfileDto.username` → `@MaxLength(USERNAME_MAX_LENGTH)`.
* **`AUTH-B-18`:** sincronizar `maxAge` de `auth-cookie.ts` con `JWT_EXPIRES_IN` *(o fijar a 24 h si el equipo recorta)*.
* **`INF-06`:** confirmar con `grep` nombre único `postgres` en repo/docs.
* **`INF-09`:** confirmar `.gitignore` y `git status` limpio tras `make`.

### Grupo 3 — Limpieza, resiliencia e i18n de Frontend (1 PR pequeño, ~35–45 min)
> **Contexto:** `frontend/src/App.tsx`, `frontend/src/features/auth/`, `frontend/src/features/chat/store/`, `frontend/src/locales/{en,es,it}/`.
* **`CLEAN-01`:** eliminar 2FA comentado en `ProfilePagePrivate.tsx`, claves `twoFactor*` en locales y `createLobby` en `useLobbyStore.ts`.
* **`FE-04`:** añadir `ErrorBoundary` mínimo en `App.tsx`.
* **`FE-06`:** auditoría asistida por IA/script de claves EN/ES/IT y textos hardcoded + verificación de cambio en caliente en todas las vistas.

### Grupo 4 — UI visual, responsive y miniaturas (Frontend, ~30 min)
> **Contexto:** `frontend/src/features/lobby/components/MapSelector.tsx`, `frontend/src/assets/`, layouts CSS.
* **`FE-08`:** prueba responsive en móvil/tablet (Chrome DevTools) y fix de cualquier desborde horizontal.
* **`LOBBY-F-05`:** añadir miniaturas `map2_lobby.png` y `map3_lobby.png` al selector del lobby.
* *(Decidir antes de abrir PR)* si entra algo de **`feat/f-game-assets`** (`#156`) o `FE-13` tras mergear `#177`.

### Grupo 5 — Verificación técnica sobre `make` con Nginx + CSP (local, ~30 min)
> **Contexto:** stack completo de producción (`make`), Nginx (`https://localhost:8443`), Chrome DevTools y `curl`.
* **`INF-05`:** verificar HTTPS (`curl -k https://localhost:8443/api/health` → 200) y WSS.
* **`QA-07`:** probar rate limit 429 en login/register, cabeceras de seguridad, CSP, cookies `HttpOnly`, validación de inputs (vacíos/XSS/SQLi) y cero secretos en repo.
* **`QA-04`:** recorrer login, lobby, juego, espectador y Rules con consola de Chrome abierta sobre `make` y confirmar **0 errores y 0 warnings**.

### Grupo 6 — Sesión de QA integrada en 42 con ≥2 PCs (~40 min — Los 4)
> **Contexto:** PCs reales del cluster de 42, red local, 4 cuentas activas.
* **`INF-16` + `QA-13`:** `git clone` en carpeta vacía, `.env` sin `changeme`, `make` (y 2.º `make` sin relink), Google OAuth en `localhost` y verificación de botón Google por IP.
* **`QA-05` + `LOBBY-B-05` + `LOBBY-B-07` + `RT-08`:** 4 jugadores en ≥2 PCs → invitación directa, F5/desconexión en sala, chat global y partida completa hasta el final.
* **`QA-06` + `RT-F-02`:** cortar red/backend durante partida y verificar reconexión + resync.
* **`QA-11`:** entrar como espectador a partida en curso desde lista de amigos.
* **`QA-10` (+ chequeo rápido `QA-08`):** rellenar evidencias del checklist final y confirmar `make allcheck` en verde.

### Grupo 7 — Ensayo de defensa (~20–30 min — Los 4)
> **Contexto:** demo final y preguntas de `EVAL.md`.
* **`DOC-09`:** ensayo cronometrado de 5–8 min, reparto de explicación por módulo (7 Major + 5 Minor), arquitectura (React/Pixi, NestJS/Socket.IO, Postgres/Prisma, Nginx), seguridad (Argon2id + cookie HttpOnly + CSP) y respuestas honestas (`Match`/`MatchPlayer`, snapshot 20 Hz, `db push`, OAuth en `localhost`, `"1 vs Bot"`).

---

## 3. Referencia — Ya cerrado del Bloque 6 (revisión del juego del 27/11)

- [x] ✅ **`GAME-B-21` · `GAME-F-24`:** velocidad como nivel entero (`1..MAX_SPEED_LEVEL`) en snapshots, HUD, espectador, lobby y demo — `ozamora-` `(PR #177, issues #170, #171)`.
- [x] ✅ **`GAME-B-22` · `GAME-B-23` · `GAME-B-24` · `GAME-F-22`:** `parseMapText` y `MAP_LIMITS` (`3..45` × `3..29`) en `shared`; 3 arenas de distintos tamaños (Classic `13×11`, Maze `17×13`, Four Sections `21×15`); terrenos y símbolos unificados (`.` `FLOOR`, `#` `WALL`, `O` `DESTRUCTIBLE`, `X` `INDESTRUCTIBLE`) — `ozamora-` `(PR #177, issues #172–#175)`.
- [x] ✅ **`GAME-F-20`:** cámara dinámica para cualquier tamaño de mapa, foco centrado, fix tras fullscreen y `demoMap` en `shared` — `ozamora-` `(PR #177, issue #176)`.
- [x] ✅ **`GAME-F-23`:** animación de cuenta atrás `3 → 2 → 1 → GO!` en partida, espectador y demo (EN/ES/IT) — `ozamora-` `(PR #177, issue #169)`.
- [x] ✅ **`GAME-F-25` · `GAME-F-26` · `SPEC-F-04`:** fullscreen con jugadores en 1 columna derecha, botón `Zoom in / Zoom out` unificado y vista neutra de espectador con TopBar/Salir — `ozamora-` `(PR #150, issues #147–#149)`.
- [x] ✅ **`GAME-F-17` · `GAME-F-18` · `GAME-F-21`:** confirmación de abandono Sí/No, mecha de demo unificada con `shared`, fix power-up velocidad en demo y sprites kawaii — `brivera` `(PR #151, issue #133)`.
- [x] ✅ **`INF-17`:** fix de relink del Makefile + limpieza `.env.example` (fuera 42/GitHub/2FA) — `enogueir`, `ozamora-` `(PR #162, issue #161)`.
- [x] ✅ **`INF-18`:** Nginx re-resuelve `backend` y `frontend` tras rebuild (`resolver 127.0.0.11`) — `enogueir` `(PR #160, issue #159)`.
