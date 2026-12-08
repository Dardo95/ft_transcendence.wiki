# `ft_transcendence` — Guía de pendientes y cierre

> **Estado sincronizado a 08/12/2026** con `main` @ `cc55803` (PR `#214` mergeada), rama `feat/lobby-redesign` lista para PR e issues (hasta `#211`).
>
> *Fuente de verdad de estados:* [[TO-DO]] · *Lista detallada por ID y bloques de ejecución:* [[TASKS]] · *Criterios de corrección:* [[SUBJECT]], [[EVAL]], [[SET-UP]].

**Leyenda:**
* 🔴 **Crítico / Bloqueante** (suspende o hace perder un módulo)
* 🟠 **Imprescindible para la defensa** (alto impacto / poco esfuerzo)
* 🟢 **Pulido** · 🔵 **Extra** (no hacer salvo que sobre tiempo)
* 🟡 **En progreso / rama activa sin PR** · 🔍 **Falta probarlo**
* ⚠️ **Riesgo / dependencia** · ⏳ **Por decidir en equipo**
* ✅ **Hecho** · ❌ **Descartado (solo ya acordados)**

---

## 🧭 Resumen ejecutivo: dónde estamos

El **núcleo funcional del proyecto ya está prácticamente completo** (PRs `#146`–`#214` mergeados + `feat/lobby-redesign` lista para PR). Lo que falta, en este orden (lista detallada en [[TASKS]]):

1. **Terminar el código:** backend/infra (`INF-19` `#211` `.NOTPARALLEL: allcheck`, `GAME-B-29` overtime `WALL` encima de todo y `GAME-B-25` motor puro en `shared`) y frontend (`STAT-F-01` `#209` y `USER-F-11` `#210` presencia en vivo en perfiles asignadas a `enogueir`, `GAME-F-27` `#197`, `GAME-F-30` `#204` con `brivera`, `CLEAN-02` `#200`, `CLEAN-03` `#205` y, la última, la pasada final de i18n `FE-06`). ⚠️ Tras el pull de `#208` (`DB-14`/`GAME-B-27`), ejecutar `make clean-db && make` (o `make fclean && make`).
2. **QA sobre el código final:** primero en local con `make` (seguridad, consola limpia, reconexión) y después la sesión en 42 con ≥2 PCs (clon limpio + OAuth, partida de 3–4 jugadores, espectador, checklist final).
3. **Documentación:** completar y mergear el `README.md` (`DOC-02`..`06`, PR `#179` abierta por `enogueir`, pendiente de `DB-12` —ya desbloqueada tras `#208`— y contribuciones individuales) y ensayo de defensa (`DOC-09`).

---

## 📊 Estado de los módulos reclamados (14 mandatory + 5 bonus = 19 pts)

> ⚠️ **Sin colchón de reserva actualmente:** si falla **1 solo Major** (bajar de 14 pts), el proyecto **suspende** (y los bonus pasan a 0). Si falla **1 Minor**, se pierde 1 punto directamente (18/19). En [[TASKS]] §4A hay 3 candidatos rápidos del Subject para añadir colchón (+1 pt Minor cada uno) si sobra tiempo: `QA-14` (navegadores adicionales), `STAT-B-03`+`STAT-F-03` (leaderboard) y `GDPR-01` (exportar datos y borrar cuenta).

| Módulo | Tipo | Pts | Estado | Qué falta para blindarlo en la defensa |
| :--- | :--- | :-: | :-: | :--- |
| **Frameworks** (React + NestJS) | Major | 2 | ✅ | Explicar arquitectura en `README.md` y defensa (`DOC-02..05`, `DOC-09`) |
| **WebSockets** (Socket.IO) | Major | 2 | ✅ | Explicar honestamente en `README.md` el snapshot completo por sala a 20 Hz (`DOC-05`) |
| **User interaction** (chat, perfiles, amigos) | Major | 2 | ✅ | Confirmar `LOBBY-B-07` y flujo completo en `QA-05` (`LOBBY-B-05` ✅ `#181`) |
| **User management & auth** | Major | 2 | ✅ | Verificar seguridad/rate limit/CSP en `make` (`QA-07`, `INF-05`); `AUTH-B-18` y `USER-B-18` ✅ (`#185`) |
| **Complete web-based game** | Major | 2 | ✅ | Consola Chrome limpia (`QA-04`), partida completa (`QA-05`) y ajustes pendientes (`GAME-B-29`, `GAME-F-30`); assets (`#212`) y `ReconnectingOverlay`/overlays unificados (`#213`) ✅ |
| **Remote players** (2+ PCs + reconexión) | Major | 2 | ⚠️ | **Obligatorio probar en ≥2 PCs reales** (`QA-05`) y corte/reconexión (`QA-06`); `ReconnectingOverlay` ✅ (`#213`) y sockets persistentes entre rutas (`#214`) |
| **Multiplayer 3+** | Major | 2 | ✅ | Confirmar partida de 3–4 jugadores en `QA-05` |
| **ORM** (Prisma + PostgreSQL) | Minor | 1 | ✅ | Esquema limpio (`DB-14` ✅ `#208`); falta ERD en Mermaid (`DB-12`, desbloqueada) |
| **i18n** (EN / ES / IT + switcher) | Minor | 1 | ✅ | Limpieza base + `locales.spec.ts` (`#207`) y sin anglicismos ES/IT (`FE-14` `#206` ✅ `#213`); queda pasada final en caliente (`FE-06`) al cierre |
| **Game customization** (ajustes, 3 mapas, power-ups) | Minor | 1 | ✅ | Miniaturas (`#182`) y selector de color de personaje sincronizado (`#186`) ✅ |
| **Spectator mode** | Minor | 1 | ✅ | Probar demo entrando a partida en curso desde amigos (`QA-11`) |
| **OAuth 2.0** (Google) | Minor | 1 | ✅ | Probar en PC de 42 por `localhost` y botón por IP (`QA-13`) |
| *Game stats & match history* | *Minor* | *0* | ❌ | *No se reclama (solo Feature extra; persistencia de partidas, XP y kills ✅ en `#208`)* |

---

## 🚀 Plan de cierre

> El detalle de cada tarea, con su *Hecho cuando*, está en [[TASKS]].

### 1. Código (primero)
* **Backend / Infra:** `INF-19` (`#211`, `enogueir`, `.NOTPARALLEL: allcheck` en `Makefile`) → `GAME-B-29` *(antes `GAME-B-27`)* (overtime `WALL` encima de todo, BE+FE) → `GAME-B-25` (motor puro en `shared` + demo). *(Ya mergeadas: `AUTH-B-18` y `USER-B-18` `#185`, `GAME-B-26` `#199`, `SHR-09` `#203`, `DB-14` + `GAME-B-27` + `GAME-B-28` `#208`.)*
* **Frontend:** `STAT-F-01` (`#209`, `enogueir`, `StatsPage` real + reactivar `/stats`) → `USER-F-11` (`#210`, `enogueir`, presencia en vivo en perfiles) → `GAME-F-27` (`#197`, predicción local) → `GAME-F-30` (`#204`, animación power-ups y sombra, `ozamora-`/`brivera`) → `CLEAN-02` (`#200`) y `CLEAN-03` (`#205`, reorganizar carpetas frontend/game) → `FE-06` (i18n final, la última). *(Ya mergeadas: `#212` assets/decoración y `#213` con `GAME-F-11`, `FE-05`, `FE-08`, `FE-14` + UI unificada; en PR `#214` abierta: `FE-07`, `NOTIF-F-01`, sockets persistentes y pulido UX.)*
* **Git/GitHub:** `SHR-08` ✅ (enlace al tablero de GitHub Projects en `HOME.md`) e issue `#106` cerrada.

### 2. QA (con el código cerrado)
* **Local, sobre `make`:** `INF-05` + `QA-07` (HTTPS/WSS, 429, cabeceras, CSP, cookies, inputs) → `QA-04` (consola limpia) → `INF-06` + `INF-09` → `LOBBY-B-07`, `RT-08`, `RT-F-02` → `QA-06` (reconexión).
* **Sesión en 42 (los 4, ≥2 PCs):** `INF-16` + `QA-13` (clon limpio, `make`, OAuth) → `QA-05` (3–4 jugadores) → `QA-11` (espectador) → `QA-08` (FPS) → `QA-10` (checklist final).

### 3. Documentación (al final)
* `README.md` (`DOC-02`..`06`, PR `#179` abierta por `enogueir`) con `DB-12` (tras `DB-14`), `INF-01`, `INF-08`, `INF-12`; las *Individual Contributions* las escribe cada uno.
* `DOC-09`: guion de 5–8 min + FAQ y ensayo en equipo. `DOC-07`: `HOME.md` de la wiki.

*(Nota sobre `MatchPlayer.score`: siempre vale `0`; queda a criterio de `enogueir` en `#209` `STAT-F-01` quitarla o dejarla sin mostrar en la UI.)*

---

## ⚠️ Auditoría de riesgos técnicos (qué vigilar vs qué asumir)

### Riesgos reales de suspenso o pérdida de módulo
1. **`README.md` incompleto o sin cursiva inicial** → penalización directa en *README Verification* (revisar y mergear PR `#179`).
2. **Consola de Chrome con errores/warnings bajo Nginx + CSP (`AUTH-B-11` / `QA-04`)** → probar siempre con `make`, nunca solo con `make dev`.
3. **Secretos o `.env` en el repo (`EVAL.md` *Environment Variables*)** → suspenso inmediato; revisar `git status` y `INF-16` antes de entregar.
4. **No probar `Remote players` + `Multiplayer 3+` en ≥2 PCs reales (`QA-05`, `QA-06`)** → 4 pts Major en juego.
5. **Esquema Prisma (`backend/prisma/schema.prisma`):** ya limpiado en `#208` (`DB-14` + `GAME-B-27` + `GAME-B-28` ✅); recordar a todo el equipo ejecutar `make clean-db && make` tras el pull y generar `DB-12` (ERD en Mermaid) ya desbloqueada.

### Atajos técnicos asumibles sin riesgo (explicándolos con honestidad en el README)
* `prisma db push` sin migraciones versionadas (`DB-05`/`DB-06`).
* Sin `@nestjs/config` (`CFG-01`) ni `@Public()` global (`AUTH-B-10`).
* Sin tests e2e completos en todos los módulos (`DB-10`, `AUTH-B-12`, `USER-B-10`, `QA-02`, `QA-03`): hay 424 unit tests en frontend + 180+ en backend + e2e de lobby/game en verde (`make allcheck`) y `git shortlog` equilibrado.
* Snapshot completo por sala a 20 Hz sin deltas (`GAME-B-20`).
* Chat global en memoria solo en sala (`CHAT-B-03`/`CHAT-F-03`) y bot estático `"1 vs Bot"` listado solo como *Feature* (nunca *Module*).
* `GAME-B-25`, `GAME-F-27`, `GAME-F-30`, `CLEAN-02` y `CLEAN-03` están en §1 Código por quedar poco pendiente, aunque no condicionan los 19 puntos si aprieta el tiempo (`SHR-09` `#203`, stats `#208`, `GAME-F-11`/`FE-05`/`FE-08`/`FE-14` `#213` y `FE-07`/`NOTIF-F-01` `#214` ya completadas).

---

## ✅ Reunión de equipo 04/12 — decisiones aplicadas

1. **Issue `#106`:** se cierra (resuelta en `#144` y `#153`).
2. **`SHR-10` y `GAME-F-19`:** cerradas con el alcance actual (`PLAYER_HALF_SIZE = 0.3` en `shared/src/overtime.ts`; demo alineada en `#151` y `#177`).
3. **`AUTH-B-18`:** opción (b) — se quita `JWT_EXPIRES_IN` y JWT y cookie quedan fijos a `24h`.
4. **`GAME-B-25`, `GAME-F-27`, `SHR-09`, `GAME-F-11`:** pasan a Extras. `FE-07` (`#120`) y `QA-09` (`#121`) siguen en Extras (no se cierran).
5. **Rama `feat/f-game-assets` (`#156`):** se deja como está; `brivera` abre PR y el equipo lo mergea por su cuenta.
6. **[[SET-UP]]:** corregida la mención obsoleta a `AI-09` (se mantiene `"1 vs Bot"`).

7. **Tamaños de mapa en el lobby:** corregidos a los reales (`13×11`, `17×13`, `25×17`) en `MapSelector.tsx` y `locales/*/app.ts`.

---

## ◆ Decisiones de equipo ya acordadas

| Tema | Decisión |
| :--- | :------- |
| **Chat (Major *User interaction*)** | Chat global, sin guardar en BD, solo en la sala (no en la partida). Bloquear no oculta el chat global: es público. |
| **Fin de partida por tiempo** | **Muerte súbita:** al llegar a `0` los muros se cierran en espiral hacia el centro, una casilla cada 250 ms tras 1 s de aviso. Empate si mueren a la vez. **Hecho (`#109`).** |
| **Duración y valores** | Partida de **90 s**, alcance inicial **1**, **35 %** de power-ups por caja (`shared/src/defaults.ts`). |
| **Movimiento** | Sin diagonales; gana la última tecla pulsada. **Hecho (`#107`).** |
| **Sesiones** | Una sesión en tiempo real por navegador (`sid` en JWT), compartida entre pestañas; otro navegador toma el relevo (`SessionReplacedDialog`, `#213`). **Hecho (`#158`).** |
| **2FA** | **Descartado.** Columnas y contrato en `shared`/mapper eliminados (`#155`) y restos comentados + claves `twoFactor*` limpiados (`CLEAN-01`, `#207`). |
| **Rate limit y cabeceras** | En **Nginx**, no en NestJS (`limit_req` en login/register + headers + CSP). **Hecho (`#146`).** |
| **Errores de login/registro** | Se mantiene `409` (duplicado) y `401` genérico. |
| **Formato de errores** | Uno solo para HTTP y sockets. **Hecho (`#144`)**, chat en front **hecho (`#153`)**. Issue `#106` cerrada. |
| **Migraciones** | Sin migraciones: `prisma db push`. Tras borrar columnas/tablas: `make clean-db && make` (o `make fclean && make`). |
| **Bonus y OAuth** | **OAuth (Google)** sustituye a *Game stats* como 5.º minor (sin reserva). Se demuestra en el PC servidor por `localhost`. |
| **Estadísticas / Práctica / Design system** | Ninguno se reclama como módulo (solo *Features*). **06/12:** se conservan `Match`/`MatchPlayer` y `StatsModule` como feature extra (**hecho `#208`**: `DB-14`, `GAME-B-27`, `GAME-B-28`); práctica mantiene `"1 vs Bot"` (`AI-09` ❌, 30/11); shadcn no es design system custom. |
| **Contraseña y username** | Reglas compartidas en `@transcendence/shared`. Backend (`#138`, `#100`, `#185`) y front (`#115`, `#153`) **hechos**. |
| **HUD, mapas y espectador** | Stats de rivales se dejan como están; velocidad como niveles enteros (`#177`); fullscreen en columna derecha (`#150`); zoom unificado (`#150`); vista neutra espectador (`#150`); mapas hasta `45×29` (`#177`); selector de color de personaje (`#186`); pantalla final unificada y demo pausada con "Empezar demo" (`#207`). |
| **Ajuste de alcance (06/12–07/12)** | **06/12:** `#185`, `#199`, `#203`, `#207`, `#208` ✅. **07/12:** assets/decoración (`#212`), `FE-08`/`FE-05`/`GAME-F-11`/`FE-14` + `Custom Dark Theme` + `ProjectPage` Extra Features (`#213`) ✅; `FE-07` (`#120`), `NOTIF-F-01`, sockets persistentes en `AuthenticatedSessionBridge` (`presenceDisconnectGraceMs` 3 s) y pulido UX en PR `#214` abierta; `QA-09` (`#121`) cerrada. |
| **Accesibilidad / i18n** | Teclado/ARIA en `SideDrawer`/`Header`/`LanguageSwitcher` (`FE-07` `#120`) y `QA-09` (`#121`) cerradas (PR `#214`). Limpieza i18n + `locales.spec.ts` (`#207`) y ES/IT sin anglicismos (`FE-14` `#206`, `#213`); queda pasada final `FE-06` al cierre. |

---

## ✅ Hecho recientemente (20/11 – 07/12)

* **Juego (BE), Lobby y `shared`:** muerte súbita (`#109`), abandono y gracia de desconexión 30 s (`#116`), `/api/users/me/active-game` (`#124`), casos límite `GAME-B-08` (`#168`), desconexión en sala `LOBBY-B-05` + e2e (`#181`), corrección de movimiento `GAME-B-26` (`#199`), constantes de tiempos y límites en `shared` `SHR-09` (`#203`), defaults (`87f291e`, `efc1e0f`) — `raperez-`.
* **Juego (FE) y assets:** muerte súbita en pantalla y demo (`#132`); modal confirmar abandono Sí/No, mecha unificada y sprites kawaii (`#151`); sprites y explosiones direccionales, decoración de mesas, miniaturas por mapa `LOBBY-F-05` y `ui_logo_line.svg` (`#182`); bordes de muro, nuevas decoraciones de mesa y actualización de tiles/power-ups/bomba (`#212`, `1d0394c`) — `brivera`.
* **Espectador, auth, chat, HUD, mapas y pulido FE:** perfil/stats ocultas/usernames (`#115`), lobby partida activa + 404 + Rules demo (`#125`), estados carga/vacío/error + XSS chat (`#141`), vista espectador + fullscreen HUD + zoom (`#150`), password shared + errores chat (`#153`), `?redirect=` + 401 cleanup + QA auth (`#166`), cuenta atrás `3-2-1-GO!`, velocidad por niveles, 3 arenas, terrenos unificados y cámara dinámica (`#177`, `3109c58`), rediseño lobby + selector color sincronizado + "Empezar ya" público + refactor `GameSidebar` (`#186`), `FE-04` error boundary + `CLEAN-01` + `FE-13` logo en una línea + `GAME-F-28` pantalla final unificada + `GAME-F-29` botón "Empezar demo" + limpieza i18n (`#207`), `GAME-F-11` `ReconnectingOverlay` + `FE-05` carga/errores + `FE-08` responsive + `FE-14` ES/IT sin anglicismos + pills/modales/overlays unificados + `UI.hud`/`Custom Dark Theme`/`ProjectPage` (`#213`, `de94557`), y `FE-07` teclado/ARIA + `NOTIF-F-01` toasts globales + `AuthenticatedSessionBridge` (sockets persistentes + gracia 3 s) + orden amigos + `useAutoDismiss` + fix scroll `GlobalChat` + `AboutUs` compacto (PR `#214` abierta; `QA-09` `#121` cerrada) — `ozamora-`.
* **Backend e infra:** `lobby:left`/invitaciones/solo host (`#131`), `.mailmap` (`#127`), amistades cruzadas (`#135`), password shared + JWT 24 h (`#138`), limpieza schema + 2FA (`#140`, `#155`), formato error único + rate limit chat (`#144`), rate limit y headers Nginx (`#146`), sesión realtime por navegador (`#158`, con `ozamora-`), DNS resolver Nginx (`#160`), relink Makefile + `.env.example` limpio (`#162`, con `ozamora-`), JWT/cookie 24 h fijo `AUTH-B-18` + `USERNAME_MAX_LENGTH` `USER-B-18` (`#185`), limpieza BD `DB-14` + persistencia de partidas/XP `GAME-B-27` + kills `GAME-B-28` (`#208`) y borrador de README `DOC-02` (PR `#179` abierta) — `enogueir`.
