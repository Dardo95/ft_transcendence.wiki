# Tareas pendientes

> **Sincronizado: 2026-12-08** con `main` @ `cc55803` (PR `#214` mergeada), rama `feat/lobby-redesign` lista para PR e issues (hasta `#211`).
>
> *Estado maestro de todos los bloques:* [[TO-DO]] · *Módulos, riesgos y decisiones:* [[PENDING]].

**Orden de trabajo:** primero se termina **todo el código** (§1). Después, **QA** (§2) sobre el código final, y al final **documentación** (§3). Dentro de cada apartado, lo más importante va primero. Sin responsables fijos: cada uno coge la siguiente tarea libre de su área.

---

## 1. Código

### Backend / Infra

- [ ] **`INF-19` (`#211`, `enogueir`) · Evitar warnings falsos de lint en `make -j allcheck`** (XS, INFRA) — añadir `.NOTPARALLEL: allcheck` en el `Makefile` para que el lint no lea `shared/dist` mientras `build` lo recompila en paralelo (warnings falsos en `game-settings.ts` y `movement-system.ts`).
  *Hecho cuando:* `make -j allcheck` ejecuta las comprobaciones en orden y pasa limpio sin warnings falsos.
- [ ] **`GAME-B-29` *(antes `GAME-B-27`)* · Overtime: `WALL` se superpone a todo (incluido `INDESTRUCTIBLE`)** (XS, BE + FE) — en `backend/src/game/engine/overtime-system.ts` y `frontend/src/features/game/demo/demoOvertime.ts`, sobrescribir también las casillas `INDESTRUCTIBLE` con `WALL` durante la espiral (saltando solo las que ya sean `WALL`); además, en `frontend/src/features/game/pixi/GameScene.ts`, colocar `wallLayer` en la última capa (encima de `indestructibleLayer`, `powerUpLayer`, `bombLayer`, `playerLayer` y `explosionLayer`) para que los muros de cierre tapen cualquier capa. Actualizar specs (`overtime-system.spec.ts`, `demoOvertime.spec.ts`, `GameScene.spec.ts`).
  *Hecho cuando:* al cerrarse el overtime en partida real y demo, el muro cubre también las mesas/pilares indestructibles y se pinta siempre por encima de todas las demás capas.
- [ ] **`GAME-B-25` · Motor puro en `shared` (y consumo desde la demo)** (L, BE + FE) — extraer a `@transcendence/shared` la lógica pura del motor (movimiento con `GAME-B-26`, colisiones, explosiones con cadena y recogida de power-ups) para que tanto el servidor como la demo de `RulesPage` ejecuten exactamente el mismo código.
  *Hecho cuando:* el backend y la demo importan la física/colisiones/explosiones desde `shared/`, el comportamiento es idéntico y todos los tests pasan en verde.

### Frontend

- [ ] **`GAME-F-27` (`#197`, `ozamora-`) · Predicción local y reconciliación de movimiento** (L, FE + RT, depende de `GAME-B-25`) — añadir número de secuencia al input y aplicar predicción local del jugador propio con la lógica de `GAME-B-25` + reconciliación con el snapshot del servidor (hoy solo hay interpolación).
  *Hecho cuando:* el jugador propio responde al instante al teclado sin saltos ni desync con el servidor.
- [ ] **`GAME-F-30` (`#204`, `ozamora-`, `brivera`) · Animación de power-ups y sombra animada de jugadores en partida** (S) — módulo puro de animaciones en `frontend/src/features/game/` (sin alocaciones por frame, con tests Vitest); en `PowerUpLayer.ts`, flote vertical suave (`±2.5px`), sombra elíptica y halo/borde sutil respirando por tipo; en `PlayerSprite.ts`, sombra elíptica animada bajo los pies al moverse/en reposo.
  *Hecho cuando:* los power-ups flotan y respiran suavemente, los jugadores tienen sombra animada en partida y demo, y se mantienen 60 FPS con `make allcheck` en verde.
- [ ] **`CLEAN-02` (`#200`, `ozamora-`) · Reorganizar carpetas de frontend por módulo y limpiar componente sin uso** (S) — mover `useLobbyStore` (+ spec) a `features/lobby/store/`, separar componentes de perfil a `features/profile/components/` corrigiendo `ProfilePageUnkown.tsx` → `ProfilePageUnknown.tsx`, y eliminar `InviteFriendToLobbyForm.tsx` sin uso (y claves huérfanas validadas por `locales.spec.ts`).
  *Hecho cuando:* todos los imports están actualizados, `make allcheck` pasa en verde y cada módulo tiene su carpeta clara en `frontend/src/features/`.
- [ ] **`CLEAN-03` (`#205`, `ozamora-`) · Reorganizar la capa React de `features/game`** (S) — dividir la capa React de `frontend/src/features/game/` por responsabilidad (`components/`, `overlays/`, `sidebar/` y `hud/`) sin tocar las carpetas de PixiJS ni de la demo.
  *Hecho cuando:* `features/game/` queda separado limpiamente por responsabilidad y `make allcheck` pasa en verde.
- [ ] **`STAT-F-01` (`#209`, `enogueir`) · `StatsPage` real y reactivación de `/stats`** (M, feature extra no reclamada; solo FE, backend listo en `#208`) — reactivar la ruta `/stats` en `App.tsx` y el enlace en `SideDrawer.tsx` (comentados en `FE-11`); construir `StatsPage.tsx` reutilizando/creando tokens en `layoutStyles.ts` + `index.css` consumiendo `/api/users/me/stats` (partidas, victorias, derrotas, empates, kills, winrate, XP — **sin mostrar `score`**, que siempre vale `0`) y `/api/users/me/matches` (historial paginado con modo, mapa, fechas, resultado, posición, kills y rivales), con estados de carga, sin partidas y error; traducciones EN/ES/IT y tests de la página. *(Opcional a criterio del implementador: mostrar stats en perfil público con `/api/users/:username/stats` y/o eliminar `MatchPlayer.score`.)*
  *Hecho cuando:* `/stats` está accesible desde `SideDrawer`, muestra totales reales e historial paginado sin `score`, en EN/ES/IT, y pasan los tests + `make allcheck`.
- [ ] **`USER-F-11` (`#210`, `enogueir`) · Presencia en vivo (`friend:status`) en perfiles y lista de amigos** (XS–S, FE) — suscribir el perfil público (`ProfilePagePublic`) y la lista de amigos del perfil privado (`ProfilePagePrivate`) al evento `friend:status` del socket `/chat` (hoy solo el Lobby lo escucha) para que el indicador `online`/`offline`/`in_game` se actualice solo sin recargar.
  *Hecho cuando:* al conectar, desconectar o entrar en partida un amigo en otro navegador, su estado cambia al instante en el perfil público y en la lista de amigos del perfil privado sin F5.
- [ ] **`FE-06` · Pasada final de i18n (última tarea de código)** (M) — cuando todo lo anterior esté mergeado (incluyendo `STAT-F-01` y vistas finales): buscar textos fijos fuera de `locales/` y verificar cambio de idioma en caliente en todas las vistas. *(Limpieza de 54 claves sin uso, `brand.ts` y `locales.spec.ts` ✅ en `#207`; `FE-14` `#206` sin anglicismos ES/IT ✅ en `#213`; issue `#30` cerrada.)*
  *Hecho cuando:* cambiar de idioma en caliente traduce todas las vistas, incluida la partida, y la preferencia sigue tras F5.

### Git y GitHub

- *(Sin tareas abiertas; `SHR-08` enlazado en `wiki/HOME.md` y `#106` cerrada.)*

---

## 2. QA *(cuando el código esté cerrado)*

### Local, sobre `make` (Nginx + CSP), nunca solo `make dev`

- [ ] **`INF-05` + `QA-07` · HTTPS, WSS y seguridad** — `curl -k https://localhost:8443/api/health` → 200; WSS en DevTools; `429` en JSON al pasar el rate limit de `POST /api/auth/login` y `/register`; cabeceras (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, CSP sin bloqueos); cookies `HttpOnly`/`SameSite=Lax`/`Secure`; inputs vacíos, inválidos, XSS y SQLi; cero secretos en el repo.
- [ ] **`QA-04` · Consola de Chrome limpia** — 0 errores y 0 warnings en login, lobby, partida, espectador y Rules (carga de assets en `GameScene.ts`/`textures.ts`, Pixi en StrictMode, avatar, sockets).
- [ ] **`INF-06` + `INF-09` · Higiene del repo** — `grep` confirma un solo nombre `postgres` para la BD; `git status` limpio tras `make` (`.env`, `certs/`, `node_modules/`, logs, `dist/`, `.make/` ignorados).
- [ ] **`LOBBY-B-07` · `RT-08` · `RT-F-02` · Lobby y reconexión con 2 cuentas** — invitación directa y unión en un clic; F5 en el lobby mantiene grupo y matchmaking; reconexión con backoff tras cortar la red. *(Desconexión en sala `LOBBY-B-05` ya cubierta en `#181`.)*
- [ ] **`QA-06` · Reconexión en partida** — cortar la red o reiniciar `backend` en mitad de una partida y volver dentro de la gracia de 30 s con el tablero completo.

### Sesión en 42 (los 4, ≥2 PCs)

- [ ] **`INF-16` + `QA-13` · Clon limpio y OAuth** — `git clone` en carpeta vacía → `.env` propio sin `changeme` → `make` (el 2.º `make` → `Nothing to be done`) → login con Google por `https://localhost:8443` en el PC servidor → desde otro PC por IP, el botón de Google no rompe la app.
- [ ] **`QA-05` · Partida de 3–4 jugadores en ≥2 PCs** — chat global, invitación y partida completa hasta ganador o muerte súbita, sin desync. Anotar fecha, PCs y fallos.
- [ ] **`QA-11` · Espectador** — entrar desde la lista de amigos a una partida en curso: tablero completo, `GameTopBar`, zoom, fullscreen, sin input y salida limpia.
- [ ] **`QA-08` + `GAME-F-09` · Rendimiento** — FPS con `?debug=1` durante `QA-05` (objetivo 60 con 4 jugadores) y anotarlos.
- [ ] **`QA-10` · Checklist final** — cada punto de `EVAL.md` con su evidencia (captura o log) y `make allcheck` en verde.

---

## 3. Documentación *(al final)*

- [ ] **`README.md` (`DOC-02`..`DOC-06`, `#178`, PR `#179` abierta por `enogueir`)** — en inglés, primera línea exacta en cursiva: `*This project has been created as part of the 42 curriculum by brivera, raperez-, enogueir, ozamora-.*`, con las secciones obligatorias de `SUBJECT.md` Cap. VI:
  - `DOC-02`: Description, Instructions (prerrequisitos, `.env`, `make`, `make dev`), Resources y uso de IA.
  - `DOC-03`: Team Information (PO `brivera`, PM `ozamora-`, Tech Lead `enogueir`, Full Stack `raperez-`) y Project Management (metodología, convenciones, GitHub Issues/Projects, Discord/WhatsApp).
  - `DOC-04`: Technical Stack justificado, Database Schema y Features List con responsables.
  - `DOC-05`: Modules — 7 Major (14) + 5 Minor (5) = 19, con justificación honesta (snapshot completo a 20 Hz, chat global en memoria solo en sala, `prisma db push`, rate limit y cabeceras en Nginx, OAuth en `localhost`, `"1 vs Bot"` solo como *Feature*).
  - `DOC-06`: Individual Contributions (un párrafo concreto por persona; **lo escribe cada uno**).
- [ ] **Piezas técnicas para el README** — `DB-12` (ERD en Mermaid desde `backend/prisma/schema.prisma`, **ya desbloqueada tras `#208`**), `INF-01` (versiones de Node, pnpm y Docker), `INF-08` (tabla variable → servicio → obligatoria) e `INF-12` (HTTPS en local con certificados autofirmados).
- [ ] **`DOC-09` · Ensayo de defensa** — guion de 5–8 min + FAQ (OAuth en `localhost`, esquema Prisma limpio, snapshot a 20 Hz, Argon2id + cookie HttpOnly + CSP, `db push`) y quién explica cada módulo.
- [ ] **`DOC-07` · Wiki** — `HOME.md` con el estado real y enlaces.

---

## 4. Solo si sobra tiempo *(extras y colchones opcionales — ordenados por impacto/esfuerzo)*

### A. Extras rápidos del Subject *(posible colchón +1 pt Minor si se deciden reclamar)*

1. **`QA-14` · Compatibilidad con navegadores adicionales (Subject §IV.2)** (XS–S, QA/FE/DOC) — validar flujo completo y PixiJS/WebSockets en al menos 2 navegadores extra (Firefox y Edge/Safari), corregir cualquier ajuste menor y documentar resultados en `README.md`.
2. **`STAT-B-03` + `STAT-F-03` · Leaderboard y cierre de Estadísticas (Subject §IV.3)** (S+S, BE+FE, tras `STAT-F-01` `#209`) — `GET /api/leaderboard` y tabla de ranking en `StatsPage` con tu fila resaltada.
3. **`GDPR-01` · Exportación de datos y borrado de cuenta (Subject §IV.8)** (S–M, BE+FE) — `GET /api/users/me/export` (descarga JSON de perfil, amigos e historial) + `DELETE /api/users/me` con modal de confirmación en perfil.

### B. Pulido UI y features extra *(0 puntos)*

4. **`FE-16` · Pulido compacto de `AboutUsPage` sin scroll** (XS, FE) — ajustar `margin`/`padding` de la cabecera y tarjetas y añadir 1 línea extra de contribuciones recientes por integrante en EN/ES/IT manteniendo la vista sin scroll en 1080p.
5. **`FE-15` · Sistema de color global Naranja + Cian (`--primary` / `--secondary` / `--tertiary`)** (M, FE) — renombrar tokens en `index.css`/`layoutStyles.ts`/`shadcn` (`--primary` naranja Juego/Marca, `--secondary` cian Social/Comunidad sustituyendo `--info`, `--tertiary` Zinc 800 antiguo `--secondary`) y extender Cian a Perfil social, Toasts sociales, Espectador, `AboutUsPage`, `ProjectPage` y `StatsPage` (especificación en [[FRONTEND_STYLE]]).
6. **`AI-10` · Modo Práctica configurable (1–3 bots + Estáticos/Activos)** (M, BE+FE+DOC) — elegir entre `1` y `3` bots y alternar entre estáticos o activos (piloto básico tipo `demoPilot` en servidor), actualizando todas las referencias `"1 vs Bot"` en EN/ES/IT y wiki.
7. **`GAME-F-32` · Extras rápidos de UX/Juego** (S, FE+BE) — sonido Web Audio API + toggle silencio en `GameTopBar`, contador de espectadores en directo (`N viendo`) y botón "Revancha" en `EndScreenOverlay` para Privada/Práctica.
8. **`GAME-F-31`** (FE/BE, S) — pulido de fluidez de movimiento/esquinas y dirección del sprite *(re-evaluar tras la animación de caminar y `GAME-F-27` en red real)*.
9. **`INF-14`** (INFRA, M) — túnel con dominio fijo (p. ej. Cloudflare Tunnel) para usar OAuth de Google desde otros PCs por IP *(en `localhost` ya cumple evaluación)*.
10. **`INF-16` (opcional)** (INFRA, XS) — que `make` autogenere `POSTGRES_PASSWORD` como `JWT_SECRET` *(menos recomendable por riesgo de desincronizar volúmenes locales)*.

---

## Referencia — Cerrado recientemente

- [x] **`feat/lobby-redesign` (9 commits atómicos, lista para PR)** — 6 `GameSettings` completos con 4 presets + Reset, split 2 columnas Juego (naranja) / Social (cian), selector de color e invitaciones rápidas en `LobbyGroupCard`, nomenclatura de grupo unificada, `LobbyNotificationBoard` fijo con auto-despliegue, paneles colapsables con presets `[Compacto | Equilibrado | Expandido]` y columnas niveladas, `LobbyTopBanner` con toggle fijo y blurs bitono/opuestos, `lobby:setConfig` en vivo desde el host y calavera en derrota con `"El ganador es {name}"` — `ozamora-`.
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
