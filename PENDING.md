# `ft_transcendence` — Guía de pendientes y cierre

> **Estado sincronizado a 04/12/2026** con `main` @ `8f0846d`, PRs mergeados (hasta `#168`), **PRs abiertos `#162` y `#177` (contados como ✅)**, rama activa `feat/f-game-assets` (`#156`) e issues (hasta `#176`).
>
> *Fuente de verdad de estados:* [[TO-DO]] · *Lista detallada por ID y bloques de ejecución:* [[TASKS]] · *Criterios de corrección:* [[SUBJECT]], [[EVAL]], [[SET-UP]].

**Leyenda:**
* ⚡ **Fase 0** (acelerable con Copilot / IA + revisión humana)
* 🔴 **Crítico / Bloqueante** (suspende o hace perder un módulo)
* 🟠 **Imprescindible para la defensa** (alto impacto / poco esfuerzo)
* 🟢 **Pulido** · 🔵 **Extra** (no hacer salvo que sobre tiempo)
* 🟡 **En progreso / rama activa sin PR** · 🔍 **Falta probarlo**
* ⚠️ **Riesgo / dependencia** · ⏳ **Por decidir en equipo**
* ✅ **Hecho** · ❌ **Descartado (solo ya acordados)**

---

## 🧭 Resumen ejecutivo: dónde estamos

El **núcleo funcional del proyecto ya está prácticamente completo** tras los PRs `#146`–`#168` y los abiertos `#162` y `#177`. Lo único que puede hacernos suspender o perder puntos ahora mismo **no es código nuevo**, sino:

1. **Mergear los 2 PRs abiertos (`#162`, `#177`)** para que entren en `main`.
2. **Redactar el `README.md` completo (`DOC-02`..`06`)** — hoy tiene 1 sola línea **sin cursiva**.
3. **Ejecutar el QA real de entrega** (consola limpia con Nginx/CSP, clon limpio + `make` + Google OAuth en 42, partida 3–4 jugadores en ≥2 PCs + reconexión, demo de Spectator y pasada de i18n).
4. **Cerrar micro-fixes de higiene/defensa** (`CLEAN-01`, `USER-B-18`, `FE-04`, `FE-08`) y **frenar el alcance** del Bloque 6 restante para no meter regresiones antes de entregar.

---

## 📊 Estado de los módulos reclamados (14 mandatory + 5 bonus = 19 pts)

> ⚠️ **Sin colchón de reserva:** si falla **1 solo Major** (bajar de 14 pts), el proyecto **suspende** (y los bonus pasan a 0). Si falla **1 Minor**, se pierde 1 punto directamente (18/19).

| Módulo | Tipo | Pts | Estado | Qué falta para blindarlo en la defensa |
| :--- | :--- | :-: | :-: | :--- |
| **Frameworks** (React + NestJS) | Major | 2 | ✅ | Explicar arquitectura en `README.md` y defensa (`DOC-02..05`, `DOC-09`) |
| **WebSockets** (Socket.IO) | Major | 2 | ✅ | Explicar honestamente en `README.md` el snapshot completo por sala a 20 Hz (`DOC-05`) |
| **User interaction** (chat, perfiles, amigos) | Major | 2 | ✅ | Confirmar `LOBBY-B-05/07` y flujo completo en `QA-05` |
| **User management & auth** | Major | 2 | ✅ | Verificar seguridad/rate limit/CSP en `make` (`QA-07`, `INF-05`) + `USER-B-18` |
| **Complete web-based game** | Major | 2 | ✅ | Mergear `#177`, consola Chrome limpia (`QA-04`) y partida completa (`QA-05`) |
| **Remote players** (2+ PCs + reconexión) | Major | 2 | ⚠️ | **Obligatorio probar en ≥2 PCs reales** (`QA-05`) y corte/reconexión (`QA-06`) |
| **Multiplayer 3+** | Major | 2 | ✅ | Confirmar partida de 3–4 jugadores en `QA-05` |
| **ORM** (Prisma + PostgreSQL) | Minor | 1 | ✅ | ERD en Mermaid (`DB-12`) + explicación honesta de `Match`/`MatchPlayer` |
| **i18n** (EN / ES / IT + switcher) | Minor | 1 | ⚠️ | Pasada final de textos sin traducir y cambio en caliente (`FE-06`) |
| **Game customization** (ajustes, 3 mapas, power-ups) | Minor | 1 | ✅ | Mergear `#177` (opcional: miniaturas `map2`/`map3` en `LOBBY-F-05`) |
| **Spectator mode** | Minor | 1 | ✅ | Probar demo entrando a partida en curso desde amigos (`QA-11`) |
| **OAuth 2.0** (Google) | Minor | 1 | ✅ | Probar en PC de 42 por `localhost` y botón por IP (`QA-13`) |
| *Game stats & match history* | *Minor* | *0* | ❌ | *No se reclama (solo Feature oculta; sin persistencia de partidas)* |

---

## 🚀 Plan de cierre por fases (ruta mínima)

> El desglose completo por **Task ID** y los **grupos de trabajo por contexto** están en [[TASKS]].

### ⚡ Fase 0 — `README.md`, DOC y QA acelerados con IA (Copilot + revisión humana)
*Se puede arrancar **ya mismo**, incluso en paralelo a los últimos merges.*
* **Borrador completo de `README.md` con Copilot (`DOC-02`..`06`):** generar las 11 secciones obligatorias en inglés (con la línea 1 en cursiva `*This project has been created as part of the 42 curriculum by brivera, raperez-, enogueir, ozamora-.*`), leyendo el código real para que no mienta en ningún punto.
* **Piezas técnicas generables con IA (`DB-12`, `INF-01`, `INF-08`, `INF-12`):** diagrama ERD en Mermaid desde `backend/prisma/schema.prisma`, tabla de variables por servicio desde `.env.example` y `docker-compose*.yml`, versiones del toolchain y sección de certificados autofirmados.
* **Chequeos y plantillas asistidos por IA:**
  * Auditoría automática de claves i18n y strings literales en `frontend/src/` (`FE-06`).
  * Verificación rápida de `INF-06` (`postgres` en todo el repo) e `INF-09` (`.gitignore`).
  * Plantilla de checklist final `QA-10` (punto a punto de `SUBJECT.md` / `EVAL.md`) y borrador del guion de defensa + FAQ (`DOC-09`).
* **Edición humana obligatoria (los 4):** revisar cada párrafo de *Individual Contributions* (`DOC-06`), validar roles/metodología (`DOC-03`), confirmar que ningún dato del README contradice la app real y dominar las respuestas para la defensa.

### 🛠️ Fase 1 — Trámites Git y remates rápidos en paralelo (60–75 min, sin reparto fijo)
* **Git/GitHub:** mergear PR `#162` (`INF-17`) y PR `#177` (HUD/mapas); cerrar issue `#106` (resuelta por `#144`/`#153`); añadir enlace a GitHub Projects en `wiki/HOME.md` (`SHR-08`).
* **Backend / Infra:** `USER-B-18` (5 min), `AUTH-B-18` (si se mantiene), `INF-05` + `QA-07` sobre `make` (HTTPS/WSS, 429, cabeceras, CSP).
* **Frontend:** `CLEAN-01` (2FA comentado, `twoFactor*`, `createLobby`), `FE-04` (`ErrorBoundary`), `FE-06` (remate i18n en caliente), `FE-08` (responsive móvil/tablet), `LOBBY-F-05` (miniaturas `map2`/`map3`), primera pasada de `QA-04` con Nginx/CSP.
* **Realtime:** validar localmente `QA-06` (corte red/backend) + `LOBBY-B-05/07`, `RT-08`, `RT-F-02`.

### 🧪 Fase 2 — Sesión de QA integrada en 42 (≥2 PCs) + ensayo (60 min, los 4)
1. **Clon limpio y OAuth (`QA-13`, `INF-16`):** `git clone` en carpeta vacía → `.env` sin `changeme` → `make` (y 2.º `make` → *nothing to do*) → Google OAuth en `localhost` + comprobar botón por IP.
2. **Partida completa de validación (`QA-05`, `QA-06`, `QA-11`, `QA-04`, `QA-08`):** 4 cuentas en ≥2 PCs → chat global + invitación + partida hasta muerte súbita/fin + corte y reconexión de 1 jugador + entrada de 1 espectador en curso + consola Chrome limpia + chequeo visual `?debug=1`.
3. **Cierre documental (`README.md`, `QA-10`, `DOC-09`):** consolidar `README.md` editado, pasar `make allcheck` en verde y ensayo exprés de defensa (5–8 min) repartiendo qué explica cada miembro.

---

## ⚠️ Auditoría de riesgos técnicos (qué vigilar vs qué asumir)

### Riesgos reales de suspenso o pérdida de módulo
1. **`README.md` incompleto o sin cursiva inicial** → penalización directa en *README Verification*.
2. **Consola de Chrome con errores/warnings bajo Nginx + CSP (`AUTH-B-11` / `QA-04`)** → probar siempre con `make`, nunca solo con `make dev`.
3. **Secretos o `.env` en el repo (`EVAL.md` *Environment Variables*)** → suspenso inmediato; revisar `git status` y `INF-16` antes de entregar.
4. **No probar `Remote players` + `Multiplayer 3+` en ≥2 PCs reales (`QA-05`, `QA-06`)** → 4 pts Major en juego.
5. **Esquema Prisma (`backend/prisma/schema.prisma`):** aún contiene `Match`, `MatchPlayer` y `GameMode.TOURNAMENT` aunque no se guardan partidas. **No tocar el schema ahora** (rompería `stats` y `seed`), pero llevar consensuada la explicación honesta (*modelo preparado con seed; Game Stats no reclamado*).

### Atajos técnicos asumibles sin riesgo (explicándolos con honestidad en el README)
* `prisma db push` sin migraciones versionadas (`DB-05`/`DB-06`).
* Sin `@nestjs/config` (`CFG-01`) ni `@Public()` global (`AUTH-B-10`).
* Sin tests e2e (`DB-10`, `AUTH-B-12`, `RT-09`, `USER-B-10`, `QA-02`, `QA-03`): hay 358 unit tests en verde (`make allcheck`) y `git shortlog` equilibrado (140 / 130 / 58 / 43).
* Snapshot completo por sala a 20 Hz sin deltas (`GAME-B-20`).
* Chat global en memoria solo en sala (`CHAT-B-03`/`CHAT-F-03`) y bot estático `"1 vs Bot"` listado solo como *Feature* (nunca *Module*).
* Dejar fuera `GAME-B-25`, `GAME-F-27` y `SHR-09` (no afectan a ningún módulo).

---

## ⏳ Agenda rápida para decidir en equipo *(propuestas, aún no aplicadas en `TO-DO`)*

1. **Mergear ya `#162` y `#177`** y **cerrar issue `#106`** (ya resuelta en `#144` y `#153`).
2. **Recortes propuestos para cerrar hoy sin reescribir código:**
   * Dar `SHR-10` por cerrada tal cual (`PLAYER_HALF_SIZE = 0.3` ya está en `shared/src/overtime.ts` para back y demo).
   * Dar `GAME-F-19` por cerrada con lo ya alineado en `#151` y `(PR #177)` (sin `GAME-B-25`).
   * Absorber `INF-01/08/12` y `DB-12` dentro de `README.md`, y `QA-08`/`GAME-F-09`/`QA-10` dentro de la sesión de `QA-05`/`QA-13`.
   * Decidir `AUTH-B-18`: o se deriva `maxAge` en 10 min, o se quita `JWT_EXPIRES_IN` y queda fijo en `24h`.
3. **Descartes seguros propuestos (❌):**
   * `GAME-B-25`, `GAME-F-27`, `SHR-09` (sin Issue, PR ni commits → 0 impacto).
   * `GAME-F-11` (sin Issue, PR ni commits → opcional si `QA-06` funciona limpio).
   * `FE-07` (`#120`) y `QA-09` (`#121`): ya en Extras; si se confirman ❌, cerrar ambas issues como *not planned*.
4. **Decisión sobre rama `feat/f-game-assets` (issue `#156`, `brivera`):**
   * Tiene 5 commits de sprites/explosiones direccionales y decoración de mesas, y **modifica `GameScene.ts`** (conflicto seguro con PR `#177`).
   * **Opciones:** *(A)* tras mergear `#177`, `brivera` rebasa hoy y abre PR pequeña; o *(B)* se rescatan solo miniaturas (`LOBBY-F-05`) / logo (`FE-13`) y se aparcan los sprites direccionales para no retrasar el QA.
5. **Alinear texto antiguo:** corregir [[SET-UP]] (`wiki/SET-UP.md:246`) que aún menciona `AI-09` ("training dummy"), cuando el 30/11 se decidió mantener `"1 vs Bot"`.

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
| **HUD, mapas y espectador** | Stats de rivales se dejan como están; velocidad como niveles enteros `(PR #177)`; fullscreen en columna derecha (`#150`); zoom unificado (`#150`); vista neutra espectador (`#150`); mapas hasta `45×29` `(PR #177)`. |
| **Accesibilidad / i18n** | Navegación completa por teclado (`FE-07`, `QA-09`) en Extras (30/11). Revisión i18n (`FE-06`) al final, una sola pasada. |

---

## ✅ Hecho recientemente (20/11 – 04/12)

* **Juego (BE):** muerte súbita (`#109`), abandono y gracia de desconexión 30 s (`#116`), `/api/users/me/active-game` (`#124`), casos límite `GAME-B-08` (`#168`), defaults (`87f291e`, `efc1e0f`) — `raperez-`.
* **Juego (FE) y sprites:** muerte súbita en pantalla y demo (`#132`); modal confirmar abandono Sí/No, mecha unificada y sprites kawaii (`#151`) — `brivera`.
* **Espectador, auth, chat, HUD y mapas:** perfil/stats ocultas/usernames (`#115`), lobby partida activa + 404 + Rules demo (`#125`), estados carga/vacío/error + XSS chat (`#141`), vista espectador + fullscreen HUD + zoom (`#150`), password shared + errores chat (`#153`), `?redirect=` + 401 cleanup + QA auth (`#166`), y cuenta atrás `3-2-1-GO!`, velocidad por niveles, 3 arenas de distinto tamaño, terrenos unificados y cámara dinámica `(PR #177)` — `ozamora-`.
* **Backend e infra:** `lobby:left`/invitaciones/solo host (`#131`), `.mailmap` (`#127`), amistades cruzadas (`#135`), password shared + JWT 24 h (`#138`), limpieza schema + 2FA (`#140`, `#155`), formato error único + rate limit chat (`#144`), rate limit y headers Nginx (`#146`), sesión realtime por navegador (`#158`, con `ozamora-`), DNS resolver Nginx (`#160`), relink Makefile + `.env.example` limpio `(PR #162, con ozamora-)` — `enogueir`.
