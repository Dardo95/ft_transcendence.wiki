# `ft_transcendence` — Guía de pendientes y cierre

> **Estado sincronizado a 06/12/2026** con `main` @ `7c80ecb`, PRs mergeados (hasta `#182`) e issues (hasta `#176`).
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

El **núcleo funcional del proyecto ya está prácticamente completo** (PRs `#146`–`#182` mergeados). Lo que falta, en este orden (lista detallada en [[TASKS]]):

1. **Terminar el código:** backend (`AUTH-B-18`, `USER-B-18`, `DB-14` limpieza de BD, `GAME-B-26` corner sliding, `GAME-B-27` overtime `WALL` encima de todo, `SHR-09` y `GAME-B-25`) y frontend (`FE-04`, `CLEAN-01`, `FE-13` conectar `ui_logo_line.svg`, `GAME-F-28` mensajes fin unificados, `GAME-F-29` botón "Empezar demo", `FE-08`, `FE-05`, `GAME-F-11`, `GAME-F-27` y, la última, la pasada de i18n `FE-06`).
2. **QA sobre el código final:** primero en local con `make` (seguridad, consola limpia, reconexión) y después la sesión en 42 con ≥2 PCs (clon limpio + OAuth, partida de 3–4 jugadores, espectador, checklist final).
3. **Documentación:** `README.md` completo (`DOC-02`..`06`, hoy 1 sola línea **sin cursiva**) y ensayo de defensa (`DOC-09`).

---

## 📊 Estado de los módulos reclamados (14 mandatory + 5 bonus = 19 pts)

> ⚠️ **Sin colchón de reserva:** si falla **1 solo Major** (bajar de 14 pts), el proyecto **suspende** (y los bonus pasan a 0). Si falla **1 Minor**, se pierde 1 punto directamente (18/19).

| Módulo | Tipo | Pts | Estado | Qué falta para blindarlo en la defensa |
| :--- | :--- | :-: | :-: | :--- |
| **Frameworks** (React + NestJS) | Major | 2 | ✅ | Explicar arquitectura en `README.md` y defensa (`DOC-02..05`, `DOC-09`) |
| **WebSockets** (Socket.IO) | Major | 2 | ✅ | Explicar honestamente en `README.md` el snapshot completo por sala a 20 Hz (`DOC-05`) |
| **User interaction** (chat, perfiles, amigos) | Major | 2 | ✅ | Confirmar `LOBBY-B-07` y flujo completo en `QA-05` (`LOBBY-B-05` ✅ `#181`) |
| **User management & auth** | Major | 2 | ✅ | Verificar seguridad/rate limit/CSP en `make` (`QA-07`, `INF-05`) + `USER-B-18` |
| **Complete web-based game** | Major | 2 | ✅ | Consola Chrome limpia (`QA-04`), partida completa (`QA-05`) y ajustes de juego (`GAME-B-26/27`, `GAME-F-28/29`) |
| **Remote players** (2+ PCs + reconexión) | Major | 2 | ⚠️ | **Obligatorio probar en ≥2 PCs reales** (`QA-05`) y corte/reconexión (`QA-06`) |
| **Multiplayer 3+** | Major | 2 | ✅ | Confirmar partida de 3–4 jugadores en `QA-05` |
| **ORM** (Prisma + PostgreSQL) | Minor | 1 | ✅ | Limpieza de BD sin uso (`DB-14`) + ERD en Mermaid (`DB-12`) |
| **i18n** (EN / ES / IT + switcher) | Minor | 1 | ⚠️ | Pasada final de textos sin traducir y cambio en caliente (`FE-06`) |
| **Game customization** (ajustes, 3 mapas, power-ups) | Minor | 1 | ✅ | Miniaturas por mapa ya mergeadas (`LOBBY-F-05` ✅ `#182`) |
| **Spectator mode** | Minor | 1 | ✅ | Probar demo entrando a partida en curso desde amigos (`QA-11`) |
| **OAuth 2.0** (Google) | Minor | 1 | ✅ | Probar en PC de 42 por `localhost` y botón por IP (`QA-13`) |
| *Game stats & match history* | *Minor* | *0* | ❌ | *No se reclama (solo Feature oculta; sin persistencia de partidas)* |

---

## 🚀 Plan de cierre

> El detalle de cada tarea, con su *Hecho cuando*, está en [[TASKS]].

### 1. Código (primero)
* **Backend:** `AUTH-B-18` (24 h fijo) → `USER-B-18` (`USERNAME_MAX_LENGTH`) → `DB-14` (limpieza de BD sin uso) → `GAME-B-26` (corner sliding) → `GAME-B-27` (overtime `WALL` encima de todo, BE+FE) → `SHR-09` (constantes en `shared`) → `GAME-B-25` (motor puro en `shared` + demo).
* **Frontend:** `FE-04` (error boundary) → `CLEAN-01` (2FA y `createLobby`) → `FE-13` (conectar `ui_logo_line.svg`) → `GAME-F-28` (unificar mensajes de ganador) → `GAME-F-29` (botón "Empezar demo" en `RulesPage`) → `FE-08` (responsive) → `FE-05` (carga y errores) → `GAME-F-11` (overlay reconectando) → `GAME-F-27` (predicción local) → `FE-06` (i18n, la última).
* **Git/GitHub:** cerrar issue `#106`; enlace a GitHub Projects en `HOME.md` (`SHR-08`).

### 2. QA (con el código cerrado)
* **Local, sobre `make`:** `INF-05` + `QA-07` (HTTPS/WSS, 429, cabeceras, CSP, cookies, inputs) → `QA-04` (consola limpia) → `INF-06` + `INF-09` → `LOBBY-B-07`, `RT-08`, `RT-F-02` → `QA-06` (reconexión).
* **Sesión en 42 (los 4, ≥2 PCs):** `INF-16` + `QA-13` (clon limpio, `make`, OAuth) → `QA-05` (3–4 jugadores) → `QA-11` (espectador) → `QA-08` (FPS) → `QA-10` (checklist final).

### 3. Documentación (al final)
* `README.md` (`DOC-02`..`06`) con `DB-12` (tras `DB-14`), `INF-01`, `INF-08`, `INF-12`; las *Individual Contributions* las escribe cada uno.
* `DOC-09`: guion de 5–8 min + FAQ y ensayo en equipo. `DOC-07`: `HOME.md` de la wiki.

---

## ⚠️ Auditoría de riesgos técnicos (qué vigilar vs qué asumir)

### Riesgos reales de suspenso o pérdida de módulo
1. **`README.md` incompleto o sin cursiva inicial** → penalización directa en *README Verification*.
2. **Consola de Chrome con errores/warnings bajo Nginx + CSP (`AUTH-B-11` / `QA-04`)** → probar siempre con `make`, nunca solo con `make dev`.
3. **Secretos o `.env` en el repo (`EVAL.md` *Environment Variables*)** → suspenso inmediato; revisar `git status` y `INF-16` antes de entregar.
4. **No probar `Remote players` + `Multiplayer 3+` en ≥2 PCs reales (`QA-05`, `QA-06`)** → 4 pts Major en juego.
5. **Esquema Prisma (`backend/prisma/schema.prisma`):** hoy aún contiene `Match`, `MatchPlayer` y `GameMode.TOURNAMENT` sin uso real; queda cubierto al ejecutar `DB-14` (recordar `make clean-db && make` tras el pull y generar `DB-12` después).

### Atajos técnicos asumibles sin riesgo (explicándolos con honestidad en el README)
* `prisma db push` sin migraciones versionadas (`DB-05`/`DB-06`).
* Sin `@nestjs/config` (`CFG-01`) ni `@Public()` global (`AUTH-B-10`).
* Sin tests e2e completos en todos los módulos (`DB-10`, `AUTH-B-12`, `USER-B-10`, `QA-02`, `QA-03`): hay 358+ unit tests + e2e de lobby (`#181`) en verde (`make allcheck`) y `git shortlog` equilibrado.
* Snapshot completo por sala a 20 Hz sin deltas (`GAME-B-20`).
* Chat global en memoria solo en sala (`CHAT-B-03`/`CHAT-F-03`) y bot estático `"1 vs Bot"` listado solo como *Feature* (nunca *Module*).
* `GAME-B-25`, `GAME-F-27`, `SHR-09` y `GAME-F-11` vuelven a §1 Código (06/12) por quedar poco trabajo pendiente, aunque no condicionan los 19 puntos si aprieta el tiempo.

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
| **Sesiones** | Una sesión en tiempo real por navegador (`sid` en JWT), compartida entre pestañas; otro navegador toma el relevo (`SessionReplacedOverlay`). **Hecho (`#158`).** |
| **2FA** | **Descartado.** Columnas y contrato en `shared`/mapper eliminados (`#155`); falta borrar código comentado y claves `twoFactor*` (`CLEAN-01`). |
| **Rate limit y cabeceras** | En **Nginx**, no en NestJS (`limit_req` en login/register + headers + CSP). **Hecho (`#146`).** |
| **Errores de login/registro** | Se mantiene `409` (duplicado) y `401` genérico. |
| **Formato de errores** | Uno solo para HTTP y sockets. **Hecho (`#144`)**, chat en front **hecho (`#153`)**. |
| **Migraciones** | Sin migraciones: `prisma db push`. Tras borrar columnas/tablas: `make clean-db && make` (o `make fclean && make`). |
| **Bonus y OAuth** | **OAuth (Google)** sustituye a *Game stats* como 5.º minor (sin reserva). Se demuestra en el PC servidor por `localhost`. |
| **Estadísticas / Práctica / Design system** | Ninguno se reclama como módulo (solo *Features*). Stats oculto (`#115`); práctica mantiene `"1 vs Bot"` (`AI-09` ❌, 30/11); shadcn no es design system custom. |
| **Contraseña y username** | Reglas compartidas en `@transcendence/shared`. Backend (`#138`, `#100`) y front (`#115`, `#153`) **hechos**. |
| **HUD, mapas y espectador** | Stats de rivales se dejan como están; velocidad como niveles enteros (PR #177); fullscreen en columna derecha (`#150`); zoom unificado (`#150`); vista neutra espectador (`#150`); mapas hasta `45×29` (PR #177). |
| **Recorte 04/12 → ajuste 06/12** | `AUTH-B-18` → 24 h fijo sin `JWT_EXPIRES_IN`; `SHR-10` y `GAME-F-19` cerradas; el 06/12 salen de Extras y vuelven a §1 Código `GAME-F-11`, `SHR-09`, `GAME-B-25` (incluye demo) y `GAME-F-27`, más las 5 tareas nuevas (`DB-14`, `GAME-B-26`, `GAME-B-27`, `GAME-F-28`, `GAME-F-29`). Issue `#106` se cierra. |
| **Accesibilidad / i18n** | Navegación completa por teclado (`FE-07`, `QA-09`) en Extras (30/11). Revisión i18n (`FE-06`) al final, una sola pasada. |

---

## ✅ Hecho recientemente (20/11 – 06/12)

* **Juego (BE) y Lobby:** muerte súbita (`#109`), abandono y gracia de desconexión 30 s (`#116`), `/api/users/me/active-game` (`#124`), casos límite `GAME-B-08` (`#168`), desconexión en sala `LOBBY-B-05` + e2e (`#181`), defaults (`87f291e`, `efc1e0f`) — `raperez-`.
* **Juego (FE) y assets:** muerte súbita en pantalla y demo (`#132`); modal confirmar abandono Sí/No, mecha unificada y sprites kawaii (`#151`); sprites y explosiones direccionales, decoración de mesas, miniaturas por mapa `LOBBY-F-05` y `ui_logo_line.svg` (`#182`) — `brivera`.
* **Espectador, auth, chat, HUD y mapas:** perfil/stats ocultas/usernames (`#115`), lobby partida activa + 404 + Rules demo (`#125`), estados carga/vacío/error + XSS chat (`#141`), vista espectador + fullscreen HUD + zoom (`#150`), password shared + errores chat (`#153`), `?redirect=` + 401 cleanup + QA auth (`#166`), cuenta atrás `3-2-1-GO!`, velocidad por niveles, 3 arenas de distinto tamaño, terrenos unificados y cámara dinámica (`#177`) y rediseño de `map3` (`3109c58`) — `ozamora-`.
* **Backend e infra:** `lobby:left`/invitaciones/solo host (`#131`), `.mailmap` (`#127`), amistades cruzadas (`#135`), password shared + JWT 24 h (`#138`), limpieza schema + 2FA (`#140`, `#155`), formato error único + rate limit chat (`#144`), rate limit y headers Nginx (`#146`), sesión realtime por navegador (`#158`, con `ozamora-`), DNS resolver Nginx (`#160`), relink Makefile + `.env.example` limpio `(PR #162, con ozamora-)` — `enogueir`.
