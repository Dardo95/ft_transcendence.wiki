# 🛡️ Guía de Defensa y Conocimiento Cruzado (`EVAL.md` + `README.md`)

Documento de estudio para que **los 4 integrantes** podamos explicar con solvencia tanto nuestra parte como la de nuestros compañeros durante la evaluación de `ft_transcendence`.

- **Basado en:** `README.md` y [[EVAL]].
- **Qué exige [[EVAL]] del equipo:**
  - *Individual Contributions:* cada miembro explica su rol, aportaciones y al menos una feature/módulo propio.
  - *Project Coherence & Teamwork Evidence:* **cualquier miembro puede explicar el trabajo de los demás**, las decisiones técnicas (stack, trade-offs, retos) y los 3 pilares (Frontend, Backend, Base de Datos).
  - *Modules Verification:* demostrar los **19 puntos** reclamados (**14 Major obligatorios + 5 Minor bonus**).

---

## 📑 Índice

1. [Oliver Zamora (`ozamora-`) — Project Manager, QA y Frontend Lead](#1-oliver-zamora-ozamora---project-manager-qa-y-frontend-lead)
2. [Brenda Rivera (`brivera`) — Product Owner, Diseño Visual y Renderizado PixiJS](#2-brenda-rivera-brivera--product-owner-diseño-visual-y-renderizado-pixijs)
3. [Raúl Pérez (`raperez-`) — Backend Lead, Tiempo Real y Motor de Juego](#3-raúl-pérez-raperez---backend-lead-tiempo-real-y-motor-de-juego)
4. [Eduardo Nogueira (`enogueir`) — Technical Lead, Datos e Infraestructura](#4-eduardo-nogueira-enogueir--technical-lead-datos-e-infraestructura)
5. [Mapa rápido de los 12 módulos reclamados (19 puntos)](#5-mapa-rápido-de-los-12-módulos-reclamados-19-puntos)
6. [Preguntas cruzadas típicas de defensa (`EVAL.md`)](#6-preguntas-cruzadas-típicas-de-defensa-evalmd)
7. [Glosario técnico](#7-glosario-técnico)

---

## 1. Oliver Zamora (`ozamora-`) — Project Manager, QA y Frontend Lead

**Rol:** Coordinación del equipo (GitHub Projects/Issues, PRs, QA con `make allcheck`) y arquitectura de la SPA React: sistema de diseño, routing, sesión multi-pestaña, Lobby interactivo, Social/Perfil, i18n y UX de espectador.

### Herramientas y librerías principales

| Herramienta | Qué hace | Qué nos facilitó | Cómo sería sin ella |
| --- | --- | --- | --- |
| **React 19 + Vite 8** | Framework SPA por componentes + bundler ultrarrápido con HMR. | Componer páginas y vistas reactivas sin recargar la página; builds y pruebas en segundos. | Manipulación manual del DOM (`document.createElement`), listeners propensos a fugas de memoria y recargas completas al navegar. |
| **Tailwind CSS v4 + Radix / shadcn** | Utilidades CSS con `@theme inline` + primitivas UI reutilizables (modales, dropdowns, toasts). | Sistema de diseño coherente (`layoutStyles.ts` + `index.css`), diseño responsive móvil/escritorio y componentes interactivos listos sin reinventar lógica visual. | Cientos de archivos CSS con colisiones de clases y programar a mano posicionamiento de popovers, portales de modales y comportamientos de menús. |
| **Zustand 5** | Gestor de estado global ligero basado en hooks. | Compartir sesión (`useAuthStore`), idioma (`useLanguageStore`), sockets (`useSocketStore`) y estado del lobby/chat sin *prop drilling* ni re-renders innecesarios. | Contextos anidados de React que re-renderizan todo el árbol al cambiar un dato o pasar props por 6 niveles de componentes. |
| **React Router + BroadcastChannel API** | Enrutado SPA con guards (`ProtectedRoute`) + mensajería nativa entre pestañas del navegador. | Proteger rutas privadas, redirigir tras login y sincronizar cierre/recuperación de sesión entre pestañas. | Gestionar `window.history` a mano y sufrir sesiones desincronizadas cuando el usuario cierra sesión o reconecta en otra pestaña. |

### Cómo implementó sus features clave

- **Arquitectura Frontend, Design System y Responsive** *(Módulos: Frontend Framework)*:
  Centralizó las variables RGBA y gradientes en `frontend/src/index.css` (`@theme inline`) y todos los tokens reutilizables en un único objeto `UI` (`frontend/src/components/layout/layoutStyles.ts`, documentado en [[STYLES_PATTERNS]]). Añadió `ErrorBoundary`, `ProtectedRoute`, `PublicOnlyRoute`, toasts globales (`useGlobalNotifications`) y las páginas informativas/legales (`ProjectPage`, `AboutUsPage`, `PrivacyPage`, `TermsPage`) exigidas por [[EVAL]].
- **Lobby sincronizado, 3 mapas y UX de Espectador** *(Módulos: Game Customization, Multiplayer, Spectator Mode)*:
  Construyó `LobbyWorkspace`, `LobbyTopBanner`, `GameSettingsCard`, `GameModeSelector`, `MapSelector` y `LobbyNotifications`. El host ajusta bombas, velocidad, mecha, bots y elige entre 3 mapas de distinto tamaño con sincronización en vivo por Socket.IO, presets e invitaciones rápidas desde slots vacíos. En modo espectador construyó la vista y el marcador en directo (`scoreboard`) para seguir partidas de amigos en tiempo real.
- **Social, Chat global, Perfil y resiliencia multi-pestaña** *(Módulos: User Management, User Interaction)*:
  En `frontend/src/lib/sessionChannel.ts` usa la API nativa `BroadcastChannel` para que todas las pestañas compartan la misma sesión real-time y reaccionen juntas al `logout` o recuperación de sesión (`SessionReplacedDialog`). En `ProfilePage` y el dock social implementó edición de usuario/email/contraseña, recorte de avatar (`imageCrop.ts`), chat global en frontend y gestión de amigos, solicitudes y bloqueos.
- **Internacionalización EN / ES / IT y QA (`make allcheck`)** *(Módulo: Multiple Languages)*:
  Creó diccionarios tipados por dominio (`frontend/src/locales/{en,es,it}/{app,auth,legal,profile,project}.ts`), `useLanguageStore` con persistencia en `localStorage` y `LanguageSwitcher`. Además mantiene el pipeline `make allcheck` (build, typecheck, lint, Prettier y tests en los 3 workspaces).

```ts
// frontend/src/lib/sessionChannel.ts — sincronización de sesión entre pestañas sin backend extra
const channel = typeof BroadcastChannel === 'undefined'
  ? null
  : new BroadcastChannel('transcendence:session');

export function notifySessionChannel(event: 'resumed' | 'logged-out'): void {
  channel?.postMessage(event);
}
```

---

## 2. Brenda Rivera (`brivera`) — Product Owner, Diseño Visual y Renderizado PixiJS

**Rol:** Visión de producto y dirección artística (temática de cocina industrial), diseño original de sprites en Illustrator, y toda la capa de renderizado 2D en tiempo real con PixiJS, cámara dinámica, interpolación, HUD de partida y demo jugable en la página de Reglas.

### Herramientas y librerías principales

| Herramienta | Qué hace | Qué nos facilitó | Cómo sería sin ella |
| --- | --- | --- | --- |
| **PixiJS 8 (WebGL)** | Motor de renderizado 2D acelerado por GPU con grafo de escena (`Container`, `Sprite`, `Assets`, `Ticker`). | Dibujar el tablero, sprites animados, explosiones, sombras y cámara a 60 FPS fluidos sin tocar el DOM de React. | Usar Canvas 2D puro (más lento, sin batching GPU ni grafo de escena) o nodos DOM/CSS que colapsarían al mover decenas de sprites cada frame. |
| **Adobe Illustrator + Spritesheets** | Diseño vectorial exportado a spritesheets de 4 direcciones por chef, bombas, explosiones, mesas y power-ups. | Identidad visual propia y coherente; cargar una sola hoja de textura y recortar frames en GPU reduce *draw calls*. | Gráficos genéricos con rectángulos de colores o decenas de peticiones HTTP de imágenes sueltas que parpadean al animar. |
| **Interpolación lineal (`interpolation.ts`)** | Calcula posiciones intermedias entre dos snapshots del servidor (20 Hz → 60 FPS). | Movimiento suave a 60 FPS aunque el servidor solo envíe estados 20 veces por segundo, con *snap* automático si hay teletransporte/lag fuerte. | Los personajes "saltarían" a tirones 20 veces por segundo (aspecto robótico) o habría que multiplicar por 3 el tráfico de red. |

### Cómo implementó sus features clave

- **Grafo de escena por capas y Y-sorting en PixiJS** *(Módulos: Complete Web Game, Remote Players)*:
  En `frontend/src/features/game/pixi/GameScene.ts` separa el lienzo en capas ordenadas (`floorLayer` → `powerUpLayer` → `bombLayer` → `worldLayer` → `nameplates` → explosiones). Dentro de `worldLayer`, los obstáculos y los chefs comparten ordenación por coordenada Y (`depth.ts`) para dar sensación de perspectiva 2.5D (un chef pasa "por detrás" de una mesa si está más arriba). Además usa *object pooling* (`spritePool.ts`) para reutilizar sprites de bombas y explosiones sin disparar el *garbage collector*.
- **Interpolación de snapshots y cámara dinámica** *(Módulos: Remote Players, Real-Time)*:
  `GameEngine.ts` conecta el `Ticker` de Pixi (60 FPS) con los snapshots recibidos del servidor (20 Hz). `interpolation.ts` aplica `segmentPosition()` lineal acotada a `[0, 1]` para evitar *overshoot* cuando un paquete llega tarde, y hace *snap* directo si la distancia supera 2 casillas (`PLAYER_SNAP_DISTANCE_PX`). `cameraRig.ts` y `camera.ts` adaptan el zoom y encuadre del mapa en modo normal, espectador y pantalla completa.
- **HUD de partida, pantalla completa y guardia de salida** *(Módulos: Complete Web Game, Spectator)*:
  Implementó `GameViewport.tsx`, `GameTopBar.tsx`, `FullscreenHud.tsx` y `GameSidebar.tsx` (en React por encima del canvas WebGL, respetando la frontera DOM vs GPU). Incluye indicador de stats (ollas, rango, velocidad), temporizador con aviso de muerte súbita, controles de zoom/fullscreen y `LeaveMatchDialog` para evitar abandonar por accidente.
- **Página de Reglas con Demo jugable offline** *(Módulo: Complete Web Game)*:
  En `RulesPage.tsx` integró un mini-mundo local (`demoWorld.ts`, `demoBombs.ts`, `demoOvertime.ts`, `demoPilot.ts`) que reutiliza el mismo motor visual PixiJS sin abrir WebSockets ni afectar estadísticas, permitiendo probar controles y power-ups al instante.

```ts
// frontend/src/features/game/players/interpolation.ts — suavizado 20 Hz -> 60 FPS sin overshoot
export function segmentPosition(
  from: number, to: number, ageMs: number, durationMs: number
): number {
  const t = durationMs <= 0 ? 1 : Math.min(1, Math.max(0, ageMs / durationMs));
  return from + (to - from) * t;
}
```

---

## 3. Raúl Pérez (`raperez-`) — Backend Lead, Tiempo Real y Motor de Juego

**Rol:** Motor de juego autoritativo en servidor, comunicación en tiempo real con Socket.IO (juego, lobbies, matchmaking, chat global), autenticación JWT/Google OAuth 2.0 y arquitectura de tipos/reglas compartidas (`@transcendence/shared`).

### Herramientas y librerías principales

| Herramienta | Qué hace | Qué nos facilitó | Cómo sería sin ella |
| --- | --- | --- | --- |
| **NestJS 12 (Gateways & Guards)** | Framework backend modular en TypeScript con inyección de dependencias, DTOs y decoradores. | Separar limpiamente `AuthModule`, `LobbyModule`, `GameModule` y `ChatModule`, reutilizando guards JWT y validación en HTTP y WS. | Un servidor Express plano con middlewares globales difíciles de escalar, acoplamiento fuerte y lógica repetida entre REST y WebSockets. |
| **Socket.IO 4.8** | Capa sobre WebSockets con *namespaces*, *rooms*, reconexión automática y ACKs. | Aislar eventos por namespace (`/game`, `/chat`, `/lobby`), enviar estados solo a la sala de cada partida (`room`) y detectar desconexiones limpiamente. | WebSockets crudos (`ws`) obligando a programar manualmente el diccionario de salas, heartbeats, serialización JSON y reconexión. |
| **Monorepo `@transcendence/shared`** | Paquete TypeScript compartido entre `frontend` y `backend`. | Una única fuente de verdad para tipos de snapshots (`game.ts`), físicas (`physics.ts`), mapas (`map-parser.ts`), límites y bot AI (`bot-ai.ts`). | Duplicar interfaces y constantes en ambos lados: cualquier cambio en el backend rompería el frontend en silencio en tiempo de ejecución. |
| **JWT + Google OAuth 2.0** | Tokens firmados en cookie `HttpOnly` + flujo Authorization Code de Google con parámetro `state`. | Autenticación *stateless* segura (inaccesible a JS contra XSS) y login con Google sin almacenar contraseñas de terceros. | Sesiones en memoria que se pierden al reiniciar el servidor o tokens en `localStorage` vulnerables a scripts maliciosos (XSS). |

### Cómo implementó sus features clave

- **Motor autoritativo con *Fixed-Timestep Loop* a 20 Hz** *(Módulos: Complete Web Game, Remote Players, Multiplayer)*:
  El servidor es la **única fuente de verdad**: los clientes solo envían intención de movimiento (última tecla activa) y solicitud de bomba; nunca coordenadas. `GameLoop` (`backend/src/game/engine/game-loop.ts`) usa un acumulador con reloj monotónico (`monotonicNowMs`) y paso fijo (`stepMs = 50 ms` = 20 Hz), acotando a `MAX_CATCH_UP_STEPS = 5` para evitar *spiral of death* si el servidor sufre un pico de CPU. Cada tick ejecuta sistemas puros en orden: `movement-system` (con *corner-assist* para deslizar suavemente en esquinas), `bomb-system` (detonación en cadena), `explosion-system`, `powerup-system`, `overtime-system` (muros en espiral en muerte súbita), `bot-system` y `victory-system`.
- **Resiliencia de red, reconexión y modo espectador** *(Módulos: Remote Players, Spectator Mode)*:
  `GameManagerService` y `GameGateway` emiten el snapshot completo cada tick a la sala de la partida. Si un jugador se desconecta (ej. pulsa F5), entra en un **periodo de gracia de 30 s** donde su sesión sigue viva y al volver recupera la partida automáticamente; si abandona explícitamente o agota el tiempo, cuenta como derrota. Los espectadores entran con rol de solo lectura: reciben los mismos snapshots, pero el gateway rechaza cualquier evento de input suyo.
- **Matchmaking en vivo, lobbies privados y chat global** *(Módulos: Real-Time, User Interaction, Multiplayer)*:
  `LobbyService` coordina grupos de hasta 4 jugadores, invitaciones con caducidad y sincronización de ajustes del host. `MatchmakingService` empareja colas públicas (al haber ≥ 2 jugadores arranca cuenta atrás de 15 s hasta llenar 4) y crea sesiones de práctica con 1–3 bots (estáticos o activos). `ChatGateway` difunde mensajes en memoria con `ChatRateLimiter` anti-spam y filtrado de usuarios bloqueados.
- **Autenticación JWT Cookie y Google OAuth 2.0** *(Módulos: User Management, OAuth 2.0)*:
  `AuthController` y `AuthService` emiten el JWT en cookie `HttpOnly` + `SameSite` validada por `JwtAuthGuard` (HTTP) y `WsJwtAuthService` (WebSockets). En Google OAuth valida el parámetro `state` (protección CSRF), verifica el email devuelto por Google y crea/enlaza la cuenta antes de emitir la cookie de sesión normal.

```ts
// backend/src/game/engine/game-loop.ts — bucle autoritativo con paso fijo (20 Hz)
private readonly stepMs = 1000 / GAME_DEFAULTS.tickRateHz; // 50 ms
// Acumula delta real con reloj monotónico y limita catch-up (MAX_CATCH_UP_STEPS = 5)
// para garantizar simulación determinista sin depender de la velocidad de los clientes.
```

---

## 4. Eduardo Nogueira (`enogueir`) — Technical Lead, Datos e Infraestructura

**Rol:** Infraestructura Docker + Nginx (TLS/HTTPS, WSS, seguridad y rate limiting), automatización con `Makefile`, esquema PostgreSQL/Prisma, persistencia de partidas/XP, seguridad de contraseñas/validación, presencia en vivo y APIs de usuarios/amigos/avatares.

### Herramientas y librerías principales

| Herramienta | Qué hace | Qué nos facilitó | Cómo sería sin ella |
| --- | --- | --- | --- |
| **Docker Compose + Makefile** | Contenerización multi-servicio (`postgres`, `backend`, `frontend`, `nginx`) + automatización de comandos. | Levantar toda la pila con un solo `make` (incluyendo `.env`, `JWT_SECRET` y certificados TLS), cumpliendo el despliegue de 1 comando de [[EVAL]]. | Instalar manualmente PostgreSQL, Node, pnpm y Nginx en cada ordenador con el clásico *"en mi máquina funciona"*. |
| **Nginx (Reverse Proxy + TLS)** | Proxy inverso que termina HTTPS/WSS en el puerto `8443`, enruta `/api` y `/socket.io`, y aplica seguridad. | Un único punto de entrada cifrado, headers de seguridad (CSP, `X-Frame-Options`, `nosniff`), límite de subida (`3m`) y *rate limiting* contra fuerza bruta. | Exponer Node directamente en HTTP sin cifrar, problemas de CORS entre puertos distintos y sin protección frente a ráfagas de login. |
| **Prisma 5 + PostgreSQL 16** | Base de datos relacional + ORM con esquema declarativo (`schema.prisma`) y cliente TypeScript tipado. | Consultas tipadas y seguras frente a SQL injection, transacciones atómicas y sincronización rápida del esquema con `prisma db push` + `seed`. | Escribir SQL crudo en strings (riesgo de inyección SQL y errores tipográficos solo visibles en producción) y mapear filas a objetos a mano. |
| **Argon2id + class-validator** | Algoritmo moderno de hash de contraseñas (ganador PHC) + validación declarativa de DTOs. | Contraseñas con *salt* único y resistencia a ataques por GPU/ASIC; rechazo automático de payloads inválidos en el `ValidationPipe` global. | Guardar contraseñas con hashes débiles (SHA/MD5, vulnerables a *rainbow tables*) y llenar cada controlador de `if` manuales repetitivos. |

### Cómo implementó sus features clave

- **Orquestación Docker, TLS automático y hardening de Nginx** *(Requisitos: Deployment, Secure Connections)*:
  `Makefile` genera `.env`, `JWT_SECRET` y certificados autofirmados con `openssl` para la IP local (regenerándolos si cambia la IP o caducan en < 30 días). En `nginx/nginx.conf` configuró TLS 1.2/1.3, proxy WSS para Socket.IO, resolución DNS interna de Docker (`resolver 127.0.0.11 valid=10s` para evitar errores `502` al recrear contenedores), `limit_req_zone` (10 intentos/minuto en login/registro → `429`) y headers de seguridad incluyendo CSP adaptada a PixiJS v8 (`'unsafe-eval'` necesario para shaders).
- **Esquema relacional Prisma y persistencia desacoplada de partidas/XP** *(Módulo: ORM)*:
  Diseñó las 4 tablas en `backend/prisma/schema.prisma`: `users`, `friendships` (modelo único para `PENDING`, `ACCEPTED` y `BLOCKED`), `matches` y `match_players`. En `MatchRecorderService` se suscribe a los ticks de `GameManagerService` (`subscribeToTicks`) sin acoplar el motor a la BD: cuando termina una partida `PUBLIC`/`PRIVATE` (`PRACTICE` se ignora), guarda el resultado, kills y suma XP en una transacción, capturando errores de BD para no tumbar jamás el bucle de juego. Las estadísticas (`StatsService`) se calculan al vuelo desde `match_players`.
- **APIs de usuarios, amigos, bloqueos y avatares** *(Módulos: User Management, User Interaction)*:
  Implementó `UsersController`, `UsersService` y `FriendshipsService` (búsqueda, solicitudes, aceptar/rechazar, bloquear, subida y validación de avatares persistidos en el volumen Docker `ft_backend_uploads`). Unificó las reglas de usuario/contraseña (`password.rules.ts`, `username.rules.ts`) con `@transcendence/shared`.
- **Presencia en vivo, 1 sesión por navegador y errores unificados** *(Módulos: Real-Time, Backend Framework)*:
  `SocketRegistryService` mantiene en memoria quién está `online` / `in-game` / `offline`, garantiza una única sesión real-time activa por navegador y coordina el reemplazo limpio de sesión. `HttpExceptionFilter` y `WsExceptionFilter` garantizan un formato de error uniforme (`error-body.ts`) tanto en REST como en WebSockets, y `HealthController` expone el healthcheck para Docker.

```nginx
# nginx/nginx.conf — protección anti fuerza bruta y resolución dinámica de contenedores Docker
limit_req_zone $binary_remote_addr zone=auth:10m rate=10r/m;
limit_req_status 429;
resolver 127.0.0.11 valid=10s ipv6=off; # evita 502 si backend/frontend cambian de IP
```

---

## 5. Mapa rápido de los 12 módulos reclamados (19 puntos)

Resumen listo para la sección *Modules Verification* de [[EVAL]] (**14 Major + 5 Minor = 19 pts**):

| # | Módulo | Tipo (Pts) | Responsables | Dónde enseñarlo / Cómo demostrarlo |
| --- | --- | --- | --- | --- |
| 1 | **Frontend & Backend Frameworks** | Major (2) | Todos (`ozamora-`, `brivera`, `raperez-`, `enogueir`) | `frontend/` (React 19 + Vite) y `backend/` (NestJS 12 modular). |
| 2 | **Real-Time (WebSockets)** | Major (2) | `raperez-`, `enogueir`, `ozamora-` | Socket.IO namespaces (`/game`, `/lobby`, `/chat`), snapshots 20 Hz y presencia en vivo. |
| 3 | **User Interaction** | Major (2) | `ozamora-`, `enogueir`, `raperez-` | Chat global con rate limit, perfiles públicos (`/profile/:user`), solicitudes y bloqueo de amigos. |
| 4 | **User Management & Auth** | Major (2) | `raperez-`, `enogueir`, `ozamora-`, `brivera` | Registro/login Argon2id + cookie JWT `HttpOnly`, edición de perfil, subida/recorte de avatar y estado online. |
| 5 | **Complete Web-Based Game** | Major (2) | `raperez-`, `brivera`, `ozamora-` | Bomberman completo (movimiento, bombas, cajas, power-ups, muerte súbita en espiral) + demo en `/rules`. |
| 6 | **Remote Players** | Major (2) | `raperez-`, `brivera` | 2 equipos distintos en la misma partida, interpolación en cliente y reconexión tras F5 (gracia de 30 s). |
| 7 | **Multiplayer (> 2 players)** | Major (2) | `raperez-`, `ozamora-`, `brivera` | Partida pública o privada de 3–4 jugadores humanos simultáneos bajo reglas autoritativas. |
| 8 | **Multiple Languages (≥ 3)** | Minor (1) | `ozamora-`, `brivera` | Switcher `EN / ES / IT` en el header, persistido en `localStorage` (`frontend/src/locales/`). |
| 9 | **Game Customization** | Minor (1) | `ozamora-`, `raperez-` | Ajustes del lobby (bombas, velocidad, mecha), 3 mapas de distinto tamaño y power-ups con valores por defecto. |
| 10 | **Spectator Mode** | Minor (1) | `ozamora-`, `raperez-`, `brivera` | Botón "Espectar" en un amigo en partida: vista en directo solo lectura (el backend ignora inputs). |
| 11 | **ORM for Database** | Minor (1) | `enogueir` | `backend/prisma/schema.prisma`, `PrismaService`, `MatchRecorderService` y `make studio`. |
| 12 | **OAuth 2.0 (Google)** | Minor (1) | `raperez-`, `ozamora-`, `enogueir` | Botón "Continuar con Google" en `https://localhost:8443` (validación de `state` y emisión de sesión JWT). |

> **Nota para la defensa:** El modo **Práctica con bots** (1–3 bots estáticos o activos) es una funcionalidad extra de UX, **no** se reclama como módulo de "AI Opponent".

---

## 6. Preguntas cruzadas típicas de defensa (`EVAL.md`)

Respuestas cortas para que cualquier miembro del equipo pueda contestar sobre el área de otro compañero:

### Si te preguntan por **PixiJS y el renderizado** *(trabajo de `brivera`)*
- **¿Por qué PixiJS en vez de renderizar el juego en React?**
  React está diseñado para interfaces DOM (formularios, botones, HUD); actualizar decenas de sprites a 60 FPS en el DOM virtual generaría lag. PixiJS dibuja en un único `<canvas>` con WebGL acelerado por GPU, y React solo pinta el HUD por encima.
- **¿Cómo evitáis que el juego vaya a tirones si el servidor va a 20 Hz?**
  `interpolation.ts` interpola linealmente cada personaje entre el penúltimo y el último snapshot recibido (`segmentPosition`), pintando a 60 FPS sin pasarse del destino (`clamp [0, 1]`). Si hay un salto > 2 casillas por lag, hace *snap* directo.

### Si te preguntan por **el motor de juego y WebSockets** *(trabajo de `raperez-`)*
- **¿Cómo evitáis trampas desde el navegador (speedhack, teletransporte)?**
  El servidor es **autoritativo**: el cliente nunca envía su posición `(x, y)`, solo la dirección pulsada o "poner bomba". `GameLoop` calcula colisiones, explosiones y muertes en el backend a 20 ticks/s y devuelve el snapshot oficial.
- **¿Qué pasa si un jugador refresca (F5) en mitad de una partida?**
  El backend mantiene su plaza en la sesión durante un periodo de gracia de **30 segundos**. Al reconectar el socket con su cookie JWT, el servidor le reenvía el estado actual y retoma el control sin cortar la partida a los demás.

### Si te preguntan por **Frontend, Estado y Estilos** *(trabajo de `ozamora-`)*
- **¿Cómo evitáis repetir estilos o que dos pestañas tengan sesiones distintas?**
  Los colores y gradientes viven en variables CSS de `index.css` (`@theme inline`) y las combinaciones de clases en un único objeto `UI` (`layoutStyles.ts`). Para varias pestañas, `sessionChannel.ts` usa `BroadcastChannel` para propagar `logged-out` / `resumed` al instante.
- **¿Cómo validáis formularios en cliente y servidor sin desincronizar reglas?**
  Las reglas de longitud y formato de usuario y contraseña están en `@transcendence/shared` (`username.ts`, `password.ts`); el frontend las usa para feedback inmediato y el backend las vuelve a validar en los DTOs con `class-validator`.

### Si te preguntan por **Docker, Nginx, Seguridad y BD** *(trabajo de `enogueir`)*
- **¿Cómo se protegen las contraseñas y las sesiones?**
  Las contraseñas se hashean con **Argon2id** (con salt automático, nunca en texto plano). La sesión viaja en un **JWT** dentro de una cookie `HttpOnly` + `SameSite` (inaccesible a JavaScript para mitigar XSS), y todo el tráfico pasa por **HTTPS/WSS** en Nginx con rate limiting (10 req/min en auth).
- **¿Qué se guarda en PostgreSQL y qué vive en memoria?**
  En PostgreSQL (vía Prisma) se persisten `users`, `friendships` (incluidos bloqueos), `matches` y `match_players` (de donde se calculan estadísticas y XP). El estado efímero de alta frecuencia (presencia online, lobbies, partidas en curso y chat global) vive en memoria por rendimiento.

---

## 7. Glosario técnico

- **Argon2id:** Algoritmo criptográfico moderno para hashear contraseñas, resistente a ataques por fuerza bruta en GPU/ASIC y con *salt* único por contraseña.
- **Authoritative Server (Servidor autoritativo):** Arquitectura donde el servidor ejecuta todas las reglas y físicas del juego; los clientes solo envían inputs y renderizan lo que el servidor confirma.
- **BroadcastChannel API:** API nativa del navegador que permite enviar mensajes entre pestañas del mismo origen sin pasar por el servidor.
- **CSP (Content Security Policy):** Cabecera HTTP de Nginx que restringe desde qué orígenes puede el navegador cargar scripts, estilos o fuentes para mitigar ataques XSS.
- **Fixed-Timestep Loop:** Bucle de simulación que avanza siempre en pasos de tiempo idénticos (aquí `50 ms` = 20 Hz) usando un acumulador, haciendo la física independiente de la velocidad de la CPU.
- **HttpOnly / SameSite Cookie:** Flags de seguridad en cookies: `HttpOnly` impide leerla desde `document.cookie` (protección XSS); `SameSite` restringe su envío en peticiones entre sitios (protección CSRF).
- **Interpolación lineal (Lerp):** Cálculo de un punto intermedio `from + (to - from) * t` con `t ∈ [0, 1]` para suavizar visualmente el movimiento entre snapshots de red.
- **Namespace / Room (Socket.IO):** Un *namespace* (`/game`, `/chat`) separa canales lógicos sobre una conexión; una *room* agrupa sockets dentro de un namespace (ej. los 4 jugadores de una misma partida) para hacer broadcast selectivo.
- **Object Pooling:** Técnica de rendimiento que reutiliza objetos/sprites ya creados (bombas, explosiones) en lugar de crearlos y destruirlos continuamente.
- **ORM (Object-Relational Mapper):** Herramienta (Prisma) que mapea tablas SQL a objetos tipados en TypeScript y genera consultas parametrizadas seguras frente a SQL injection.
- **Rate Limiting:** Límite de peticiones por IP y ventana de tiempo (en Nginx para auth, en `ChatRateLimiter` para chat) para frenar fuerza bruta y spam; responde con HTTP `429 Too Many Requests`.
- **Reverse Proxy (Proxy inverso):** Servidor (Nginx) que recibe todas las peticiones externas por HTTPS/WSS y las reenvía internamente al frontend o backend sin exponer sus puertos.
- **Tick Rate (Hz):** Frecuencia por segundo con la que el servidor actualiza la simulación del juego (`20 Hz` = 20 veces/segundo).
- **WebGL / Ticker (PixiJS):** WebGL renderiza gráficos 2D/3D usando la GPU del navegador; el `Ticker` sincroniza el redibujado con el refresco de pantalla (~60 FPS).
- **Y-sorting:** Ordenar la profundidad (`zIndex`) de los sprites según su coordenada vertical `Y` para que los objetos más abajo tapen a los que están más arriba.

---

_Guía elaborada a partir de `README.md`, `wiki/EVAL.md` y el código real en `frontend/`, `backend/`, `shared/` y `nginx/`._
