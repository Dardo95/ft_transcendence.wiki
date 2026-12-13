# Tareas pendientes

> **Sincronizado: 2026-12-13** con `main` (PRs hasta `#239`, README `#179`, `GAME-F-31`, `GAME-F-30b`, `shared/`, comentarios en inglés y limpieza final).
>
> *Estado maestro de todos los bloques:* [[TO-DO]] · *Módulos, riesgos y decisiones:* [[PENDING]].

**Orden de trabajo:** primero se termina **todo el código** (§1). Después, **QA** (§2) sobre el código final, y al final **documentación** (§3). Dentro de cada apartado, lo más importante va primero. Sin responsables fijos: cada uno coge la siguiente tarea libre de su área.

---

## 1. Código ✅ *(cerrado el 09/12)*

- Ya no quedan tareas de código: `FE-17`, `FE-18`, `FE-19` y `CLEAN-02` (reducida) entraron en `#233`; `GAME-F-30` en `#231`; `FE-06` se cerró sin código (el cambio de idioma en caliente se comprueba en `QA-10`).
- Descartadas: `GAME-F-27` (`#197`, la interpolación ya va fluida en la LAN de 42) y `CLEAN-03` (`#205`, riesgo de conflictos antes de QA).
- Git/GitHub: `SHR-08` enlazado en `wiki/HOME.md` e issue `#106` cerrada.

> Si el QA encuentra un bug, se arregla en una rama `fix/...` pequeña y se apunta aquí.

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
- [ ] **`QA-10` · Checklist final** — cada punto de `EVAL.md` con su evidencia (captura o log) y `make allcheck` en verde. Incluye cambiar ES/EN/IT en caliente en todas las vistas (incluidas `/stats` y la partida) y comprobar que el idioma sigue tras F5 (antes `FE-06`).

---

## 3. Documentación *(al terminar todo el código — estilo corto, directo y sin relleno)*

- [x] **`README.md` (`DOC-02`..`DOC-06`, `DB-12`, `INF-01`, `INF-08`, `INF-12`)** — mergeado en `#179` (09/12), con la primera línea en cursiva y todas las secciones del subject.
- [ ] **Repaso final del `README.md` (los 4)** — tras el QA, comprobar que nada contradice la app real (comandos, `.env`, módulos y contribuciones de cada uno).
- [ ] **`DOC-09` · Ensayo de defensa** — guion de 5–8 min + FAQ (OAuth en `localhost`, esquema Prisma limpio, snapshot a 20 Hz, Argon2id + cookie HttpOnly + CSP, `db push`) y quién explica cada módulo.
- [x] **`DOC-07` · Wiki** — `HOME.md` actualizado con el estado real y limpieza de `wiki/old/` y `wiki/oliver/` (13/12).

---

## 4. Solo si sobra tiempo *(extras opcionales — ordenados por criticidad y rapidez)*

1. **`INF-14` (`enogueir`) · Túnel con dominio fijo para OAuth** (M, INFRA) — p. ej. Cloudflare Tunnel en su servidor para usar login de Google desde otros PCs por IP *(en `localhost` ya cumple evaluación)*.

---

## Referencia — Cerrado recientemente

- [x] **Pulido general, `GAME-F-31`, `shared` y unificación de comentarios en inglés (13/12)** — logo del header visible en `< 640px`, arreglo teclado+bomba y tolerancia táctil `0.75` en `GameEngine`, documentación tap/clic en `/rules` y `SidebarLegend` (visible en `< lg`), optimización de miniaturas de mapas del lobby (`4.6 MB → 387 KB`), ERD `README.md`, `GAME-F-31` (deslizamiento gradual `0.48` en `shared/src/physics.ts` + margen de gracia `100 ms` en `PlayerSprite.ts`), centralización en `shared/src/` (`XP_PER_LEVEL`/`MATCH_XP`, `STATS_LIMITS`, `lobbyInviteTtlMs`, `presets.ts`), unificación de comentarios/cabeceras en inglés en todo el monorepo, reorganización puntual de `frontend/src/` (`useLobbyStore`, `imageCrop`, `lib/api`, `bombs/pool`) y limpieza de 2 warnings de ESLint + `.dockerignore`/residuos — `ozamora-`.
- [x] **`GAME-F-30b` + ciclo de caminar + refactor HUD/viewport (`#235`, `4602a88`)** — sombra en suelo en `PlayerSprite` (`createFloorShadow`), animación de caminar y separación de hooks/overlays/sidebar — `brivera`.
- [x] **Commits directos en `main` (10/12)** — avatares en el HUD de fullscreen (`37b57e0`), espaciado de tarjetas en Rules/Stats/About us (`7c7f297`) y fuera el usuario demo `testuser2` del seed (`e674c76`) — `ozamora-`.
- [x] **README (`DOC-02`..`06`, `DB-12`, `INF-01/08/12`)** — todas las secciones del subject, ERD actualizado, versiones exactas, tabla `.env` y nota de HTTPS local — `enogueir`, `ozamora-` (`#179`, `b1eeed9`).
- [x] **`FE-17` · `FE-18` · `FE-19` · `CLEAN-02`** — scroll arriba en enlaces del footer, unfriend en perfil público, perfiles reorganizados con `ProfileStatsSection` común y `ProfilePageUnknown` — `ozamora-` (`#233`, `53eb834`).
- [x] **`GAME-F-30`** — power-ups animados, y-sort de la capa del mundo, texturas de muro en overtime, escalado lineal y nuevo branding de la landing — `brivera` (`#231`, `1a7d924`).
- [x] **`INF-20`** — `data:` en `connect-src` de la CSP para el worker de PixiJS — `enogueir` (`#229`, `abd58ef`).
- [x] **`USER-B-19`** — solo se borra un avatar si lo subió el mismo usuario — `enogueir` (`#227`, `502de81`).
- [x] **`#230` (`feat/fe-lobby-polish`, `ozamora-`, `ec50ec0`)** — `AI-10` (1–3 bots `Static`/`Active` + IA compartida `shared/src/bot-ai.ts`), `STAT-B-03`/`STAT-F-03` (`GET /api/stats/global`, Arena overview + Top 10 Leaderboard en `/stats`, resumen personal + barra W/D/L en `ProfilePagePrivate` y `seed.mjs` con 12 partidas/XP coherente), `GAME-B-29` demo overtime (`INDESTRUCTIBLE` → `WALL`, conservando `wallLayer` bajo `playerLayer` para no tapar name tags de fila 1), fin de demo congelado + Oliver amarillo, `--header-card-bg` bitono + espaciado unificado, paridad de altura 2 columnas en `/game` + leyenda (`Muro`, `Mesa indestructible`, `Caja destructible`, `Bomba`, `Mejoras`, `Controles`) + tira demo equilibrada, y Extra Features de `ProjectPage` alineadas a `SUBJECT.md` (`Reclamable · Menor (1 pt)` en `gameStats` y `themeTokens`).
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
