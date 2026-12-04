# `ft_transcendence` — Guía de pendientes

> **Revisión de `main` (hasta `8f0846d`)** contrastada con `TO-DO`, PRs mergeados (hasta #168), PRs abiertos (`#162`, `#177` — contados como ✅), ramas activas (`feat/f-game-assets`) e issues (hasta #176) · **04/12/2026** · Incluye la revisión del juego del 27/11 (`TASKS`, Bloque 6 del [[TO-DO]]).

**Leyenda:**
* 🔴 **Bloqueante** (suspende o hace perder un módulo)
* 🟠 **Importante para la defensa**
* 🟢 **Pulido**
* 🔵 **Futuro / Extra**
* ⚠️ **Dependencia con otra capa**
* ◆ **Decisión de equipo**
* ⏳ **Por decidir**
* ⏸️ **En espera**
* 🔍 **Falta probarlo**
* ❌ **Descartado**
* ✅ **Hecho**

---

## ◆ Decisiones de equipo

| Tema | Decisión |
| :--- | :------- |
| **Chat (Major *User interaction*)** | Chat global, sin guardar en BD, solo en la sala (no en la partida). Bloquear no oculta los mensajes del chat global: es público. |
| **Fin de partida por tiempo** | **Muerte súbita:** al llegar a `0` los muros se cierran en espiral hacia el centro, una casilla cada 250 ms tras 1 s de aviso. Si mueren todos a la vez, empate. **Hecho (`#109`).** |
| **Duración y valores** | Partida de **90 s**, alcance inicial **1**, **35 %** de power-ups por caja. |
| **Movimiento** | Sin diagonales; gana la última tecla pulsada. **Hecho (`#107`).** |
| **Sesiones** | Una sesión en tiempo real por navegador (`sid` en JWT), compartida entre pestañas; otro navegador toma el relevo (`SessionReplacedOverlay`). **Hecho (`#158`).** |
| **2FA** | **Descartado.** Columnas y contrato en `shared`/mapper eliminados (`#155`); falta borrar código comentado y claves `twoFactor*` (`CLEAN-01`). |
| **Rate limit y cabeceras de seguridad** | En **Nginx**, no en NestJS. **Hecho (`#146`).** |
| **Errores de login/registro** | Se queda como está: `409` (duplicado) y `401` genérico. |
| **Formato de errores** | Uno solo para HTTP y sockets. **Hecho (`#144`)**, chat en front **hecho (`#153`)**. |
| **Migraciones** | No se usan: seguimos con `db push`. Tras borrar columnas o tablas: `make fclean && make`. |
| **Bonus** | **OAuth** sustituye a *Game stats* como 5.º minor. No queda módulo de reserva: si falla un bonus, bajamos a 18. |
| **OAuth en la corrección** | Se enseña en el PC que corre el servidor, por `localhost` (Google no acepta IPs como *redirect URI*). |
| **Estadísticas** | No se reclaman. El enlace está oculto. |
| **Práctica** | El bot se queda quieto; en la UI se mantiene **"1 vs Bot"** (decisión 30/11: `AI-09` descartada ❌). No se reclama AI Opponent. |
| **Logros** | Eliminados del schema y del seed (`#140`). |
| **Contraseña** | 8–128 caracteres, al menos una letra y un número, en `shared`. Backend (`#138`) y front (`#153`) **hechos**. |
| **Design system** | No se reclama (está hecho sobre `shadcn`). |
| **Demo = juego** *(27/11)* | La demo de Rules usa la misma lógica que el servidor, sacada a `shared`. |
| **Stats como niveles** *(27/11)* | Velocidad, bombas y alcance se muestran como 1, 2, 3… (+1 por power-up). **Hecho (`(PR #177)`).** |
| **Stats de rivales** *(27/11)* | Se deja como está: solo se ven tus stats. |
| **Fullscreen** *(27/11)* | Todos los jugadores en una columna a la derecha. **Hecho (`#150`).** |
| **Tiempos en `shared`** *(27/11)* | ⏳ Consultar con el equipo. `PLAYER_HALF_SIZE` se mueve sí o sí. |
| **Tamaño de mapas** *(27/11)* | Cualquier tamaño dentro de `MAP_LIMITS` (`3..45` × `3..29` en `shared`). **Hecho (`(PR #177)`).** |
| **Accesibilidad / teclado** *(30/11)* | No se considera necesaria la navegación completa por teclado; `FE-07` y `QA-09` pasan a Extras. |

---

## 1. Documentación y entrega

* 🔴 **README completo (`DOC-02`…`06`)** — *los 4, al final.* En inglés, con la primera línea en cursiva: `*This project has been created as part of the 42 curriculum by ...*`.
  * **Secciones obligatorias:** descripción; instrucciones y prerrequisitos; recursos y uso de IA; roles (PO, PM, Tech Lead, Devs); metodología y herramientas; stack justificado; esquema de BD (ERD, `DB-12`); features por persona; módulos con puntos y justificación; contribuciones individuales.
* 🟠 **Que el README cuente lo que hay de verdad:** snapshot completo por sala a 20 Hz (no deltas); chat global solo en tiempo real y solo en la sala; muñeco de práctica y estadísticas como features, no módulos; OAuth demostrado en `localhost`; `db push` sin migraciones; rate limit y cabeceras en Nginx.
* 🟢 **ERD en Mermaid (`DB-12`)** — `enogueir`, después de quitar las columnas de 2FA (`DB-13`).
* 🟢 **Documentar versiones, variables por servicio y certificados (`INF-01`, `INF-08`, `INF-12`)** — `enogueir`.
* 🟢 **Ensayo de la defensa (`DOC-09`)** — *los 4.* Incluir en el FAQ por qué OAuth se enseña en `localhost`.

---

## 2. Frontend

### Sesión, formularios y limpieza
* ✅ **Regla de contraseña en el front (`FE-12`)** — `ozamora-` (PR `#153`, closes `#114`).
* ✅ **Errores del chat (`CHAT-F-07`)** — `ozamora-` (PR `#153`, closes `#152`).
* ✅ **Redirección, sesión expirada y QA auth (`AUTH-F-06`, `AUTH-F-07`, `AUTH-F-08`)** — `ozamora-` (PR `#166`, closes `#163`, `#164`, `#165`).
* ❌ **Renombrar *"1 vs Bot"* a *"muñeco de entrenamiento"* (`AI-09`)** — *descartada el 30/11 en [[TO-DO]]; se mantiene "1 vs Bot" en la UI.*
* 🟠 **i18n:** buscar textos sin traducir y probar el cambio en caliente en todas las vistas (`FE-06`, dejar para el final) — `ozamora-`, `brivera`. 🔍
* 🟢 **Limpieza (`CLEAN-01`)** — `ozamora-`: `twoFaEnabled` en `shared` y mapper ya quitado en `#155` (`enogueir`); falta código comentado de 2FA en `ProfilePagePrivate.tsx`, claves `twoFactor*` en `locales/*/profile.ts` y `createLobby` sin uso en `useLobbyStore.ts`.
* ✅ **Overlay de sesión reemplazada (`AUTH-B-15`, `RT-05`)** — `enogueir`, `ozamora-` (PR `#158`, closes `#157`): solo con otro navegador, sincronizado entre pestañas.

### Partida
* ✅ **Confirmación al abandonar (`GAME-F-17`) y mecha de demo unificada (`GAME-F-18`)** — `brivera` (PR `#151`, closes `#133`).
* 🟢 **Overlay de *"reconectando…"* (`GAME-F-11`)** — `raperez-`.

### Revisión del juego (27/11)
* 🟠 **Demo igual que el juego (`GAME-F-19`):** terminar de migrar a la lógica pura de `shared` (en `#151` se arregló hitbox `0.3`, mecha y power-up de velocidad; en `(PR #177)` se alineó `demoMap` y niveles de velocidad). ⚠️ *Necesita `GAME-B-25`.*
* ✅ **Canvas y cámara para cualquier mapa + `demoMap` en `shared` (`GAME-F-20`)** — `ozamora-` `(PR #177, issue #176)`.
* ✅ **Bug del espectador (`SPEC-F-04`)** — `ozamora-` (PR `#150`, closes `#147`).
* ✅ **Animación 3, 2, 1, GO!** al empezar (`GAME-F-23`) — `ozamora-` `(PR #177, issue #169)`.
* ✅ **HUD con niveles 1, 2, 3…** (`GAME-F-24`) — `ozamora-` `(PR #177, issue #171)`.
* ✅ **Fullscreen con los jugadores en una columna a la derecha** (`GAME-F-25`) — `ozamora-` (PR `#150`, closes `#148`).
* ✅ **Botón para quitar el zoom** y ver el mapa entero (`GAME-F-26`) — `ozamora-` (PR `#150`, closes `#149`).
* ✅ **Player kawaii (`GAME-F-21`)** — `brivera` (PR `#151`). _Rama activa sin PR `feat/f-game-assets` (issue `#156`) añade sprites direccionales, explosiones direccionales y decoración de mesas._
* ✅ **Borde como en la demo (`GAME-F-22`)** — `ozamora-` `(PR #177, issue #175)`.
* 🟢 **Fotos de cada mapa en el lobby (`LOBBY-F-05`)** — `brivera` (🟡 issue `#156` / rama `feat/f-game-assets` sin PR). *Nombre y tamaños de los 3 mapas ya corregidos por `ozamora-` en `(PR #177)`.*
* ⏸️ **Corrección de movimiento** (predicción y reconciliación, `GAME-F-27`). *En espera del asset.*

### Pulido
* 🟢 **Error boundary** (`FE-04`), **logo en una línea** (`FE-13`, 🟡 issue `#156`), estados de carga (`FE-05` 🔍) y responsive (`FE-08` 🔍) — `brivera`.
* 🔵 **Teclado en drawer y dropdown** (`FE-07`, issue `#120`) — `ozamora-`. *Movido a Extras (decisión 30/11).*

---

## 3. Backend: el juego

* ✅ **Casos límite (`GAME-B-08`)** — `raperez-` (PR `#168`, closes `#167`).
* 🟠 **Lógica del motor en `shared` (`GAME-B-25`)**: movimiento, colisiones, explosiones y power-ups como funciones puras para el motor y la demo. *Sin asignar.*
* ✅ **Stats como niveles en el snapshot (`GAME-B-21`)** — `ozamora-` `(PR #177, issue #170)`.
* ✅ **Mapas de cualquier tamaño (`GAME-B-22`, `MAP_LIMITS` 45×29), 3 mapas de tamaños distintos (`GAME-B-23`) y terrenos/símbolos unificados (`GAME-B-24`)** — `ozamora-` `(PR #177, issues #172, #173, #174)`.

---

## 4. Backend: resto

* 🟠 **Constantes y tiempos en `shared` (`SHR-09`)** ⏳ *consultar con el equipo*: cuentas atrás, gracias de desconexión, cooldown del chat, avisos, toasts y los límites que front y back repiten (chat 500, jugadores 2–4, ajustes del lobby, email, avatar, contraseña).
* 🟠 **`PLAYER_HALF_SIZE` en su propio archivo de `shared` (`SHR-10`)** — obligatorio (la demo ya lo importa desde `shared/src/overtime.ts` en `#151`; falta moverlo a archivo propio y limpiar `COLLISION_EPSILON`).
* ✅ **Control de sesión (`AUTH-B-15`, `RT-05`)** — `enogueir`, `ozamora-` (PR `#158`, closes `#157`).
* ✅ **Columnas de 2FA fuera del schema, seed, mapper y `shared` (`DB-13`)** — `enogueir` (PR `#155`, closes `#154`). ⚠️ *Tras el pull: `make clean-db && make`.*
* 🟢 **Cookie atada a `JWT_EXPIRES_IN` (`AUTH-B-18`)** y **`MaxLength` del username en `UpdateProfileDto` (`USER-B-18`)** — `enogueir`.
* 🔍 **Probar con dos cuentas:** desconexión en sala (`LOBBY-B-05`), invitaciones (`LOBBY-B-07`), reconexión y F5 en el lobby (`RT-08`, `RT-F-02`) — `raperez-`.

---

## 5. Infraestructura y QA

* ✅ **Rate limit y cabeceras en Nginx (`AUTH-B-11`)** — `enogueir` (PR `#146`, closes `#145`). 🔍 *Confirmar con `make` en `QA-07`.*
* ✅ **Nginx re-resuelve `backend` y `frontend` tras rebuild (`INF-18`)** — `enogueir` (PR `#160`, closes `#159`).
* ✅ **Relink del Makefile (`INF-17`)** — `enogueir`, `ozamora-` `(PR #162, issue #161)`: el segundo `make` seguido no hace nada (y limpia 42/GitHub/2FA de `.env.example`).
* 🟠 **`.env` propio sin `changeme` (`INF-16`)** — *los 4, cada uno en su PC.* Contraseña de Postgres y claves de Google con callback `https://localhost:8443/...`.
* 🟠 **Prueba en 42 (`QA-13`)** — *los 4:* `git clone` en una carpeta vacía y `make` en un PC limpio; Google por `localhost` en ese PC; desde otro PC por IP, el botón de Google no rompe nada.
* 🟠 **`QA-04`:** consola de Chrome limpia en lobby, juego y Rules — `brivera`.
* 🟠 **`QA-05`:** partida de 4 jugadores desde al menos 2 PCs, hasta el final — `brivera`.
* 🟠 **`QA-06`:** reconexión cortando la red o el backend — `raperez-`.
* 🟠 **`QA-07`:** revisión de seguridad — `enogueir` (desbloqueada con `AUTH-B-11` ✅ `#146`).
* 🟢 **QA finales:** `QA-08` rendimiento y `QA-11` demo de espectador (`brivera`), `QA-10` checklist final (*los 4*). *(`QA-09` accesibilidad pasa a Extras, 30/11).*
* 🟢 **Infraestructura final:** HTTPS y WSS con `curl` (`INF-05`), nombre único del servicio de BD (`INF-06`) y auditoría de `.gitignore` (`INF-09`) — `enogueir`.

---

## 6. Futuro / Extra

* 🔵 **Guardar partidas, XP, historial y leaderboard**, y volver a enseñar Estadísticas (`GAME-B-13`, `STAT-B-03/04`, `STAT-F-01..03`). *Solo si sobra tiempo.*
* 🔵 **Túnel con dominio fijo** para que Google funcione desde cualquier PC (`INF-14`).
* 🔵 **Notificaciones globales con toasts** para invitaciones y solicitudes fuera del lobby (`NOTIF-F-01`).
* ❌ **Descartado:** 2FA, torneos, logros, chat avanzado, Public API, IA del bot, migraciones de Prisma, deltas en vez del snapshot completo.

---

## ✅ Hecho desde el 20/11

* **Juego:** muerte súbita en espiral (`#109`), abandono con gracia de desconexión y reconexión (`#116`), "mi partida activa" `GET /api/users/me/active-game` (`#124`), casos límite de explosiones/motor (`GAME-B-08`, `#168`), ajustes de movimiento y valores por defecto (`87f291e`, `efc1e0f`) — `raperez-`.
* **Muerte súbita, modal de salida y sprites:** muerte súbita en pantalla con banners, reloj `+MM:SS` y espiral en la demo (`#132`); confirmación de abandono Sí/No, mecha unificada y sprites kawaii (`#151`) — `brivera`.
* **Espectador, auth, chat, HUD y mapas:** partida en curso con "Ir a partida" (`#125`), bug del perfil tras renombrar, Estadísticas ocultas y validación de username (`#115`), banner de "conectando a partida", estados de carga/vacío/error y test de XSS del chat (`#141`), vista neutra de espectador + fullscreen HUD + botón de zoom (`#150`), validación de contraseña compartida + avisos de error del chat (`#153`), `?redirect=` + sesión expirada 401 + checklist manual `AUTH-F-08` (`#166`), y cuenta atrás 3-2-1-GO!, niveles enteros de velocidad, 3 mapas de distinto tamaño, terrenos unificados y cámara dinámica (`(PR #177)`) — `ozamora-`.
* **Cerradas al revisar el código (27/11):** validación y errores de WS (`RT-06`, `RT-07`), transferencia de host sin kick (`LOBBY-B-04`), el eliminado sigue viendo la partida (`SPEC-B-04`) y render del juego (`GAME-F-01..05`, la prueba final sigue en `QA-05`).
* **Backend e infra:** `lobby:left`, invitaciones sin mayúsculas y solo el host lanza la privada (`#131`), `.mailmap` (`#127`), solicitudes de amistad cruzadas (`#135`), regla de contraseña en `shared` y JWT a 24 h (`#138`), modelos sin uso y columnas 2FA fuera del schema/seed/shared (`#140`, `#155`), formato de error único y rate limit del chat (`#144`), rate limit y cabeceras en Nginx (`#146`), una sesión realtime por navegador compartida entre pestañas (`#158`, con `ozamora-`), re-resolución DNS de Nginx (`#160`) y fix de relink del Makefile + limpieza `.env.example` (`(PR #162)`, con `ozamora-`) — `enogueir`.

---

## Estado de los módulos reclamados (14 + 5)

| Módulo | Tipo | Estado | Qué falta |
| :----- | :--- | :----: | :-------- |
| **Frameworks** | Major | ✅ | — |
| **WebSockets** | Major | ✅ | Explicar con honestidad el snapshot completo en el README |
| **User interaction** | Major | ✅ | Confirmar `LOBBY-B-05/07` y `QA-05` |
| **User management** | Major | ✅ | `QA-07` (seguridad) |
| **Complete game** | Major | ✅ | Confirmar `QA-04` / `QA-05` |
| **Remote players** | Major | ⚠️ | Probar reconexión (`QA-06`) y partida en 2+ PCs (`QA-05`) |
| **Multiplayer 3+** | Major | ✅ | Confirmarlo en `QA-05` |
| **ORM** | Minor | ✅ | ERD en Mermaid (`DB-12`) para el README |
| **i18n** | Minor | ⚠️ | Revisar textos sin traducir (`FE-06`) al cierre |
| **Game customization** | Minor | ✅ | — |
| **Spectator** | Minor | ✅ | Demo y verificación final (`QA-11`) |
| **OAuth** | Minor | ✅ | Probarlo en 42 (`QA-13`) |
| **Game stats** | Minor | ❌ *(no se reclama)* | Pasa a extra |

---

## Orden recomendado

1. **Merge de PRs abiertos:** `#162` (`INF-17`) y `#177` (`GAME-B-21..24`, `GAME-F-20/22/23/24`), y cerrar issue `#106` (ya resuelta).
2. **Seguridad y limpieza rápida:** `QA-07`, `CLEAN-01`, `USER-B-18`, `AUTH-B-18`, `FE-04`.
3. **Decidir en equipo sobre Bloque 6 pendiente:** `SHR-09`, `SHR-10`, `GAME-B-25` → `GAME-F-19`, `GAME-F-27`, y mergear/cerrar `feat/f-game-assets` (`#156`, `LOBBY-F-05`, `FE-13`).
4. **QA en 42:** `QA-13`, `QA-04`, `QA-05`, `QA-06`, `QA-11`, `FE-06`, `QA-08`, `QA-10`.
5. **Entrega final:** `DB-12`, `INF-01/05/06/08/09/12`, README completo entre los 4 (`DOC-02..06`) y ensayo de la defensa (`DOC-09`).
6. **Extras:** solo si sobra tiempo.

> *Nota: revisión hecha leyendo el código, los PRs (abiertos y mergeados), las issues y `git log` a 04/12/2026.*
