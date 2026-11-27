# `ft_transcendence` — Guía de pendientes

> **Revisión de `main` (hasta `efc1e0f`)** contrastada con `TO-DO`, PRs (hasta #146) e issues (hasta #145) · **27/11/2026** · Incluye la revisión del juego del 27/11 (`TASKS`, Bloque 6 del [[TO-DO]]).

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
| **Sesiones** | ⏳ *En discusión:* varias pestañas sí, pero no dos navegadores/PCs a la vez. |
| **2FA** | **Descartado.** Se borra el código comentado, las traducciones y las columnas. |
| **Rate limit y cabeceras de seguridad** | En **Nginx**, no en NestJS (PR `#146` en revisión). |
| **Errores de login/registro** | Se queda como está: `409` (duplicado) y `401` genérico. |
| **Formato de errores** | Uno solo para HTTP y sockets. **Hecho (`#144`).** |
| **Migraciones** | No se usan: seguimos con `db push`. Tras borrar columnas o tablas: `make fclean && make`. |
| **Bonus** | **OAuth** sustituye a *Game stats* como 5.º minor. No queda módulo de reserva: si falla un bonus, bajamos a 18. |
| **OAuth en la corrección** | Se enseña en el PC que corre el servidor, por `localhost` (Google no acepta IPs como *redirect URI*). |
| **Estadísticas** | No se reclaman. El enlace está oculto. |
| **Práctica** | El bot se queda quieto: se presenta como *"muñeco de entrenamiento"*. |
| **Logros** | Eliminados del schema y del seed (`#140`). |
| **Contraseña** | 8–128 caracteres, al menos una letra y un número, en `shared`. Backend hecho (`#138`); falta el front. |
| **Design system** | No se reclama (está hecho sobre `shadcn`). |
| **Demo = juego** *(27/11)* | La demo de Rules usa la misma lógica que el servidor, sacada a `shared`. |
| **Stats como niveles** *(27/11)* | Velocidad, bombas y alcance se muestran como 1, 2, 3… (+1 por power-up). |
| **Stats de rivales** *(27/11)* | Se deja como está: solo se ven tus stats. |
| **Fullscreen** *(27/11)* | Todos los jugadores en una columna a la derecha. |
| **Tiempos en `shared`** *(27/11)* | ⏳ Consultar con el equipo. `PLAYER_HALF_SIZE` se mueve sí o sí. |
| **Tamaño de mapas** *(27/11)* | Cualquier tamaño, con un máximo ⏳ por decidir. |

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
* 🟠 **Regla de contraseña en el front (`FE-12`)** — `ozamora-`. `validateNewPassword()` solo mira la longitud: usar `isValidPasswordFormat` de `shared` (letra + número). Cerrar la issue `#114`.
* 🟠 **Errores del chat (`CHAT-F-07`)** — `ozamora-`. El socket `/chat` no escucha `exception`, así que el rate limit y los mensajes inválidos fallan en silencio.
* 🟠 **Redirección y sesión expirada:** `?redirect=` tras el login (`AUTH-F-06`) y sesión expirada que vuelve al login limpio (`AUTH-F-07`) — `brivera`. 🔍
* 🟠 **Renombrar *"1 vs Bot"* a *"muñeco de entrenamiento"* en EN/ES/IT (`AI-09`)** — `brivera`.
* 🟠 **i18n:** buscar textos sin traducir y probar el cambio en caliente en todas las vistas (`FE-06`) — `ozamora-`. 🔍
* 🟢 **Limpieza (`CLEAN-01`)** — `ozamora-`: código comentado de 2FA en `ProfilePagePrivate.tsx`, claves `twoFactor*`, `twoFaEnabled` en `shared` y mapper (con `enogueir`, `DB-13`) y `createLobby` sin uso.
* 🟠 **Overlay de sesión reemplazada:** solo con otro navegador, nunca con otra pestaña. ⏳ ⚠️ *Depende de `AUTH-B-15`.*

### Partida
* 🟠 **Confirmación al abandonar:** "¿Abandonar partida? Sí / No", también al cerrar sesión en mitad de una partida (`GAME-F-17`, issue `#133`) — `brivera`.
* 🟢 **Overlay de *"reconectando…"* (`GAME-F-11`)** — `raperez-`.

### Revisión del juego (27/11, sin asignar)
* 🟠 **Demo igual que el juego (`GAME-F-19`, `GAME-F-20`):** misma física, colisiones y mapa real. Hoy en la demo **el power-up de velocidad no hace nada**, la hitbox es 0.4 (el servidor usa 0.3) y no hay cadenas de bombas. ⚠️ *Necesita `GAME-B-25`.*
* 🟠 **Bug del espectador (`SPEC-F-04`):** no ve TopBar, Salir ni Fullscreen. Afecta al bonus *Spectator*.
* 🟢 **Animación 3, 2, 1** al empezar (`GAME-F-23`).
* 🟢 **HUD con niveles 1, 2, 3…** (`GAME-F-24`). ⚠️ *Necesita `GAME-B-21`.*
* 🟢 **Fullscreen con los jugadores en una columna a la derecha** (`GAME-F-25`).
* 🟢 **Botón para quitar el zoom** y ver el mapa entero (`GAME-F-26`).
* 🟢 **Player kawaii:** cabezón, ojos grandes, mofletes, más cuadrado (`GAME-F-21`).
* 🟢 **Borde como en la demo** (`GAME-F-22`). ⚠️ *Necesita `GAME-B-24`.*
* 🟢 **Fotos de cada mapa en el lobby** y nombre correcto de map3 (`LOBBY-F-05`). ⚠️ *Necesita `GAME-B-23`.*
* ⏸️ **Corrección de movimiento** (predicción y reconciliación, `GAME-F-27`). *En espera del asset.*

### Pulido
* 🟢 **Error boundary** (`FE-04`), **logo en una línea** (`FE-13`), estados de carga (`FE-05`) y responsive (`FE-08`) — `brivera`.
* 🟢 **Teclado en drawer y dropdown** (`FE-07`, issue `#120`) — `ozamora-`. 🔍

---

## 3. Backend: el juego

* 🟠 **Casos límite:** bomba bajo el jugador, doble explosión, jugador atrapado (`GAME-B-08`) — `raperez-`.
* 🟠 **Lógica del motor en `shared` (`GAME-B-25`)**: movimiento, colisiones, explosiones y power-ups como funciones puras para el motor y la demo. *Sin asignar.*
* 🟢 **Stats como niveles en el snapshot (`GAME-B-21`).** *Sin asignar.*
* 🟢 **Mapas de cualquier tamaño (`GAME-B-22`)** con un máximo ⏳ por decidir, **3 mapas de tamaños distintos (`GAME-B-23`)** y **símbolo nuevo para el borde (`GAME-B-24`)**. *Sin asignar.*

---

## 4. Backend: resto

* 🟠 **Constantes y tiempos en `shared` (`SHR-09`)** ⏳ *consultar con el equipo*: cuentas atrás, gracias de desconexión, cooldown del chat, avisos, toasts y los límites que front y back repiten (chat 500, jugadores 2–4, ajustes del lobby, email, avatar, contraseña).
* 🟠 **`PLAYER_HALF_SIZE` en su propio archivo de `shared` (`SHR-10`)** — obligatorio. Hoy la demo usa 0.4 y el servidor 0.3.
* 🟠 **Control de sesión:** un navegador, varias pestañas (`AUTH-B-15`, `RT-05`) — `enogueir`. ⏳ *En discusión.*
* 🟢 **Columnas de 2FA fuera del schema y del seed (`DB-13`)** — `enogueir`, con `CLEAN-01`. ⚠️ *Avisar a todos: `make fclean && make` tras el pull.*
* 🟢 **Cookie atada a `JWT_EXPIRES_IN` (`AUTH-B-18`)** y **`MaxLength` del username en `UpdateProfileDto` (`USER-B-18`)**.
* 🔍 **Probar con dos cuentas:** desconexión en sala (`LOBBY-B-05`), invitaciones (`LOBBY-B-07`), reconexión y F5 en el lobby (`RT-08`, `RT-F-02`) — `raperez-`.

---

## 5. Infraestructura y QA

* 🟠 **Rate limit y cabeceras en Nginx (`AUTH-B-11`)** — `enogueir`. PR `#146` abierta: revisarla y probarla con `make` (en `make dev` no hay Nginx), CSP vista por vista.
* 🟠 **`.env` propio sin `changeme` (`INF-16`)** — *los 4, cada uno en su PC.* Contraseña de Postgres, claves de 42 y GitHub, y callbacks con `https://localhost:8443/...`.
* 🟢 **Relink del Makefile (`INF-17`):** el segundo `make` seguido no debe hacer nada.
* 🟠 **Prueba en 42 (`QA-13`)** — *los 4:* `git clone` en una carpeta vacía y `make` en un PC limpio; Google por `localhost` en ese PC; desde otro PC por IP, el botón de Google no rompe nada.
* 🟠 **`QA-04`:** consola de Chrome limpia en lobby, juego y Rules — `brivera`.
* 🟠 **`QA-05`:** partida de 4 jugadores desde al menos 2 PCs, hasta el final — `brivera`.
* 🟠 **`QA-06`:** reconexión cortando la red o el backend — `raperez-`.
* 🟠 **`QA-07`:** revisión de seguridad — `enogueir`, después de `AUTH-B-11`.
* 🟢 **QA finales:** `QA-08` rendimiento y `QA-11` demo de espectador (`brivera`), `QA-09` accesibilidad (`ozamora-`, issue `#121`), `QA-10` checklist final (*los 4*).
* 🟢 **Infraestructura final:** HTTPS y WSS con `curl` (`INF-05`), nombre único del servicio de BD (`INF-06`) y auditoría de `.gitignore` (`INF-09`) — `enogueir`.

---

## 6. Futuro / Extra

* 🔵 **Guardar partidas, XP, historial y leaderboard**, y volver a enseñar Estadísticas (`GAME-B-13`, `STAT-B-03/04`, `STAT-F-01..03`). *Solo si sobra tiempo.*
* 🔵 **Túnel con dominio fijo** para que Google funcione desde cualquier PC (`INF-14`).
* 🔵 **Notificaciones globales con toasts** para invitaciones y solicitudes fuera del lobby (`NOTIF-F-01`).
* ❌ **Descartado:** 2FA, torneos, logros, chat avanzado, Public API, IA del bot, migraciones de Prisma, deltas en vez del snapshot completo.

---

## ✅ Hecho desde el 20/11

* **Juego:** muerte súbita en espiral (`#109`), abandono con gracia de desconexión y reconexión (`#116`), "mi partida activa" `GET /api/users/me/active-game` (`#124`), ajustes de movimiento y valores por defecto (`87f291e`, `efc1e0f`) — `raperez-`.
* **Muerte súbita en pantalla** con banners, reloj `+MM:SS` y la misma espiral en la demo (`#132`); HUD fullscreen con paneles laterales — `brivera`.
* **Lobby y perfil:** partida en curso con "Ir a partida" (`#125`), bug del perfil tras renombrar, Estadísticas ocultas y validación de username (`#115`), banner de "conectando a partida", estados de carga/vacío/error y test de XSS del chat (`#141`), página 404 y Rules con demo jugable (`#125`) — `ozamora-`.
* **Cerradas al revisar el código (27/11):** validación y errores de WS (`RT-06`, `RT-07`), transferencia de host sin kick (`LOBBY-B-04`), el eliminado sigue viendo la partida (`SPEC-B-04`) y render del juego (`GAME-F-01..05`, la prueba final sigue en `QA-05`).
* **Backend:** `lobby:left`, invitaciones sin mayúsculas y solo el host lanza la privada (`#131`), `.mailmap` (`#127`), solicitudes de amistad cruzadas (`#135`), regla de contraseña en `shared` y JWT a 24 h (`#138`), modelos sin uso fuera del schema (`#140`), formato de error único y rate limit del chat (`#144`) — `enogueir`.

---

## Estado de los módulos reclamados (14 + 5)

| Módulo | Tipo | Estado | Qué falta |
| :----- | :--- | :----: | :-------- |
| **Frameworks** | Major | ✅ | — |
| **WebSockets** | Major | ✅ | Explicar con honestidad el snapshot completo |
| **User interaction** | Major | ✅ | Avisos de error del chat (`CHAT-F-07`) |
| **User management** | Major | ✅ | Regla de contraseña en el front (`FE-12`) |
| **Complete game** | Major | ✅ | Pulido del Bloque 6; confirmación al abandonar (`GAME-F-17`) |
| **Remote players** | Major | ⚠️ | Probar reconexión (`QA-06`) y partida en 2+ PCs (`QA-05`) |
| **Multiplayer 3+** | Major | ✅ | Confirmarlo en `QA-05` |
| **ORM** | Minor | ✅ | — |
| **i18n** | Minor | ⚠️ | Revisar textos sin traducir |
| **Game customization** | Minor | ✅ | — |
| **Spectator** | Minor | ⚠️ | Bug sin HUD ni botón de salir (`SPEC-F-04`) y demo (`QA-11`) |
| **OAuth** | Minor | ✅ | Probarlo en 42 (`QA-13`) |
| **Game stats** | Minor | ❌ *(no se reclama)* | Pasa a extra |

---

## Orden recomendado

1. **Bugs que afectan a módulos:** `SPEC-F-04` (spectator), `FE-12`, `CHAT-F-07`, `GAME-F-17`.
2. **Cerrar seguridad:** revisar y mergear `#146` (`AUTH-B-11`), luego `QA-07`.
3. **Base del Bloque 6:** `SHR-09` (tras hablarlo) y `SHR-10`.
4. **Demo = juego:** `GAME-B-25` → `GAME-F-19` / `GAME-F-20`.
5. **Niveles y mapas:** `GAME-B-21` → `GAME-F-24`; `GAME-B-22/23/24` → `GAME-F-22`, `LOBBY-F-05`.
6. **Pulido visual en paralelo:** `GAME-F-21`, `GAME-F-23`, `GAME-F-25`, `GAME-F-26`, `INF-17`.
7. **Limpieza:** `DB-13` (2FA) + `CLEAN-01` *(avisar del `make fclean`)*.
8. **QA en 42:** `QA-13`, luego `QA-04`, `QA-05`, `QA-06`.
9. **Entrega final:** README entre los 4 y ensayo de la defensa.
10. **Extras:** solo si sobra tiempo.

> *Nota: revisión hecha leyendo el código, los PRs y las issues; no se ejecutaron tests ni el typecheck en local.*
