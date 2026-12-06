# Tareas pendientes

> **Sincronizado: 2026-12-06** con `main` @ `7c80ecb`, PRs mergeados (hasta `#182`) e issues (hasta `#176`).
>
> *Estado maestro de todos los bloques:* [[TO-DO]] · *Módulos, riesgos y decisiones:* [[PENDING]].

**Orden de trabajo:** primero se termina **todo el código** (§1). Después, **QA** (§2) sobre el código final, y al final **documentación** (§3). Dentro de cada apartado, lo más importante va primero. Sin responsables fijos: cada uno coge la siguiente tarea libre de su área.

---

## 1. Código

### Backend

- [ ] **`AUTH-B-18` · JWT y cookie de 24 h fijas** (XS) — decidido el 04/12 (opción b). Quitar `JWT_EXPIRES_IN` de `backend/src/auth/auth.module.ts:25` y de `.env.example:11`; sacar la duración de una sola constante que usen `signOptions.expiresIn` y el `maxAge` de `backend/src/auth/auth-cookie.ts:12`.
  *Hecho cuando:* `grep -r JWT_EXPIRES_IN` no encuentra nada y JWT y cookie caducan a las 24 h desde la misma constante.
- [ ] **`USER-B-18` · Longitud máxima del username en el perfil** (XS) — en `backend/src/users/dto/update-profile.dto.ts:6`, cambiar `@MaxLength(64)` por `@MaxLength(USERNAME_MAX_LENGTH)` (20, de `@transcendence/shared`).
  *Hecho cuando:* `PATCH /api/users/me` con un username de 21+ caracteres → 400.
- [ ] **`DB-14` · Limpiar la base de datos de todo lo que no se va a usar** (S–M) — revisar `backend/prisma/schema.prisma`, `backend/prisma/seed.mjs` y el código asociado. Empezar eliminando lo claramente sin uso (`Match`, `MatchPlayer`, enums `MatchStatus`, `GameMode`, `MatchPlayerResult`, y `StatsModule`/`StatsPage` muertos si no se mantienen); dejar a criterio de quien la implemente qué hacer con los casos límite (`User.xp` / `LevelProgress` en perfiles y `User.isOnline` en Prisma frente a presencia en memoria). ⚠️ Tras borrar tablas o columnas, avisar al equipo para ejecutar `make clean-db && make` (o `make fclean && make`). *(Desbloquea `DB-12`.)*
  *Hecho cuando:* el schema y el seed no contienen tablas ni campos muertos sin uso real, `make clean-db && make` levanta limpio y `make allcheck` pasa en verde.
- [ ] **`GAME-B-26` · Corrección de movimiento en esquinas (corner sliding)** (S) — ampliar y mejorar la corrección de esquinas en `backend/src/game/engine/movement-system.ts` (hoy `MAX_CORNER_CORRECTION` es solo `4/64` px hacia el centro de la casilla) para que los personajes no se queden atorados al doblar esquinas junto a pilares, cajas o bombas, con tests en `movement-system.spec.ts`. *(Si se completa `GAME-B-25`, la demo la hereda automáticamente desde `@transcendence/shared`.)*
  *Hecho cuando:* rozar la esquina de un pilar, caja o bomba desliza suavemente al jugador al pasillo sin bloquearse ni atravesar muros, y los specs pasan en verde.
- [ ] **`GAME-B-27` · Overtime: `WALL` se superpone a todo (incluido `INDESTRUCTIBLE`)** (XS, BE + FE) — en `backend/src/game/engine/overtime-system.ts` y `frontend/src/features/game/demo/demoOvertime.ts`, sobrescribir también las casillas `INDESTRUCTIBLE` con `WALL` durante la espiral (saltando solo las que ya sean `WALL`); además, en `frontend/src/features/game/pixi/GameScene.ts`, colocar `wallLayer` en la última capa (encima de `indestructibleLayer`, `powerUpLayer`, `bombLayer`, `playerLayer` y `explosionLayer`) para que los muros de cierre tapen cualquier capa. Actualizar specs (`overtime-system.spec.ts`, `demoOvertime.spec.ts`, `GameScene.spec.ts`).
  *Hecho cuando:* al cerrarse el overtime en partida real y demo, el muro cubre también las mesas/pilares indestructibles y se pinta siempre por encima de todas las demás capas.
- [ ] **`SHR-09` · Constantes de tiempos y límites en `shared`** (M, BE + FE) — centralizar en `@transcendence/shared` los tiempos de espera (cuenta atrás lobby 15 s, cuenta atrás partida 3 s, gracia de desconexión 30 s, gracia de presencia 1 s, cooldown chat 500 ms, aviso lobby 5 s, toasts, debounce búsqueda 300 ms) y los límites repetidos entre front y back (chat 500, jugadores 2–4, ajustes del lobby, email 254, avatar 2 MB, contraseña 128).
  *Hecho cuando:* `grep` de esos valores solo los encuentra definidos en `shared/` y tanto backend como frontend los importan desde ahí.
- [ ] **`GAME-B-25` · Motor puro en `shared` (y consumo desde la demo)** (L, BE + FE) — extraer a `@transcendence/shared` la lógica pura del motor (movimiento con `GAME-B-26`, colisiones, explosiones con cadena y recogida de power-ups) para que tanto el servidor como la demo de `RulesPage` ejecuten exactamente el mismo código.
  *Hecho cuando:* el backend y la demo importan la física/colisiones/explosiones desde `shared/`, el comportamiento es idéntico y todos los tests pasan en verde.

### Frontend

- [ ] **`FE-04` · Error boundary global** (XS) — envolver las rutas de `frontend/src/App.tsx` con un `ErrorBoundary` mínimo (hoy no hay ninguno; la 404 ya existe desde `#125`). El diseño de la pantalla se decide al hacerlo, según cómo quede.
  *Hecho cuando:* un error de render enseña una pantalla de error con botón para volver, nunca una página en blanco.
- [ ] **`CLEAN-01` · Restos de 2FA y código muerto** (XS)
  - Borrar el código comentado de 2FA en `frontend/src/features/auth/components/ProfilePagePrivate.tsx` (`:113-115` y `:332-334`).
  - Borrar las claves `twoFactor`, `twoFactorEnabled` y `twoFactorDisabled` en `frontend/src/locales/{en,es,it}/profile.ts`.
  - Borrar `createLobby` sin uso en `frontend/src/features/chat/store/useLobbyStore.ts` (`:36` y `:176`).
  - Quitar la línea redundante `.make/*` de `.gitignore` (ya está `.make/`).
  *Hecho cuando:* `grep -rn "twoFactor\|createLobby" frontend/src` no encuentra nada y `make allcheck` sigue en verde.
- [ ] **`FE-13` · Conectar el logo en una sola línea** (XS) — `frontend/src/assets/ui_logo_line.svg` ya se añadió en `#182`, pero `Header.tsx:26` y `HeaderPublic.tsx:2` todavía importan `ui_logo.svg`. Conectarlo donde corresponda y comprobar también `LandingPage.tsx`.
  *Hecho cuando:* el logo en una línea se muestra en las cabeceras y no se parte en ningún ancho.
- [ ] **`GAME-F-28` · Unificar mensajes finales de ganador (partida, demo y espectador)** (XS) — unificar `endScreen.ts`, `GameEngine.ts` y `EndScreenOverlay.tsx` en los 3 modos (EN/ES/IT): si gana el jugador local → `"¡Ganaste!"` / `"You win"`; si gana otro jugador o bot → nombrar al ganador (`"Ganó <nombre>"`) con subtítulo de derrota opcional si eras jugador; si hay empate → `"Empate"` / `"Draw"`.
  *Hecho cuando:* demo, partida real y espectador comparten el mismo criterio y formato de pantalla final en los 3 idiomas.
- [ ] **`GAME-F-29` · Botón "Empezar demo" antes de arrancar en `RulesPage`** (S) — hoy `<GameViewport demo />` en `RulesPage.tsx:285` arranca solo al cargar la página mientras se leen las reglas. Mostrar el tablero visible en pausa (sin arrancar bots, sin cuenta atrás ni capturar teclas) con un overlay encima y un botón `"Empezar demo"` (EN/ES/IT); al pulsarlo, empieza la cuenta atrás `3-2-1-GO!` y la demo.
  *Hecho cuando:* entrar en `RulesPage` muestra el tablero pausado con overlay y no mueve nada ni intercepta teclas hasta pulsar `"Empezar demo"`.
- [ ] **`FE-08` · Responsive** (S) — revisar en Chrome DevTools (escritorio, tablet y móvil) landing, login/registro, lobby, perfil, amigos, partida, espectador y Rules, y corregir los desbordes horizontales.
  *Hecho cuando:* ninguna pantalla tiene scroll horizontal en al menos 2 tamaños (`EVAL.md`).
- [ ] **`FE-05` · Estados de carga y errores** (S) — revisar en el navegador las vistas que no cubrió `#141` (lobby, partida, espectador, Rules) y que ninguna acción deje la UI colgada.
  *Hecho cuando:* cada acción con red enseña carga y, si falla, un error traducido.
- [ ] **`GAME-F-11` · Overlay de "reconectando…"** (S) — mostrar un overlay claro en partida durante una caída temporal de red/socket mientras se reconecta dentro de la ventana de gracia (`RT-08` / `GAME-B-14`).
  *Hecho cuando:* al perder conexión en partida aparece el aviso traducido y desaparece al recuperar el snapshot.
- [ ] **`GAME-F-27` · Predicción local y reconciliación de movimiento** (L, FE + RT, depende de `GAME-B-25`) — añadir número de secuencia al input y aplicar predicción local del jugador propio con la lógica de `GAME-B-25` + reconciliación con el snapshot del servidor (hoy solo hay interpolación).
  *Hecho cuando:* el jugador propio responde al instante al teclado sin saltos ni desync con el servidor.
- [ ] **`FE-06` · Pasada final de i18n (última tarea de código)** (M) — cuando todo lo anterior esté mergeado: buscar textos fijos fuera de `locales/` y claves que falten en EN/ES/IT (incluidos `GAME-F-28`, `GAME-F-29`, `GAME-F-11`, `#150`, `#151`, `#166`, `#177`, `#182` y `feat/frontend-ui`) y traducirlos.
  *Hecho cuando:* cambiar de idioma en caliente traduce todas las vistas, incluida la partida, y la preferencia sigue tras F5.

### Git y GitHub

- [ ] **Cerrar la issue `#106`** — resuelta en `#144` y `#153` (acordado el 04/12).
- [ ] **`SHR-08` · Enlace al tablero de GitHub Projects** en `wiki/HOME.md`.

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

- [ ] **`README.md` (`DOC-02`..`DOC-06`)** — en inglés, primera línea exacta en cursiva: `*This project has been created as part of the 42 curriculum by brivera, raperez-, enogueir, ozamora-.*`, con las secciones obligatorias de `SUBJECT.md` Cap. VI:
  - `DOC-02`: Description, Instructions (prerrequisitos, `.env`, `make`, `make dev`), Resources y uso de IA.
  - `DOC-03`: Team Information (PO `brivera`, PM `ozamora-`, Tech Lead `enogueir`, Full Stack `raperez-`) y Project Management (metodología, convenciones, GitHub Issues/Projects, Discord/WhatsApp).
  - `DOC-04`: Technical Stack justificado, Database Schema y Features List con responsables.
  - `DOC-05`: Modules — 7 Major (14) + 5 Minor (5) = 19, con justificación honesta (snapshot completo a 20 Hz, chat global en memoria solo en sala, `prisma db push`, rate limit y cabeceras en Nginx, OAuth en `localhost`, `"1 vs Bot"` solo como *Feature*).
  - `DOC-06`: Individual Contributions (un párrafo concreto por persona; **lo escribe cada uno**).
- [ ] **Piezas técnicas para el README** — `DB-12` (ERD en Mermaid desde `backend/prisma/schema.prisma`, tras `DB-14`), `INF-01` (versiones de Node, pnpm y Docker), `INF-08` (tabla variable → servicio → obligatoria) e `INF-12` (HTTPS en local con certificados autofirmados).
- [ ] **`DOC-09` · Ensayo de defensa** — guion de 5–8 min + FAQ (OAuth en `localhost`, esquema Prisma limpio, snapshot a 20 Hz, Argon2id + cookie HttpOnly + CSP, `db push`) y quién explica cada módulo.
- [ ] **`DOC-07` · Wiki** — `HOME.md` con el estado real y enlaces.

---

## 4. Solo si sobra tiempo *(0 puntos)*

- **Stats:** `GAME-B-13` (guardar partidas), `STAT-B-03/04`, `STAT-F-01..03`. *(A revisar si `DB-14` elimina `Match`/`MatchPlayer` y `StatsModule`.)*
- **Otros:** `FE-07` (`#120`) + `QA-09` (`#121`) (accesibilidad con teclado), `NOTIF-F-01` (toasts globales), `INF-14` (túnel con dominio fijo), que `make` genere también `POSTGRES_PASSWORD` (`INF-16`).

---

## Referencia — Cerrado recientemente

- [x] **`LOBBY-B-05`** — desconexión en sala libera slot y estado para el resto, con tests e2e (`chat.gateway.e2e-spec.ts`) — `raperez-` (`#181`, `4587ad8`).
- [x] **`LOBBY-F-05` + `feat/f-game-assets`** — miniaturas por mapa (`map1/2/3_lobby.png`), sprites direccionales, explosiones direccionales, decoración de mesas y `ui_logo_line.svg` — `brivera` (`#182`, `f99e236`).
- [x] **`SHR-10` · `GAME-F-19`** — cerradas con el alcance actual (decisión del 04/12).
- [x] **`GAME-B-21..24` · `GAME-F-20/22/23/24`** — velocidad por niveles, mapas de cualquier tamaño (Classic `13×11`, Maze `17×13`, Four Sections `25×17`), terrenos unificados, cámara dinámica y cuenta atrás `3-2-1-GO!` — `ozamora-` (`#177`, `3109c58`).
- [x] **`GAME-F-25` · `GAME-F-26` · `SPEC-F-04`** — fullscreen en columna, zoom unificado y vista neutra de espectador — `ozamora-` (`#150`).
- [x] **`GAME-F-17` · `GAME-F-18` · `GAME-F-21`** — confirmar abandono, mecha unificada y sprites kawaii — `brivera` (`#151`).
- [x] **`INF-17` · `INF-18`** — relink del Makefile y Nginx re-resuelve tras rebuild — `enogueir`, `ozamora-` (`#162`, `#160`).
