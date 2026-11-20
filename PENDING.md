# `ft_transcendence` — Guía de pendientes

> **Revisión de `main` (hasta `6f489e8`)** contrastada con `SUBJECT`, `EVAL`, `SET-UP` y `TO-DO` · **20/11/2026** · Incluye las decisiones de equipo tomadas hoy.

**Leyenda:**
* 🔴 **Bloqueante** (suspende o hace perder un módulo)
* 🟠 **Importante para la defensa**
* 🟢 **Pulido**
* 🔵 **Futuro / Extra**
* ⚠️ **Dependencia con otra capa**
* ◆ **Decisión de equipo**
* 🔍 **Falta probarlo**
* ❌ **Descartado**
* ✅ **Hecho**

---

## ◆ Decisiones de equipo

| Tema                                    | Decisión                                                                                                                                    |
| :-------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------ |
| **Chat (Major *User interaction*)**     | Chat global, sin guardar en BD, solo en la sala (no en la partida). Bloquear no oculta los mensajes del chat global: es público.            |
| **Fin de partida por tiempo**           | **Muerte súbita:** al llegar a `0` los muros se cierran hacia el centro, anillo a anillo, uno cada 3–4 s. Si mueren todos a la vez, empate. |
| **Movimiento**                          | Sin diagonales; gana la última tecla pulsada. **Hecho (`#107`).**                                                                           |
| **Sesiones**                            | *En discusión:* varias pestañas sí, pero no dos navegadores/PCs a la vez.                                                                   |
| **2FA**                                 | **Descartado.** Se borra el código comentado, las traducciones y las columnas.                                                              |
| **Rate limit y cabeceras de seguridad** | En **Nginx**, no en NestJS.                                                                                                                 |
| **Errores de login/registro**           | Se queda como está: `409` (duplicado) y `401` genérico.                                                                                     |
| **Migraciones**                         | No se usan: seguimos con `db push`. Tras borrar columnas o tablas: `make fclean && make`.                                                   |
| **Bonus**                               | **OAuth** sustituye a *Game stats* como 5.º minor. No queda módulo de reserva: si falla un bonus, bajamos a 18.                             |
| **OAuth en la corrección**              | Se enseña en el PC que corre el servidor, por `localhost` (Google no acepta IPs como *redirect URI*).                                       |
| **Estadísticas**                        | No se reclaman. Se oculta el enlace a la página.                                                                                            |
| **Práctica**                            | El bot se queda quieto: se presenta como *"muñeco de entrenamiento"*.                                                                       |
| **Logros**                              | Se eliminan del schema y del seed.                                                                                                          |
| **Contraseña**                          | 8–128 caracteres, al menos una letra y un número, en back y en front.                                                                       |
| **Design system**                       | No se reclama (está hecho sobre `shadcn`).                                                                                                  |

---

## 1. Documentación y entrega

* 🔴 **README completo (`DOC-02`…`06`)** — *los 4, al final.* En inglés, con la primera línea en cursiva: `*This project has been created as part of the 42 curriculum by ...*`.
  * **Secciones obligatorias:**
    * Descripción;
    * Instrucciones y prerrequisitos;
    * Recursos y uso de IA;
    * Roles (PO, PM, Tech Lead, Devs);
    * Metodología y herramientas;
    * Stack justificado;
    * Esquema de BD (ERD, `DB-12`);
    * Features por persona;
    * Módulos con puntos y justificación;
    * Contribuciones individuales.
* 🟠 **Que el README cuente lo que hay de verdad:**
  * Snapshot completo por sala a 20 Hz, no deltas;
  * Chat global solo en tiempo real y solo en la sala;
  * Muñeco de práctica y estadísticas: features, no módulos;
  * OAuth demostrado en `localhost`;
  * `db push` sin migraciones;
  * Rate limit y cabeceras en Nginx.
* 🟢 **ERD en Mermaid (`DB-12`)** — `enogueir`, después de limpiar el schema (`DB-13`).
* 🟢 **Documentar versiones, variables por servicio y certificados (`INF-01`, `INF-08`, `INF-12`)** — `enogueir`.
* 🟢 **`.mailmap` para unificar las identidades de git (`INF-15`)** — `enogueir`.
* 🟢 **Ensayo de la defensa (`DOC-09`)** — *los 4.* Incluir en el FAQ por qué OAuth se enseña en `localhost`.

---

## 2. Frontend

### Módulos y bloqueantes
* 🔴 **Muerte súbita en pantalla:** muros que caen y aviso en el HUD al llegar a `0` (`GAME-F-15`, `GAME-F-07`) — `brivera`. ⚠️ *Necesita `GAME-B-09`.*
* 🟠 **Ocultar el enlace a Estadísticas (`FE-11`)** — `ozamora-`.
* 🟠 **Validación de formularios (`FE-12`)** — `ozamora-`. Faltan `AddFriendCard` e `InviteFriendToLobbyForm`: usar `validateUsername()` y `maxLength` 20 (hoy pone 32). ⚠️ *Añadir la regla de contraseña nueva en `validateNewPassword()` cuando esté `AUTH-B-02`.*
* 🟠 **i18n:** buscar textos sin traducir fuera de `locales` y probar el cambio en caliente en todas las vistas (`FE-06`) — `ozamora-`. 🔍
* 🟠 **Renombrar *"práctica contra bot"* a *"muñeco de entrenamiento"* en EN/ES/IT (`AI-09`)** — `brivera`.

### Partida activa y salida
* 🟠 **Lobby con partida en curso (incluida Práctica):** desactivar `GameConfig` y mostrar *"Ir a partida en curso"* (`GAME-F-16`) — `ozamora-`. ⚠️ *Necesita `GAME-B-19`.*
* 🟠 **Modal al salir o cerrar sesión en mitad de una partida:** abandonar (derrota) o dejarla en segundo plano (`GAME-F-17`) — `brivera`. ⚠️ *Necesita `GAME-B-18`.*
* 🟢 **Overlay de *"reconectando…"* (`GAME-F-11`)** — `raperez-`.

### Sesión y usuarios
* 🟠 **Bug de cambio de nombre:** al cambiarte el nombre desde `/profile/<tu-nombre>` sale *"usuario no encontrado"*. Redirigir a `/profile` antes de `checkAuth()` (`USER-F-10`) — `ozamora-`.
* 🟠 **Redirección y sesión expirada:** volver a la ruta pedida tras el login con `?redirect=` (`AUTH-F-06`) y sesión expirada que vuelve al login limpio (`AUTH-F-07`) — `brivera`. 🔍
* 🟠 **Overlay de sesión reemplazada:** solo con otro navegador, nunca con otra pestaña. ◆ *En discusión.* ⚠️ *Depende de `AUTH-B-15`.*
* ❌ **Pantallas de 2FA (`AUTH-F-09/10`).** ◆ *Descartado: se borran en `CLEAN-01`.*

### Pulido
* 🟢 **Error boundary** para que un error de render no deje la página en blanco (`FE-04`) — `brivera`.
* 🟢 **Logo `ft_bomberman` en una sola línea (`FE-13`)** — `brivera`.
* 🟢 **Mecha de la demo a 3 s**, como el servidor (hoy `FUSE_MS = 2500`) (`GAME-F-18`) — `brivera`.
* 🟢 **Limpieza (`CLEAN-01`)** — `ozamora-`:
  * Código comentado de 2FA y claves `twoFactor*` de los locales;
  * `twoFaEnabled` en `shared` y en el mapper (con `enogueir`);
  * `http_tests.txt`;
  * `createLobby` sin uso;
  * READMEs de plantilla de frontend y backend.
* 🟢 **Test de XSS en el chat (`CHAT-F-06`)** — `ozamora-`.
* 🟢 **Estados de interfaz y accesibilidad:**
  * Pantalla de *"conectando a partida"* (`LOBBY-F-03`) y estados de carga, vacío y error (`USER-F-07`) — `ozamora-`.
  * Estados de carga generales (`FE-05`) y responsive (`FE-08`) — `brivera`.
  * Teclado en drawer y dropdown (`FE-07`) — `ozamora-`. 🔍

---

## 3. Backend: el juego

* 🔴 **Muerte súbita (`GAME-B-09`)** — `raperez-`:
  * Al llegar a `0` `matchDurationMs` (180 s, hoy solo lo usa el HUD), pasar a `OVERTIME`, que ya existe en `shared` y el motor ya trata como activo;
  * Cerrar un anillo de muros cada 3–4 s;
  * El muro que cae mata al jugador de esa casilla y borra bombas y power-ups;
  * Si mueren todos a la vez, empate.
* 🔴 **Abandono frente a desconexión (`GAME-B-18` + `GAME-B-14`)** — `raperez-`:
  * Abandonar voluntariamente es derrota inmediata;
  * Una desconexión da un tiempo de gracia y, si no vuelve, el jugador queda eliminado;
  * Cerrar una pestaña no mata la partida si otra sigue jugando.
  * *Nota:* Hoy quien sale sigue "vivo y quieto" y recibe *"already has an active game"* hasta que la partida acaba. En Práctica no acaba nunca.
* 🟠 **"Mi partida activa" por REST o socket, incluida Práctica (`GAME-B-19`)** — `raperez-`. `getActiveGameIdForUser()` ya existe.
* 🟠 **Casos límite:** bomba bajo el jugador, doble explosión, jugador atrapado (`GAME-B-08`) — `raperez-`.
* 🟠 **Que el jugador eliminado siga viendo su partida (`SPEC-B-04`)** — `raperez-`. 🔍
* 🟢 **Que solo el host lance la partida privada (`LOBBY-B-10`)** — `enogueir`.

---

## 4. Backend: resto

* 🟠 **Bug `lobby:left` (`LOBBY-B-11`)** — `enogueir`:
  * Emitir `lobby:left` solo a quien sale y antes de `lobby:state`;
  * Quitar los dos `user:left_lobby`, que no escucha nadie.
  * ⚠️ *No mandar `lobby:left` a los que se quedan: les borraría su lobby.*
* 🟠 **Contraseña (`AUTH-B-02`)** — `enogueir`:
  * Decorador `IsStrongPassword()` en `password.rules.ts` para `RegisterDto` y `ChangePasswordDto`;
  * Spec de los DTO (`register.dto.spec.ts`).
  * ⚠️ *El front debe aplicar la misma regla (`FE-12`).*
* 🟠 **Formato de error único para HTTP y sockets (`AUTH-B-14`)** — `enogueir`. Ver hallazgos de la issue `#106`:
  * Filter global HTTP;
  * `WsException` en `game-manager`;
  * El front escucha `"exception"`;
  * Los errores del chat dejan de ir por `lobby:error`.
* 🟠 **Throttle del chat:** máx. ~2 mensajes/s por usuario (`CHAT-B-06`) — `enogueir`, después de `AUTH-B-14`.
* 🟠 **Control de sesión:** un navegador, varias pestañas (`AUTH-B-15`, `RT-05`) — `enogueir`. ◆ *En discusión.*
* 🟢 **JWT de 7 d frente a cookie de 1 d:** alinearlos (`AUTH-B-17`) — `enogueir`.
* 🟢 **`lobby:invite` sin distinguir mayúsculas (`LOBBY-B-09`)** — `enogueir`.
* 🟢 **Dos solicitudes de amistad cruzadas:** aceptar la que ya existe en vez de crear otra fila (`USER-B-17`) — `enogueir`.
* 🟢 **Limpiar el schema (`DB-13`)** — `enogueir`:
  * Columnas de 2FA;
  * Modelos `Tournament`, `TournamentMatch`, `ChatMessage`, `Achievement` y `UserAchievement`;
  * Los logros de `seed.mjs`.
  * ⚠️ *Avisar a todos: `make fclean && make` tras el pull.*
* 🔍 **Probar con dos cuentas:** kick y host (`LOBBY-B-04`), desconexión en sala (`LOBBY-B-05`), invitaciones (`LOBBY-B-07`), validación y errores de WS (`RT-06`, `RT-07`), reconexión y F5 en el lobby (`RT-08`, `RT-F-02`) — `raperez-`.

---

## 5. Infraestructura y QA

* 🟠 **Rate limit en Nginx** ◆ en `/api/auth/`, comprobando que no afecta a `/socket.io/` (`AUTH-B-11`) — `enogueir`.
* 🟠 **Cabeceras de seguridad en Nginx** ◆ (`AUTH-B-11`) — `enogueir`:
  * Herencia de `add_header`: que salgan en `/`, `/api/` y `/socket.io/`;
  * Usar `always` para que salgan también en las respuestas de error;
  * HSTS: sin él o con un `max-age` corto;
  * CSP probada vista por vista: debe permitir `wss:`, Pixi (`blob:`, workers), las fuentes y el login de Google;
  * Probarlo siempre con `make` (en `make dev` no hay Nginx).
* 🟠 **Prueba del viernes en 42 (`QA-13`)** — *los 4:*
  * `git clone` en una carpeta vacía y `make` en un PC limpio;
  * Login con Google por `localhost` en ese PC;
  * Desde otro PC por IP, el botón de Google no rompe nada.
* 🟠 **`QA-04`:** consola de Chrome limpia en todas las vistas — `brivera`. ⚠️ *Después de `AUTH-B-14`.*
* 🟠 **`QA-05`:** partida de 4 jugadores desde al menos 2 PCs, hasta el final. Anotar resultado; grabarla es opcional — `brivera`.
* 🟠 **`QA-06`:** reconexión cortando la red o el backend — `raperez-`.
* 🟠 **`QA-07`:** revisión de seguridad (cookies, cabeceras, rate limit, inputs, secretos) — `enogueir`.
* 🟢 **QA finales:**
  * `QA-08` rendimiento y FPS con `?debug=1` y `QA-11` demo de espectador — `brivera`.
  * `QA-09` accesibilidad — `ozamora-`.
  * `QA-10` checklist final con evidencia — *los 4.*
* 🟢 **Infraestructura final:** HTTPS y WSS con `curl` (`INF-05`), nombre único del servicio de BD (`INF-06`) y auditoría de `.gitignore` (`INF-09`) — `enogueir`.

---

## 6. Futuro / Extra

* 🔵 **Guardar partidas, XP, historial y leaderboard**, y volver a enseñar Estadísticas (`GAME-B-13`, `STAT-B-03/04`, `STAT-F-01..03`). *Solo si sobra tiempo.*
* 🔵 **Túnel con dominio fijo** para que Google funcione desde cualquier PC (`INF-14`) — `enogueir`.
* 🔵 **Notificaciones globales con toasts (Sonner)** para invitaciones y solicitudes fuera del lobby (`NOTIF-F-01`).
* ❌ **Descartado:** 2FA, torneos, logros, chat avanzado (MDs, historial, escribiendo…), Public API, IA del bot, migraciones de Prisma, deltas en vez del snapshot completo.

---

## ✅ Hecho desde el 13/11

* Términos y Privacidad con contenido real en EN/ES/IT (`DOC-01`) — `ozamora-`, `brivera`.
* Sin diagonales en cliente y servidor, pantalla de empate, empates en stats y limpieza de partidas terminadas (`#107`) — `raperez-`.
* Demo llevada a `/rules`, *"partida no encontrada"* en `/game` y reorganización de `features/game` (`#105`) — `brivera`.
* Chat global (`#93`), bloqueos con lista de bloqueados, cambio de contraseña, edición inline del perfil y tiempo de gracia del F5 en el lobby (`#104`) — `ozamora-`.
* Endpoints de contraseña y bloqueados, regla de username unificada, refresco del nombre en JWT y sockets, y cambio de email con contraseña (`#95`, `#100`) — `enogueir`.
* Wiki puesta al día: `TO-DO`, `SET-UP`, `SOCKET_EVENTS`, `API` y `theory` — `enogueir`.

---

## Estado de los módulos reclamados (14 + 5)

| Módulo                 | Tipo  |       Estado        | Qué falta                                                                    |
| :--------------------- | :---- | :-----------------: | :--------------------------------------------------------------------------- |
| **Frameworks**         | Major |          ✅          | —                                                                            |
| **WebSockets**         | Major |          ✅          | Explicar con honestidad el snapshot completo                                 |
| **User interaction**   | Major |          ✅          | —                                                                            |
| **User management**    | Major |          ✅          | Bug del perfil tras renombrar (`USER-F-10`)                                  |
| **Complete game**      | Major |          ⚠️          | Muerte súbita y abandono                                                     |
| **Remote players**     | Major |          ⚠️          | Tiempo de gracia y reconexión; prueba en 2+ PCs                              |
| **Multiplayer 3+**     | Major |          ✅          | Confirmarlo en `QA-05`                                                       |
| **ORM**                | Minor |          ✅          | —                                                                            |
| **i18n**               | Minor |          ⚠️          | Revisar textos sin traducir                                                  |
| **Game customization** | Minor |          ✅          | —                                                                            |
| **Spectator**          | Minor |          ⚠️          | Comprobar que el eliminado sigue viendo la partida y hacer la demo (`QA-11`) |
| **OAuth**              | Minor |          ✅          | Probarlo en 42 el viernes (`QA-13`)                                          |
| **Game stats**         | Minor | ❌ *(no se reclama)* | Pasa a extra                                                                 |

---

## Orden recomendado

1. **Core de partida:** Muerte súbita, abandono/desconexión y *"mi partida activa"* (`GAME-B-09/18/19` y `GAME-F-15/16/17`).
2. **Bugs rápidos:** `USER-F-10`, `LOBBY-B-11`, `LOBBY-B-09`, `LOBBY-B-10`, `AUTH-B-17`.
3. **Validación en los dos lados:** `AUTH-B-02` y `FE-12`.
4. **Hardening y errores:** Formato de error único (`AUTH-B-14`), throttle del chat (`CHAT-B-06`) y Nginx (`AUTH-B-11`).
5. **Limpieza:** `DB-13`, `CLEAN-01`, `FE-11` y `AI-09` *(avisar del `make fclean`)*.
6. **QA y pruebas en cluster:** Viernes en 42 (`QA-13`) y luego `QA-04`, `QA-05`, `QA-06` y `QA-07`.
7. **Entrega final:** README entre los 4, `.mailmap` y ensayo de la defensa.
8. **Extras:** Solo si sobra tiempo.

> *Nota: Revisión hecha leyendo el código; no se ejecutaron tests ni el typecheck en local.*