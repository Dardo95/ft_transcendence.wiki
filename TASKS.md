# Tareas pendientes

> **Sincronizado: 2026-12-08 (cierre de sesión)** con `main` (PRs `#214`, `#215`, `#217`, `#219`, `#220` `GAME-B-25`, `#224` `STAT-F-01`, `#225` `LOBBY-F-06`, `#230` `feat/fe-lobby-polish` cerradas).
>
> *Estado maestro de todos los bloques:* [[TO-DO]] · *Módulos, riesgos y decisiones:* [[PENDING]].

**Orden de trabajo:** primero se termina **todo el código** (§1). Después, **QA** (§2) sobre el código final, y al final **documentación** (§3). Dentro de cada apartado, lo más importante va primero. Sin responsables fijos: cada uno coge la siguiente tarea libre de su área.

---

## 1. Código

### Backend / Infra

- *(Sin tareas de código abiertas: `GAME-B-25` ✅ en `#220`; `GAME-B-29` BE ✅ `#217` + resto FE demo en PR `#230`.)*

### Frontend

- [ ] **`GAME-F-27` (`#197`, `ozamora-`) · Predicción local y reconciliación de movimiento** (L, FE + RT, **ya desbloqueada tras `#220`**) — añadir número de secuencia al input y aplicar predicción local del jugador propio con `shared/src/physics.ts` + reconciliación con el snapshot del servidor (hoy solo hay interpolación).
  *Hecho cuando:* el jugador propio responde al instante al teclado sin saltos ni desync con el servidor.
- [ ] **`GAME-F-30` (`#204`, `ozamora-`, `brivera`) · Animación de power-ups y sombra animada de jugadores en partida** (S) — módulo puro de animaciones en `frontend/src/features/game/` (sin alocaciones por frame, con tests Vitest); en `PowerUpLayer.ts`, flote vertical suave (`±2.5px`), sombra elíptica y halo/borde sutil respirando por tipo; en `PlayerSprite.ts`, sombra elíptica animada bajo los pies al moverse/en reposo.
  *Hecho cuando:* los power-ups flotan y respiran suavemente, los jugadores tienen sombra animada en partida y demo, y se mantienen 60 FPS con `make allcheck` en verde.
- [ ] **`CLEAN-02` (`#200`, `ozamora-`) · Reorganizar carpetas de frontend por módulo y limpiar componente sin uso** (S) — mover `useLobbyStore` (+ spec) a `features/lobby/store/`, separar componentes de perfil a `features/profile/components/` corrigiendo `ProfilePageUnkown.tsx` → `ProfilePageUnknown.tsx` *(conservando `<PlayerStatsSummary />` de `#224`)*, y eliminar `InviteFriendToLobbyForm.tsx` sin uso (y claves huérfanas validadas por `locales.spec.ts`).
  *Hecho cuando:* todos los imports están actualizados, `make allcheck` pasa en verde y cada módulo tiene su carpeta clara en `frontend/src/features/`.
- [ ] **`CLEAN-03` (`#205`, `ozamora-`) · Reorganizar la capa React de `features/game`** (S) — dividir la capa React de `frontend/src/features/game/` por responsabilidad (`components/`, `overlays/`, `sidebar/` y `hud/`) sin tocar las carpetas de PixiJS ni de la demo.
  *Hecho cuando:* `features/game/` queda separado limpiamente por responsabilidad y `make allcheck` pasa en verde.
- [ ] **`FE-17` (`ozamora-`) · Scroll arriba al pulsar enlaces del footer (`FooterPublic` y `Footer`)** (XS) — al hacer clic en cualquier `<Link>` del footer (público o privado), ejecutar `window.scrollTo({ top: 0, behavior: 'auto' })` incluso si ya estás en esa misma ruta.
  *Hecho cuando:* al navegar desde el footer (estando o no loggeado), la página aparece siempre arriba del todo.
- [ ] **`FE-18` (`ozamora-`) · Unfriend + rediseño simétrico de `ProfilePagePublic` / `ProfilePagePrivate` (`ProfileStatsSection`)** (S) — en `ProfilePagePublic`, badge `Amigos` en Card 1 + botón `Eliminar amigo` con `ConfirmDialog` (`removeFriend`); mover `"Registered on"` a Card 1 junto a `#id` en **ambos** perfiles; y unificar Card 2 en los dos con `LevelProgress` + `border-t` + `ProfileStatsSection` (`Statistics` + botón `View full stats` a `/stats` + `PlayerStatsSummary`).
  *Hecho cuando:* se puede hacer unfriend desde `/profile/:username`, ambos perfiles muestran `"Registered on"` en Card 1 y comparten exactamente la misma Card 2.
- [ ] **`FE-19` (`ozamora-`) · Experimento visual de colocación en Card 1 (`ProfilePagePublic`)** (XS, tras `FE-18`) — Avatar a la izquierda + bloque de info arriba en escritorio (`lg:`, centrado en móvil y *split-view* igual que `ProfilePagePrivate`) + barra inferior (`border-t pt-4`) con Estado/`Amigos` a la izquierda y botones de acción en fila horizontal a la derecha.
  *Hecho cuando:* la cabecera de `ProfilePagePublic` queda equilibrada, compacta en altura y coherente en móvil/*split-view*.
- [ ] **`FE-06` · Pasada final de i18n (última tarea de código)** (M) — cuando todo lo anterior esté mergeado: buscar textos fijos fuera de `locales/` y verificar cambio de idioma en caliente en todas las vistas (incluido `/stats`). *(Limpieza de 54 claves sin uso, `brand.ts` y `locales.spec.ts` ✅ en `#207`; `FE-14` `#206` sin anglicismos ES/IT ✅ en `#213`; issue `#30` cerrada.)*
  *Hecho cuando:* cambiar de idioma en caliente traduce todas las vistas, incluida la partida, y la preferencia sigue tras F5.

### Git y GitHub

- *(Sin tareas abiertas; `SHR-08` enlazado en `wiki/HOME.md` y `#106` cerrada.)*

---

## 2. QA *(guía paso a paso con comandos en [[QA_CHECKLIST]])*

### Local, sobre `make` (Nginx + CSP), nunca solo `make dev`

- [ ] **`INF-05` + `QA-07` (`enogueir`) · HTTPS, WSS y seguridad** — `curl -k https://localhost:8443/api/health` → 200; WSS en DevTools; `429` en JSON al pasar el rate limit de `POST /api/auth/login` y `/register`; cabeceras (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, CSP sin bloqueos); cookies `HttpOnly`/`SameSite=Lax`/`Secure`; inputs vacíos, inválidos, XSS y SQLi; cero secretos en el repo.
- [ ] **`INF-06` + `INF-09` (`enogueir`) · Higiene del repo** — `grep` confirma un solo nombre `postgres` para la BD; `git status` limpio tras `make` (`.env`, `certs/`, `node_modules/`, logs, `dist/`, `.make/` ignorados) y 2.º `make` sin relink.
- [ ] **`QA-04` (`enogueir` auth/perfil/públicas · `raperez-` lobby/juego/espectador) · Consola de Chrome limpia** — 0 errores y 0 warnings en login, lobby, partida, espectador y Rules (carga de assets en `GameScene.ts`/`textures.ts`, Pixi en StrictMode, avatar, sockets).
- [ ] **`QA-14` (`enogueir`, bonus Subject §IV.2) · Navegadores extra** — validar flujo completo (login, lobby, demo PixiJS y práctica) en Firefox y/o Edge y anotar resultados.
- [ ] **`LOBBY-B-07` · `RT-08` · `RT-F-02` (`raperez-`) · Lobby y reconexión con 2 cuentas** — invitación directa y unión en un clic; F5 en el lobby mantiene grupo y matchmaking; reconexión con backoff tras cortar la red. *(Desconexión en sala `LOBBY-B-05` ya cubierta en `#181`.)*
- [ ] **`QA-06` (`raperez-`) · Reconexión en partida** — cortar la red o reiniciar `backend` en mitad de una partida y volver dentro de la gracia de 30 s con el tablero completo.
- [ ] **`QA-11` (`raperez-`) · Espectador** — entrar desde la lista de amigos a una partida en curso: tablero completo, `GameTopBar`, zoom, fullscreen, sin input y salida limpia.
- [ ] **`QA-08` + `GAME-F-09` (`raperez-`, `brivera`) · Rendimiento** — FPS con `?debug=1` con 4 personajes (objetivo ~60 FPS estables) y anotarlos.

### Sesión en 42 (los 4, ≥2 PCs)

- [ ] **`INF-16` + `QA-13` · Clon limpio y OAuth** — `git clone` en carpeta vacía → `.env` propio sin `changeme` → `make` (el 2.º `make` → `Nothing to be done`) → login con Google por `https://localhost:8443` en el PC servidor → desde otro PC por IP, el botón de Google no rompe la app.
- [ ] **`QA-05` · Partida de 3–4 jugadores en ≥2 PCs** — chat global, invitación y partida completa hasta ganador o muerte súbita, sin desync. Anotar fecha, PCs y fallos.
- [ ] **`QA-10` · Checklist final** — cada punto de `EVAL.md` con su evidencia (captura o log) y `make allcheck` en verde.

---

## 3. Documentación *(al terminar todo el código — estilo corto, directo y sin relleno)*

- [ ] **`README.md` (PR `#179` `docs/doc-02-readme`, 1 commit por task)** — en inglés, primera línea exacta en cursiva: `*This project has been created as part of the 42 curriculum by brivera, raperez-, enogueir, ozamora-.*`, actualizando el borrador existente de `enogueir` tras mergear `main` (sin mentiras aunque se resuma):
  1. **`INF-01` + `INF-08` + `INF-12`**: versiones exactas (Node, pnpm, Docker/Compose), tabla `.env` desde `.env.example` (sin `JWT_EXPIRES_IN`) y nota breve de HTTPS/WSS local con certificados autofirmados.
  2. **`DOC-02`**: `Description` (qué es el juego + objetivo), `Key features` (*bullet list* rápida de 4–6 líneas para presentar la app — **no** tabla con responsables como `DOC-04`), comandos reales de `Makefile` (`make`, `make dev`, `make seed`, `make allcheck`, `make fclean`), `Resources` y `Use of AI` concreto.
  3. **`DOC-03`**: `Team Information` (solo tabla corta de 4 filas con rol oficial `PO`/`PM`/`Tech Lead`/`Developer` y área general desde `AboutUsPage.tsx` — **sin** párrafos de features como `DOC-06`) + `Project Management` (metodología, PRs/Issues/`wiki/`, **Slack y WhatsApp**).
  4. **`DB-12`**: ERD en Mermaid regenerado desde `backend/prisma/schema.prisma` actual (tras `#208` y `#224`) + resumen breve de tablas.
  5. **`DOC-04`**: `Technical Stack` en tabla resumida con justificación técnica breve (desde `SET-UP.md`) + `Features List` funcional (*qué hace el usuario en la app + quién la implementó*, reutilizando/resumiendo `en/project.ts` — **no** puntos ni reglas de evaluación como `DOC-05`).
  6. **`DOC-05`**: `Modules` — solo desglose de evaluación (**7 Major = 14 + 5 Minor = 5 = 19 pts**) reutilizando/resumiendo `en/project.ts`, con justificación técnica honesta (snapshot 20 Hz, chat global en memoria, `prisma db push`, rate limit/cabeceras en Nginx, OAuth en `localhost`, Práctica `1–3 bots` marcada como *Feature* y **no** módulo *AI Opponent*).
  7. **`DOC-06`**: `Individual Contributions` (1 párrafo concreto por persona con features/módulos implementados y reto técnico superado, condensado de `AboutUsPage.tsx` para defenderlo en `EVAL.md` — **no** tabla de roles como `DOC-03`).
- [ ] **`DOC-09` · Ensayo de defensa** — guion de 5–8 min + FAQ (OAuth en `localhost`, esquema Prisma limpio, snapshot a 20 Hz, Argon2id + cookie HttpOnly + CSP, `db push`) y quién explica cada módulo.
- [ ] **`DOC-07` · Wiki** — `HOME.md` con el estado real y enlaces.

---

## 4. Solo si sobra tiempo *(extras opcionales — ordenados por criticidad y rapidez)*

1. **`GAME-F-31` · Fluidez de movimiento/esquinas y dirección del sprite** (S, FE/BE — **prioridad alta**) — importante a velocidades altas para evitar enganches al girar: margen de gracia (~100 ms) antes de volver a *idle* en `PlayerSprite.ts`, conservar fase de ciclo y deslizamiento gradual en esquinas en `movement-system.ts` *(re-evaluar junto a `GAME-F-27` en red real)*.
2. **`INF-14` (`enogueir`) · Túnel con dominio fijo para OAuth** (M, INFRA) — p. ej. Cloudflare Tunnel en su servidor para usar login de Google desde otros PCs por IP *(en `localhost` ya cumple evaluación)*.
3. **`GAME-F-32` · Extras rápidos de UX/Juego** (S, FE+BE — **prioridad baja**) — sonido Web Audio API + toggle silencio en `GameTopBar`, contador de espectadores en directo (`N viendo`) y botón "Revancha" en `EndScreenOverlay` para Privada/Práctica.

---

## Referencia — Cerrado recientemente

- [x] **PR `#230` (`feat/fe-lobby-polish`, `ozamora-`)** — `AI-10` (1–3 bots `Static`/`Active` + IA compartida `shared/src/bot-ai.ts`), `STAT-B-03`/`STAT-F-03` (`GET /api/stats/global`, Arena overview + Top 10 Leaderboard en `/stats`, resumen personal + barra W/D/L en `ProfilePagePrivate` y `seed.mjs` con 12 partidas/XP coherente), `GAME-B-29` demo overtime (`INDESTRUCTIBLE` → `WALL`, conservando `wallLayer` bajo `playerLayer` para no tapar name tags de fila 1), fin de demo congelado + Oliver amarillo, `--header-card-bg` bitono + espaciado unificado, paridad de altura 2 columnas en `/game` + leyenda (`Muro`, `Mesa indestructible`, `Caja destructible`, `Bomba`, `Mejoras`, `Controles`) + tira demo equilibrada, y Extra Features de `ProjectPage` alineadas a `SUBJECT.md` (`Reclamable · Menor (1 pt)` en `gameStats` y `themeTokens`).
- [x] **`LOBBY-F-06` (`#223`)** — corrige `SOCKET OFFLINE` en `/lobby` leyendo `gameSocket.connected` con `useSyncExternalStore` + 2 tests de regresión — `brivera` (`#225`).
- [x] **`STAT-F-01` (`#209`)** — `/stats` reactivada con resumen, historial paginado, stats en perfil público, `MAP_NAMES` compartido y eliminación de `MatchPlayer.score` (⚠️ `make clean-db && make && make seed`) — `brivera` (`#224`).
- [x] **`GAME-B-25`** — motor puro de física, colisiones, explosiones con cadena y power-ups movido a `shared/src/physics.ts` y compartido por backend y demo + `shared-physics.spec.ts` — `raperez-` (`#220`, `f23ea9f`).
- [x] **`INF-19` (`#211`) · `USER-F-11` (`#210`)** — `.NOTPARALLEL: allcheck` en `Makefile` (0 warnings falsos en paralelo), listeners de `useFriendsStore` subidos a `AuthenticatedSessionBridge` (`App.tsx`) con actualización optimista en `friend:status`, presencia en vivo `online`/`in_game`/`offline` en `ProfilePagePublic` (`UI.badge.statusInGame`), `onSpectate` en `ProfilePagePrivate` y spec mínima (`ProfilePagePublic.spec.tsx`) — `ozamora-` (`#219`, `801ab29`).
- [x] **`GAME-B-29` (backend)** — `overtime-system.ts` sobrescribe también `INDESTRUCTIBLE` con `WALL` — `raperez-` (`#217`, `8239a41`).
- [x] **`feat/lobby-redesign` (`FE-15` · `FE-16` + foco blanco)** — 6 `GameSettings` completos con 4 presets + Reset, split 2 columnas Juego (naranja) / Social (cian), selector de color e invitaciones rápidas en `LobbyGroupCard`, nomenclatura de grupo unificada, `LobbyNotificationBoard` fijo con auto-despliegue y contador cian, paneles colapsables con presets `[Compacto | Equilibrado | Expandido]`, `LobbyTopBanner` con toggle fijo y blurs bitono/opuestos, `lobby:setConfig` en vivo, calavera en derrota, sistema global `--primary` naranja / `--secondary` cian / `--tertiary` acero + `--ring` blanco de teclado y `AboutUsPage` compacto sin scroll en 1080p — `ozamora-` (`#215`, `e910f97`).
- [x] **`SHR-08`** — enlace al tablero de GitHub Projects ([ft_bomberman](https://github.com/users/Dardo95/projects/1)) añadido en `wiki/HOME.md` — `ozamora-`.

- [x] **`FE-07` (`#120`) · `QA-09` (`#121`) · `NOTIF-F-01` + persistencia de sockets y pulido UX** — teclado/ARIA en `SideDrawer`/`Header`/`LanguageSwitcher`, toasts globales `sonner` abajo a la derecha (`15 s` en `shared/src/timings.ts`), `AuthenticatedSessionBridge` en `App.tsx` + `presenceDisconnectGraceMs` a `3 s`, orden de amigos online-first, `useAutoDismiss` (`5 s`), fix de scroll en `GlobalChat` y `/about-us` compacto — `ozamora-` (`#214`, `cc55803`).
- [x] **`GAME-F-11` (`#196`) · `FE-05` (`#195`) · `FE-08` (`#194`) · `FE-14` (`#206`) + pulido UI/i18n** — `ReconnectingOverlay`, estados de carga/error, responsive completo + `MapSelector` compacto, pills/modales (`ConfirmDialog`/`SessionReplacedDialog`)/7 overlays unificados, `hudStyles` absorbido en `UI.hud` y `layoutStyles` aplanado, `ProjectPage` responsive + 8 Extra Features + `Custom Dark Theme`, y ES/IT sin anglicismos — `ozamora-` (`#213`, `de94557`).
- [x] **`[GAME-assets]` (`GAME-F-21`)** — texturas de bordes de muro, dos nuevos estilos de decoración de mesas, actualización de tiles/power-ups/bomba y `GameScene.spec.ts` en `happy-dom` — `brivera` (`#212`, `1d0394c`).

- [x] **`DB-14` (`#187`) · `GAME-B-27` (`#198`) · `GAME-B-28` (`#202`)** — limpieza de campos heredados en Prisma (`MatchPlayer.isWinner`, `GameMode`, `User.isOnline`, `MatchStatus`/`status`/`maxPlayers`), persistencia de partidas terminadas con XP (`MatchRecorderService`) y conteo de kills por jugador (`MatchPlayer.kills`) — `enogueir` (`#208`, `4bd73e8`). ⚠️ Ejecutar `make clean-db && make` tras el pull.
- [x] **`FE-04` (`#189`) · `CLEAN-01` (`#190`) · `FE-13` (`#191`) · `GAME-F-28` (`#192`) · `GAME-F-29` (`#193`) + limpieza i18n (`Refs #30`)** — error boundary global, limpieza de restos 2FA/`createLobby`/`.make/*`, logo en una sola línea, pantalla final unificada (partida, demo y espectador), demo pausada en `RulesPage` con botón "Empezar demo", `brand.ts` y `locales.spec.ts` — `ozamora-` (`#207`, `11c2526`).
- [x] **`SHR-09` (`#201`)** — constantes de tiempos y límites centralizadas en `shared/src/timings.ts` y `shared/src/limits.ts` — `raperez-` (`#203`, `72752cc`).
- [x] **`GAME-B-26` (`#188`)** — corrección de movimiento (corner sliding y prioridades de entrada) — `raperez-` (`#199`, `1c2cead`).
- [x] **`feat/frontend-ui`** — rediseño de `LobbyStatusCard` y `GameModeSelector`, selector de color de personaje sincronizado, botón "Empezar ya" en matchmaking público, refactor `GameSidebar` (`GsbPlayers`/`GsbStats`/`GsbLegend`), fondo mosaico y power-ups en leyenda/Rules — `ozamora-` (`#186`, `88f6922`).
- [x] **`AUTH-B-18` (`#183`) · `USER-B-18` (`#184`)** — JWT y cookie 24 h fijos desde una sola constante (fuera `JWT_EXPIRES_IN`) y límite `USERNAME_MAX_LENGTH` en `UpdateProfileDto` — `enogueir` (`#185`, `4b083a5`).

- [x] **`LOBBY-B-05`** — desconexión en sala libera slot y estado para el resto, con tests e2e (`chat.gateway.e2e-spec.ts`) — `raperez-` (`#181`, `4587ad8`).
- [x] **`LOBBY-F-05` + `feat/f-game-assets`** — miniaturas por mapa (`map1/2/3_lobby.png`), sprites direccionales, explosiones direccionales, decoración de mesas y `ui_logo_line.svg` — `brivera` (`#182`, `f99e236`).
- [x] **`SHR-10` · `GAME-F-19`** — cerradas con el alcance actual (decisión del 04/12).
- [x] **`GAME-B-21..24` · `GAME-F-20/22/23/24`** — velocidad por niveles, mapas de cualquier tamaño (Classic `13×11`, Maze `17×13`, Four Sections `25×17`), terrenos unificados, cámara dinámica y cuenta atrás `3-2-1-GO!` — `ozamora-` (`#177`, `3109c58`).
- [x] **`GAME-F-25` · `GAME-F-26` · `SPEC-F-04`** — fullscreen en columna, zoom unificado y vista neutra de espectador — `ozamora-` (`#150`).
- [x] **`GAME-F-17` · `GAME-F-18` · `GAME-F-21`** — confirmar abandono, mecha unificada y sprites kawaii — `brivera` (`#151`).
- [x] **`INF-17` · `INF-18`** — relink del Makefile y Nginx re-resuelve tras rebuild — `enogueir`, `ozamora-` (`#162`, `#160`).
