# Tareas pendientes

> **Sincronizado: 2026-12-04 (reunión de equipo)** con `main` @ `3109c58`, PRs mergeados (hasta `#177`), rama activa `feat/f-game-assets` (`#156`) e issues (hasta `#176`).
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

### Frontend

- [ ] **`FE-04` · Error boundary global** (XS) — envolver las rutas de `frontend/src/App.tsx` con un `ErrorBoundary` mínimo (hoy no hay ninguno; la 404 ya existe desde `#125`). El diseño de la pantalla se decide al hacerlo, según cómo quede.
  *Hecho cuando:* un error de render enseña una pantalla de error con botón para volver, nunca una página en blanco.
- [ ] **`CLEAN-01` · Restos de 2FA y código muerto** (XS)
  - Borrar el código comentado de 2FA en `frontend/src/features/auth/components/ProfilePagePrivate.tsx` (`:113-115` y `:332-334`).
  - Borrar las claves `twoFactor`, `twoFactorEnabled` y `twoFactorDisabled` en `frontend/src/locales/{en,es,it}/profile.ts`.
  - Borrar `createLobby` sin uso en `frontend/src/features/chat/store/useLobbyStore.ts` (`:36` y `:176`).
  - Quitar la línea redundante `.make/*` de `.gitignore` (ya está `.make/`).
  *Hecho cuando:* `grep -rn "twoFactor\|createLobby" frontend/src` no encuentra nada y `make allcheck` sigue en verde.
- [ ] **PR de `feat/f-game-assets` (issue `#156`)** (M) — sprites y explosiones direccionales, decoración de mesas y:
  - `LOBBY-F-05`: miniaturas `map2_lobby.png` y `map3_lobby.png` en `MapSelector.tsx` (hoy los 3 mapas usan `map1_lobby.png`).
  - `FE-13`: logo `ft_bomberman` en una sola línea (Header, HeaderPublic, LandingPage).
  ⚠️ La rama toca `GameScene.ts`, que cambió en `#177`: rebasar sobre `main` antes de abrir el PR.
  *Hecho cuando:* PR mergeado; cada mapa enseña su captura y el logo no se parte en ningún ancho.
- [ ] **`FE-08` · Responsive** (S) — revisar en Chrome DevTools (escritorio, tablet y móvil) landing, login/registro, lobby, perfil, amigos, partida, espectador y Rules, y corregir los desbordes horizontales.
  *Hecho cuando:* ninguna pantalla tiene scroll horizontal en al menos 2 tamaños (`EVAL.md`).
- [ ] **`FE-05` · Estados de carga y errores** (S) — revisar en el navegador las vistas que no cubrió `#141` (lobby, partida, espectador, Rules) y que ninguna acción deje la UI colgada.
  *Hecho cuando:* cada acción con red enseña carga y, si falla, un error traducido.
- [ ] **`FE-06` · Pasada final de i18n (última tarea de código)** (M) — cuando todo lo anterior esté mergeado: buscar textos fijos fuera de `locales/` y claves que falten en EN/ES/IT (sobre todo las vistas de `#150`, `#151`, `#166`, `#177` y el PR de assets) y traducirlos.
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
- [ ] **`LOBBY-B-05` · `LOBBY-B-07` · `RT-08` · `RT-F-02` · Lobby y reconexión con 2 cuentas** — desconectarse en la sala libera el slot; invitación directa y unión en un clic; F5 en el lobby mantiene grupo y matchmaking; reconexión con backoff tras cortar la red.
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
  - `DOC-05`: Modules — 7 Major (14) + 5 Minor (5) = 19, con justificación honesta (snapshot completo a 20 Hz, chat global en memoria solo en sala, `prisma db push`, rate limit y cabeceras en Nginx, OAuth en `localhost`, `"1 vs Bot"` y stats solo como *Features*).
  - `DOC-06`: Individual Contributions (un párrafo concreto por persona; **lo escribe cada uno**).
- [ ] **Piezas técnicas para el README** — `DB-12` (ERD en Mermaid desde `backend/prisma/schema.prisma`), `INF-01` (versiones de Node, pnpm y Docker), `INF-08` (tabla variable → servicio → obligatoria) e `INF-12` (HTTPS en local con certificados autofirmados).
- [ ] **`DOC-09` · Ensayo de defensa** — guion de 5–8 min + FAQ (OAuth en `localhost`, `Match`/`MatchPlayer` sin uso, snapshot a 20 Hz, Argon2id + cookie HttpOnly + CSP, `db push`) y quién explica cada módulo.
- [ ] **`DOC-07` · Wiki** — `HOME.md` con el estado real y enlaces.

---

## 4. Solo si sobra tiempo *(0 puntos)*

- **Juego:** `GAME-F-11` (overlay "reconectando…"), `SHR-09` (tiempos y límites en `shared`), `GAME-B-25` (motor puro en `shared`), `GAME-F-27` (predicción local).
- **Stats:** `GAME-B-13` (guardar partidas), `STAT-B-03/04`, `STAT-F-01..03`.
- **Otros:** `FE-07` (`#120`) + `QA-09` (`#121`) (accesibilidad con teclado), `NOTIF-F-01` (toasts globales), `INF-14` (túnel con dominio fijo), que `make` genere también `POSTGRES_PASSWORD` (`INF-16`).

---

## Referencia — Cerrado recientemente

- [x] **`SHR-10` · `GAME-F-19`** — cerradas con el alcance actual (decisión del 04/12).
- [x] **`GAME-B-21..24` · `GAME-F-20/22/23/24`** — velocidad por niveles, mapas de cualquier tamaño (Classic `13×11`, Maze `17×13`, Four Sections `25×17`), terrenos unificados, cámara dinámica y cuenta atrás `3-2-1-GO!` — `ozamora-` (`#177`, `3109c58`).
- [x] **`GAME-F-25` · `GAME-F-26` · `SPEC-F-04`** — fullscreen en columna, zoom unificado y vista neutra de espectador — `ozamora-` (`#150`).
- [x] **`GAME-F-17` · `GAME-F-18` · `GAME-F-21`** — confirmar abandono, mecha unificada y sprites kawaii — `brivera` (`#151`).
- [x] **`INF-17` · `INF-18`** — relink del Makefile y Nginx re-resuelve tras rebuild — `enogueir`, `ozamora-` (`#162`, `#160`).
