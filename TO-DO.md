# TO-DO

Índice rápido. Cada bloque mantiene el orden exacto del plan original.

## Leyenda

| Emoji | Estado                         |
| ----- | ------------------------------ |
| ✅    | Done / listo para pasar a Done |
| 🟡    | In Progress                    |
| ❌    | Rechazado / no tomar por ahora |
| ⬜    | Pendiente / sin tomar          |

## Integrantes

| Nombre           | ID       |
| ---------------- | -------- |
| Oliver Zamora    | ozamora- |
| Brenda Rivera    | brivera  |
| Raul Perez       | raperez-  |
| Eduardo Nogueira | enogueir |

## Index

- [Bloque 0](#bloque-0)
- [Bloque 1](#bloque-1)
- [Bloque 2](#bloque-2)
- [Bloque 3](#bloque-3)
- [Bloque 4](#bloque-4)
- [Bloque 5](#bloque-5)
- [Guía rápida](#guía-rápida)

## Bloque 0

_Base reproducible + cerrar los bugs heredados._

| ID        | Check | Login | Tarea                                                                                                                                                                                                           | Capas  | Est. | Hecho cuando                                                                               |
| --------- | ----- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | ---- | ------------------------------------------------------------------------------------------ |
| AUTH-B-03 | ✅    | raperez-, enogueir     | Registrar el `ValidationPipe` global en `main.ts` con `whitelist`, `forbidNonWhitelisted`, `transform` — hoy los decoradores de `RegisterDto` no se ejecutan                                                    | BE     | XS   | `POST /api/auth/register` con `{}` o email inválido devuelve **400**, no 201               |
| USER-B-00 | ✅    | raperez-     | Eliminar el endpoint de depuración `GET /api/users/first_user` (y `UsersService.getUser`)                                                                                                                       | BE     | XS   | Ya no existe en `main` ni en el código                                                     |
| USER-B-11 | ✅    | enogueir     | `GET /api/users` no debe devolver `email`: quitarlo del `select` y paginar (quedará protegido solo cuando exista el guard global, `AUTH-B-10`)                                                                  | BE     | S    | La respuesta nunca incluye emails, con ni sin sesión                                       |
| CFG-01    | 🟡    | raperez-, enogueir     | Instalar `@nestjs/config` con validación de esquema: arrancar sin `JWT_SECRET` debe fallar rápido                                                                                                               | BE     | S    | `ConfigModule.forRoot({validate})` y el server no levanta con `.env` incompleto            |
| SHR-01    | ⬜    | —     | Decidir y documentar la estrategia de tipos compartidos (paquete local vs. tipos replicados)                                                                                                                    | BE, FE | XS   | ADR breve en la wiki con el porqué                                                         |
| SHR-03    | ⬜    | —     | Fijar convenciones: imports ESM con `.js` en backend, naming, estructura de tests, commits                                                                                                                      | BE, FE | S    | Lista corta en wiki + aplicada en un PR                                                    |
| SHR-04    | ✅    | enogueir, raperez-     | Crear estructura backend `src/modules/<módulo>/{controller,service,dto}` + `src/common/{guards,decorators,filters,pipes}` — ya hay `health/`, `users/`, `auth/`; falta `common/` y unificar bajo `src/modules/` | BE     | S    | Carpeta creada y `app.module.ts` con módulos reales                                        |
| SHR-06    | ✅    | enogueir, raperez-     | Flujo Git: ramas `feat/<modulo>-<id>`, plantilla de PR, 1 revisor, commits convencionales                                                                                                                       | —      | XS   | Plantilla de PR en `.github`                                                               |
| DB-01     | ⬜    | —     | `User`: añadir `avatarUrl String?` y `updatedAt`                                                                                             | DB     | S    | Schema actualizado **y** migración de datos que renombra la columna conservando los hashes |
| DB-05     | ⬜    | —     | Migración inicial versionada (`prisma migrate dev --name init`) y commitear `prisma/migrations`                                                                                                                 | DB     | M    | Carpola de migraciones en git                                                              |
| DB-06     | ⬜    | —     | Cambiar el arranque de producción a `prisma migrate deploy` (Dockerfile + compose)                                                                                                                              | DB     | S    | Sin `db push` en ningún sitio                                                              |
| DB-07     | ✅    | enogueir     | Script de reset de BD para dev (`make fclean`) que no dependa del volumen viejo                                                                                                                               | DB     | XS   | Rebuild limpio y rápido                                                                    |
| INF-01    | ⬜    | —     | Verificar toolchain local (Node 20+, pnpm 12, Docker) y documentar versiones                                                                                                                                    | INFRA  | XS   | Versiones anotadas en el README                                                            |
| INF-02    | ⬜    | —     | Arreglar permisos de `backend/node_modules`; que corran `build`, `typecheck`, `lint`, `test` en local                                                                                                           | INFRA  | S    | Los 4 scripts salen en verde en local                                                      |
| INF-03    | 🟡    | enogueir     | Ejecutar `make` y `make dev`; documentar ambos modos en la wiki                                                                                                                                                 | INFRA  | XS   | Instrucciones copiadas/pegadas en wiki                                                     |
| INF-04    |  ✅   | enogueir     | Levantar instalación limpia (`make fclean && make`) y confirmar 4 contenedores `healthy`                                                                                                                        | INFRA  | S    | `make ps` muestra los 4 en healthy                                                         |
| INF-09    | ⬜    | —     | Auditar `.gitignore`: ni `.env`, ni certs, ni `node_modules`, ni logs                                                                                                                                           | INFRA  | XS   | `git status` limpio tras un build completo                                                 |
| INF-13    | ✅    | enogueir     | Verificar en build limpio que `argon2` (módulo nativo) compila y carga dentro del contenedor                                                                                                                    | INFRA  | S    | `node -e "require('argon2')"` dentro de `ft_backend` funciona                              |
| QA-01     | ⬜    | —     | Script de verificación: install → build → typecheck → lint → tests de ambos proyectos                                                                                                                           | QA     | S    | Un comando valida todo                                                                     |
| DOC-02    | ⬜    | ozamora-     | `README.md` raíz: cabecera obligatoria en cursiva + descripción + instrucciones + prerequisites                                                                                                                 | DOC    | M    | Un clone limpio arranca con un comando                                                     |

_Al cerrar este bloque debe quedar resuelta la base técnica para trabajar con seguridad: validación activa, sin endpoints de depuración, sin fugas de emails, con el repo reproducible, el build limpio y la estrategia de trabajo/documentación mínimamente acordada._

## Bloque 1

_Núcleo compartido._

| ID        | Check | Login | Tarea                                                                                                                                                  | Capas  | Est. | Hecho cuando                                             |
| --------- | ----- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------ | ---- | -------------------------------------------------------- |
| SHR-02    | ⬜    | —     | Implementar los tipos base: `UserPublic`, `AuthUser`, `PlayerDTO`, `BombDTO`, `TileDTO`, `GameState`, `ClientToServerEvents`, `ServerToClientEvents`   | BE, FE | M    | El mismo tipo compila en ambos proyectos                 |
| SHR-05    | 🟡    | ozamora-, brivera     | Crear estructura frontend `src/{api,components,pages,stores,game,locales,types}`                                                                       | FE     | S    | Carpetas creadas + README de cada una                    |
| SHR-07    | ⬜    | —     | Checklist de revisión por capa (qué debe mirar el revisor en DB / BE / FE / INFRA)                                                                     | —      | XS   | Checklist usada en 3 reviews reales                      |
| SHR-08    | ⬜    | —     | Cargar todas las IDs de este documento al tablero (GitHub Projects) con columnas y etiquetas                                                           | —      | XS   | Enlace al tablero en la wiki                             |
| DB-02     | ⬜    | —     | Decidir el modelado de OAuth (`oauthProvider`/`oauthId` con índice único compuesto o tabla propia)                                                     | DB     | S    | Decisión documentada + aplicada                          |
| DB-03     | ⬜    | —     | Índices y constraints: `Friendship(userId,status)`, `ChatMessage(senderId,receiverId,createdAt)`, `MatchPlayer(userId)`, unique en OAuth               | DB     | S    | Explain plan de las consultas críticas sin seq scan      |
| DB-04     | ⬜    | —     | Tabla/columnas de configuración de partida si hacen falta para personalización                                                                         | DB     | S    | Soporta blast radius, bombas, velocidad                  |
| DB-08     | ⬜    | —     | `PrismaService`: `enableShutdownHooks`, log de queries lentas, healthcheck de conexión                                                                 | DB     | S    | Cierre limpio y query lenta visible en log               |
| DB-09     | ⬜    | —     | Servicios de acceso a datos por dominio (users, matches, chat, friends, achievements) para no filtrar Prisma a los controladores                       | DB     | M    | Ningún controlador importa `@prisma/client`              |
| DB-10     | ⬜    | —     | Tests de acceso a datos (unit con mock + e2e contra Postgres de test)                                                                                  | DB     | M    | `pnpm test` cubre los repositorios                       |
| DB-11     | ⬜    | —     | Seed de logros y catálogos base (`first_blood`, `survivor`, `hat_trick`…)                                                                              | DB     | M    | `prisma/seed.ts` versionado                              |
| DB-12     | ⬜    | —     | ERD del esquema en Mermaid, listo para el README                                                                                                       | DOC    | S    | Diagrama pegado en el README                             |
| AUTH-B-01 | ⬜    | —     | Instalar lo que falta: `@nestjs/jwt`, `@nestjs/passport`, `passport-jwt`, `cookie-parser` _(argon2, `class-validator` y `class-transformer` ya están)_ | BE     | S    | Deps en `package.json` y módulo importable               |
| AUTH-B-02 | ⬜    | —     | Completar DTOs: `LoginDto` y refinar `RegisterDto` (username sin espacios, password con regla de complejidad)                                          | BE     | S    | Tests de DTO válidos e inválidos en verde                |
| AUTH-B-14 | ⬜    | —     | Filter global de excepciones con formato de error uniforme `{ statusCode, error, message }` para que el frontend pueda mapear errores                  | BE     | S    | Ningún endpoint devuelve dos formatos distintos de error |
| FE-01     | 🟡    | ozamora-, brivera   | Tailwind instalado y configurado (PostCSS, autoprefixer, tema y paleta)                                                                                | FE     | S    | Clases utilitarias funcionando                           |
| RT-01     | ⬜    | —     | Instalar `@nestjs/websockets`, `@nestjs/platform-socket.io`, `socket.io`                                                                               | RT     | S    | Gateway mínimo levanta y acepta conexiones               |
| INF-06    | ⬜    | —     | Unificar el nombre del servicio de BD (`postgres` vs `database`) en compose, Makefile, README y wiki                                                   | INFRA  | XS   | Un solo nombre en todo el repo                           |
| INF-07    | ⬜    | —     | Ajustar Nginx para WS de larga duración (`proxy_read_timeout`, `proxy_buffering off`, `client_max_body_size` para avatares)                            | INFRA  | XS   | Partida de 5+ min sin cortes de socket                   |
| INF-08    | ⬜    | —     | Documentar variables por servicio y qué es obligatorio en producción                                                                                   | INFRA  | S    | Tabla en wiki: var → servicio → obligatoriedad           |
| INF-11    | ⬜    | —     | Health check real: `GET /api/health` consulta la BD y devuelve estado por servicio                                                                     | INFRA  | S    | Respuesta incluye estado de DB                           |
| INF-12    | ⬜    | —     | Documentar limitaciones de los certificados autofirmados y cómo regenerarlos                                                                           | INFRA  | XS   | Sección "HTTPS en local" en wiki                         |

_Al cerrar este bloque ya deben existir los contratos compartidos y el esqueleto común del proyecto: tipos base, estructura de carpetas, configuración Prisma más madura y una revisión técnica suficiente para que el resto del equipo no improvise contratos ni rutas de código._

## Bloque 2

_Auth end-to-end + shell de la app._

| ID        | Check | Login | Tarea                                                                                                            | Capas   | Est. | Hecho cuando                                                     |
| --------- | ----- | ----- | ---------------------------------------------------------------------------------------------------------------- | ------- | ---- | ---------------------------------------------------------------- |
| AUTH-B-04 | ⬜    | —     | Terminar `register`: escribir en `passwordHash` (ver `DB-01`), transacción, mensaje de error estable, tests      | BE      | M    | Registro OK, 409 en duplicado y usuario persistido solo con hash |
| AUTH-B-05 | ⬜    | —     | `AuthService.login` + `POST /api/auth/login` (mensaje genérico, sin filtrar si el usuario existe)                | BE      | M    | Credenciales malas → 401 genérico                                |
| AUTH-B-06 | ⬜    | —     | Firmar JWT y emitir cookie `HttpOnly` + `Secure` + `SameSite=Lax` + `Path=/`, con expiración definida            | BE      | M    | `Set-Cookie` correcto en la respuesta                            |
| AUTH-B-07 | ⬜    | —     | `JwtStrategy` + `JwtAuthGuard` que lee el token de las cookies                                                   | BE      | M    | Ruta protegida sin cookie → 401                                  |
| AUTH-B-08 | ⬜    | —     | `GET /api/auth/me` (nunca expone `passwordHash`) y `POST /api/auth/logout` (limpia cookie)                       | BE      | S    | `/me` devuelve solo campos públicos                              |
| AUTH-B-09 | ⬜    | —     | `GET /api/auth/status` público (hay sesión o no)                                                                 | BE      | XS   | 200 siempre, con `{authenticated:boolean}`                       |
| AUTH-B-10 | ⬜    | —     | Decoradores `@CurrentUser()` y `@Public()` + guard global con rutas públicas por defecto                         | BE      | S    | Todo nuevo endpoint queda protegido por defecto                  |
| AUTH-B-11 | ⬜    | —     | Hardening: helmet, límite de tamaño de body, rate limit en `/auth/login` y `/auth/register`                      | BE      | S    | 429 tras N intentos; headers de helmet presentes                 |
| AUTH-B-12 | ⬜    | —     | Tests unitarios (hash/verify, expiración, DTOs) y e2e del flujo completo con cookies                             | QA      | M    | Suite e2e en verde                                               |
| AUTH-B-13 | ⬜    | —     | Código de error estable para sesión expirada (p. ej. `SESSION_EXPIRED`) que el front pueda diferenciar           | BE      | XS   | Front distingue "expirada" de "sin sesión"                       |
| AUTH-F-01 | 🟡     | ozamora-, brivera     | Instalar `axios`, `zustand`, `react-router-dom`, `socket.io-client`                                              | FE      | S    | Deps instaladas y `pnpm run build` en verde                      |
| AUTH-F-02 | ⬜    | —     | `src/api/client.ts`: `baseURL` desde `VITE_API_URL`, `withCredentials:true`, interceptor de 401                  | FE      | S    | Ningún componente hace `fetch` a pelo                            |
| AUTH-F-03 | ⬜    | —     | `useAuthStore` (user, isLoading, error) + `checkAuth()` en el arranque de la app                                 | FE      | M    | F5 mantiene la sesión si la cookie es válida                     |
| AUTH-F-04 | ⬜    | —     | Página de login: validación de formulario, estados de carga y error, foco al error                               | FE      | M    | Login válido → ruta de juego                                     |
| AUTH-F-05 | ⬜    | —     | Página de registro: validación (email, username, contraseña, confirmación) y feedback de errores del server      | FE      | M    | Errores del backend se muestran sin crashear                     |
| AUTH-F-06 | ⬜    | —     | `<ProtectedRoute>` + redirección con `?redirect=` para volver a la ruta pedida                                   | FE      | S    | Ruta protegida sin sesión → `/login` y vuelve al destino         |
| AUTH-F-07 | ⬜    | —     | Manejo de sesión expirada: limpiar store, aviso y redirección                                                    | FE      | S    | Al expirar el JWT el usuario vuelve a login limpio               |
| AUTH-F-08 | ⬜    | —     | Test manual documentado: registro → login → F5 → sesión persistente (cookie HttpOnly no visible en JS)           | QA      | XS   | Checklist en verde y video/screenshot                            |
| FE-02     | ⬜    | —     | Design system mínimo: `Button`, `Input`, `Card`, `Modal`, `Toast`, `Badge`, `Spinner`, `Avatar`, `Tabs`, `Table` | FE      | M    | 10 componentes reutilizables (módulo menor)                      |
| FE-03     | ⬜    | —     | Layout shell: Navbar + Footer con enlaces legales + contenedor responsive                                        | FE      | M    | Navegación real en todas las vistas                              |
| FE-04     | ⬜    | —     | Router con rutas y pantalla 404 / error boundary                                                                 | FE      | M    | URL desconocida muestra 404                                      |
| FE-05     | ⬜    | —     | Estados de carga (skeletons) y manejo global de errores                                                          | FE      | S    | Ninguna acción deja la UI colgada                                |
| FE-08     | ⬜    | —     | Responsive: revisión en móvil y tablet de todas las vistas                                                       | FE      | S    | Sin desbordes horizontales                                       |
| FE-09     | ⬜    | —     | Sustituir el starter de Vite (`App.tsx`) por el shell real y borrar assets del scaffold                          | FE      | S    | No queda rastro de "Get started"                                 |
| FE-10     | 🟡     | ozamora-, brivera     | Branding: favicon, título y textos de cabecera propios                                                           | FE      | XS   | Identidad del proyecto en el navegador                           |
| RT-02     | ⬜    | —     | `EventsGateway` base con `handleConnection` / `handleDisconnect` y namespace                                     | RT      | M    | Reconexión y cierre sin fugas                                    |
| RT-03     | ⬜    | —     | Autenticar el handshake: parsear cookie del handshake, validar JWT, rechazar con `next(error)`                   | RT      | M    | Socket sin cookie válida no entra                                |
| RT-04     | ⬜    | —     | Eventos `ping`/`pong` y `server_time` para medir latencia                                                        | RT      | S    | Latencia medida desde el navegador vía Nginx                     |
| RT-05     | ⬜    | —     | Registro de sockets por usuario y presencia (mapa `userId → sockets`)                                            | RT      | M    | Varias pestañas del mismo usuario no rompen el estado            |
| RT-06     | ⬜    | —     | Validación de payloads WS con los mismos esquemas que REST                                                       | RT      | S    | Payload inválido → error, no excepción                           |
| RT-07     | ⬜    | —     | Manejo de errores de WS: eventos desconocidos, excepciones y rate limit por socket                               | RT      | S    | Errores visibles en log, sin tumbar el gateway                   |
| RT-08     | ⬜    | —     | Reconexión y resync: al volver, el cliente pide el estado y lo recibe completo                                   | RT      | M    | Cliente reconectado ve el estado correcto                        |
| RT-09     | ⬜    | —     | Tests e2e de gateway (supertest + socket.io-client con cookie en handshake)                                      | QA      | M    | Suite en verde                                                   |
| RT-10     | ⬜    | —     | Instrumentación: latencia por evento, conexiones activas, logging estructurado                                   | RT      | S    | Métricas visibles en `/api/health` o log                         |
| RT-11     | ⬜    | —     | Documentar el contrato de eventos (evento → payload → respuesta → quién lo escucha)                              | DOC     | S    | Tabla en wiki                                                    |
| RT-F-01   | ⬜    | —     | `useSocketStore`: instancia única, ciclo de vida y estado de conexión                                            | FE      | M    | Un solo socket por pestaña                                       |
| RT-F-02   | ⬜    | —     | Conectar solo si hay sesión; reconexión con backoff exponencial                                                  | FE      | S    | Reconecta solo tras caída de red                                 |
| RT-F-03   | ⬜    | —     | Indicador online/offline en la Navbar                                                                            | FE      | S    | Punto verde/rojo real                                            |
| RT-F-04   | ⬜    | —     | Hook tipado `useSocketEvent(event, handler)` para evitar listeners duplicados                                    | FE      | S    | Sin listeners huérfanos al desmontar                             |
| RT-F-05   | ⬜    | —     | Medidor de latencia en modo debug (`?debug=1`)                                                                   | FE      | XS   | ms de latencia visibles                                          |
| USER-B-01 | ⬜    | —     | `UsersModule` + `UsersService`: faltan los DTO de perfil y hay que dejar de filtrar emails                       | BE      | M    | Módulo registrado en `app.module.ts`                             |
| USER-B-02 | ⬜    | —     | `GET /api/users/me` y `PATCH /api/users/me` (username, avatarUrl)                                                | BE      | M    | Editar perfil persiste y se refleja en `/me`                     |
| USER-B-03 | ⬜    | —     | `GET /api/users/:username` perfil público (sin email, sin hash)                                                  | BE      | S    | 404 si no existe; nunca filtra email                             |
| INF-05    | ⬜    | —     | Verificar HTTPS y WSS a través de Nginx (8443) con curl y navegador                                              | INFRA   | S    | `curl -k https://localhost:8443/api/health` → 200                |
| INF-10    | ⬜    | —     | Script de seed ejecutable en dev (usuarios demo, logros base)                                                    | INFRA   | M    | `make seed` deja datos de prueba                                 |
| QA-02     | ⬜    | —     | Tests e2e del flujo de auth: registro → login → cookie → `/me` → logout                                          | QA      | M    | Suite e2e en verde                                               |
| DOC-01    | ⬜    | —     | Páginas `/terms-of-service` y `/privacy-policy` con contenido real y enlaces en el footer (**obligatorio 42**)   | FE, DOC | M    | Ambas visibles desde el footer, con texto propio                 |

_Al cerrar este bloque ya debe existir la base de autenticación completa, el arranque de la app con shell real, la navegación protegida, la sesión persistente por cookie y la base del gateway real-time. Es el punto en el que el proyecto deja de ser starter y empieza a parecer una app conectada de verdad._

## Bloque 3

_Vertical jugable mínima._

| ID         | Check | Login | Tarea                                                                                   | Capas | Est. | Hecho cuando                                           |
| ---------- | ----- | ----- | --------------------------------------------------------------------------------------- | ----- | ---- | ------------------------------------------------------ |
| GAME-B-01  | ⬜    | —     | `GameModule` + registro de partidas en memoria                                          | BE    | M    | Se pueden crear y destruir partidas                    |
| GAME-B-02  | ⬜    | —     | Generación de mapa: simetría, spawns seguros, muros irrompibles y rompibles             | BE    | M    | Mapas reproducibles con seed                           |
| GAME-B-03  | ⬜    | —     | Representación de la cuadrícula + helpers de coordenada ↔ tile                          | BE    | M    | Consultas de tile tipadas y testables                  |
| GAME-B-04  | ⬜    | —     | Loop autoritativo de 20–30 ticks/s con arranque y parada por partida                    | BE    | M    | Tick constante medido, sin drift ni timers huérfanos   |
| GAME-B-05  | ⬜    | —     | Movimiento validado en servidor: colisión con muros y jugadores, velocidad configurable | BE    | L    | El cliente no puede atravesar muros ni otros jugadores |
| GAME-B-06  | ⬜    | —     | Bombas: límite por jugador, temporizador y propagación en cruz con alcance              | BE    | L    | Alcance configurable y correcto en cada dirección      |
| GAME-B-07  | ⬜    | —     | Explosiones: destrucción de bloques alcanzables, daño y eliminación                     | BE    | L    | Cadena de explosiones correcta y test de casos límite  |
| GAME-B-08  | ⬜    | —     | Casos límite: bomba bajo el jugador, doble explosión, jugador atrapado                  | BE    | M    | Sin crashes ni estados imposibles                      |
| GAME-B-09  | ⬜    | —     | Condiciones de victoria/derrota y cierre de partida                                     | BE    | M    | La partida termina y anuncia ganador                   |
| GAME-B-10  | ⬜    | —     | Broadcast de estado por tick + eventos discretos (bomba, explosión, muerte)             | RT    | M    | El cliente se reconstruye solo con lo recibido         |
| GAME-B-11  | ⬜    | —     | Anti-cheat: el cliente solo manda intención; validar rangos y tamaño de mensajes        | BE    | M    | Payload manipulado se rechaza                          |
| GAME-B-12  | ⬜    | —     | Tests unitarios deterministas del loop (reloj inyectado) para colisión y explosión      | QA    | L    | Casos límite cubiertos sin esperas reales              |
| GAME-F-01  | ⬜    | —     | `GameViewport` con Pixi: init, `ResizeObserver`, cleanup completo                       | FE    | M    | Canvas único, se destruye al salir                     |
| GAME-F-02  | ⬜    | —     | Escena del mapa: capas de tiles, carga de assets yplaceholders                          | FE    | M    | Mapa visible y escalable                               |
| GAME-F-03  | ⬜    | —     | Render de jugadores (posición interpolada, color e id)                                  | FE    | M    | Los 4 jugadores se distinguen                          |
| GAME-F-04  | ⬜    | —     | Render de bombas con temporizador y animación de explosión                              | FE    | M    | Animaciones sincronizadas con el server                |
| GAME-F-05  | ⬜    | —     | Interpolación de posiciones entre estados para evitar tirones                           | FE    | M    | Movimiento fluido con latencia                         |
| GAME-F-06  | ⬜    | —     | Input de teclado → `player_move` / `drop_bomb` (con `preventDefault`)                   | FE    | M    | Se controla sin scroll ni repeat espurio               |
| GAME-F-07  | ⬜    | —     | HUD: vida, bombas, alcance, tiempo y jugadores restantes                                | FE    | M    | HUD refleja el estado real                             |
| GAME-F-08  | ⬜    | —     | Pantallas de muerte, victoria y derrota, y vuelta al lobby                              | FE    | S    | Flujo de fin de partida completo                       |
| GAME-F-09  | ⬜    | —     | Rendimiento: medir FPS, pooling de objetos y sin recrear texturas por frame             | FE    | M    | 60 FPS estables con 4 jugadores                        |
| GAME-F-10  | ⬜    | —     | Escala del canvas y assets de mejor calidad (opcional)                                  | FE    | S    | Se ve bien a distintos tamaños                         |
| GAME-F-11  | ⬜    | —     | Overlay de reconexión durante una caída de red                                          | FE    | S    | El jugador no pierde la partida en silencio            |
| GAME-F-12  | ⬜    | —     | Prueba manual de 4 clientes sincronizados sin desync                                    | QA    | M    | 4 ventanas, 0 desync, documentado                      |
| LOBBY-B-01 | ⬜    | —     | Sala en memoria: id, jugadores, slots, estado y configuración                           | BE    | M    | Estructura probable y con TTL                          |
| LOBBY-B-02 | ⬜    | —     | Eventos de sala: crear, unirse, salir, listar (con límite de 4)                         | RT    | M    | 5º jugador rechazado con error claro                   |
| LOBBY-B-03 | ⬜    | —     | Ready/unready + arranque cuando hay mínimo de jugadores                                 | RT    | S    | Cuenta atrás y arranque                                |
| LOBBY-F-01 | ⬜    | —     | Vista de salas: listar, crear, unirse, con estado en vivo                               | FE    | M    | Refleja cambios sin recargar                           |
| LOBBY-F-02 | ⬜    | —     | Sala de espera: slots, ready, countdown y chat rápido                                   | FE    | M    | Se ve quién está listo y cuántos faltan                |

_Cuando este bloque esté cerrado ya debería existir una vertical jugable mínima: salas, entrada a partida, mapa reproducible, movimiento, bombas, explosiones, muerte, victoria, cliente visual y una base de lobby suficiente para empezar a probar el juego en serio._

## Bloque 4

_Producto social y persistencia de partida._

| ID         | Check | Login | Tarea                                                                                    | Capas  | Est. | Hecho cuando                                     |
| ---------- | ----- | ----- | ---------------------------------------------------------------------------------------- | ------ | ---- | ------------------------------------------------ |
| CHAT-B-01  | ⬜    | —     | `ChatService` + persistencia de `ChatMessage` (REST + eventos)                           | BE, DB | M    | Mensajes sobreviven a recargar                   |
| CHAT-B-02  | ⬜    | —     | Chat global por broadcast con validación de longitud y saneado                           | RT     | S    | Límite aplicado y texto saneado                  |
| CHAT-B-03  | ⬜    | —     | Mensajes privados 1-a-1 por socket con confirmación de entrega                           | RT     | M    | Solo los dos extremos reciben el mensaje         |
| CHAT-B-04  | ⬜    | —     | Historial de conversación paginado (global y privado)                                    | BE     | S    | Scroll hacia arriba carga más                    |
| CHAT-B-05  | ⬜    | —     | Indicador de "escribiendo…" con throttle en servidor                                     | RT     | S    | No se inunda por escribir rápido                 |
| CHAT-B-06  | ⬜    | —     | Anti-spam: rate limit por usuario y longitud máxima                                      | BE     | S    | 429 y mensaje de espera                          |
| CHAT-B-07  | ⬜    | —     | Bloquear usuario impide recibir/enviar mensajes                                          | BE     | S    | Bloqueo efectivo en ambos sentidos               |
| CHAT-F-01  | ⬜    | —     | `useChatStore` + `chatApi`                                                               | FE     | S    | Estado accesible desde cualquier vista           |
| CHAT-F-02  | ⬜    | —     | Chat global con autoscroll y estado vacío                                                | FE     | M    | Mensajes nuevos sin recargar                     |
| CHAT-F-03  | ⬜    | —     | Chat privado con lista de conversaciones y contador de no leídas                         | FE     | M    | No se mezclan conversaciones                     |
| CHAT-F-04  | ⬜    | —     | Chat integrado dentro de la vista de partida y de la sala                                | FE     | S    | Se usa durante la partida                        |
| CHAT-F-05  | ⬜    | —     | Indicador de escribiendo y badge de no leídas (bonus)                                    | FE     | S    | Señal visible en la lista                        |
| CHAT-F-06  | ⬜    | —     | Renderizado seguro (sin `dangerouslySetInnerHTML` sin sanear) + test de XSS              | QA     | S    | Un `<script>` enviado aparece como texto         |
| USER-B-04  | ⬜    | —     | Buscar usuarios con paginación y filtro                                                  | BE     | S    | `?q=&page=&limit=` responde paginado             |
| USER-B-05  | ⬜    | —     | `FriendshipService`: solicitar, aceptar, rechazar, eliminar, bloquear                    | BE     | M    | Máquina de estados completa                      |
| USER-B-06  | ⬜    | —     | `GET /api/users/me/friends` con estado online de cada amigo                              | BE     | S    | Lista con online/offline real                    |
| USER-B-07  | ⬜    | —     | Servicio de presencia: marcar online al conectar socket y offline con gracia             | BE     | S    | Desconexiones no dejan usuarios "online" eternos |
| USER-B-08  | ⬜    | —     | Subida de avatar (multipart, validar tipo/tamaño, almacenamiento y fallback por defecto) | BE     | M    | Avatar visible; archivo inválido → 400           |
| USER-B-09  | ⬜    | —     | Reglas de username: unicidad, cambios reserved, longitud y caracteres                    | BE     | S    | Nombres duplicados o inválidos → 400/409         |
| USER-B-10  | ⬜    | —     | Tests e2e de amistades: auto-amistad, duplicado, bloqueado, no autorizado                | QA     | M    | Matriz de casos cubierta                         |
| USER-F-01  | ⬜    | —     | Página de perfil público con estadísticas (placeholder OK al principio)                  | FE     | M    | Perfil accesible desde el chat y el leaderboard  |
| USER-F-02  | ⬜    | —     | Perfil propio editable: username, avatar con preview y progreso de subida                | FE     | M    | Cambios reflejados sin recargar                  |
| USER-F-03  | ⬜    | —     | `useUsersStore` + `usersApi` (perfil, búsqueda, amigos, avatar)                          | FE     | S    | Sin fetches sueltos en componentes               |
| USER-F-04  | ⬜    | —     | Lista de amigos con punto online/offline actualizado por socket                          | FE     | M    | El estado cambia sin recargar                    |
| USER-F-05  | ⬜    | —     | Flujo de añadir amigo: buscar → enviar solicitud → ver pendientes                        | FE     | M    | Solicitud y aceptación reflected en la UI        |
| USER-F-06  | ⬜    | —     | Componente `Avatar` con fallback por defecto cuando no hay imagen                        | FE     | S    | Nunca se ve un icono roto                        |
| USER-F-07  | ⬜    | —     | Estados de carga, vacío y error en todas las vistas de usuario                           | FE     | S    | Ninguna vista queda en blanco                    |
| LOBBY-B-04 | ⬜    | —     | Kick, transferencia de host y reasignación de slots                                      | RT     | S    | El host puede salir sin bloquear la sala         |
| LOBBY-B-05 | ⬜    | —     | Desconexión en sala: liberar slot, pausa y estado para el resto                          | RT     | S    | Los demás siguen jugando                         |
| LOBBY-B-06 | ⬜    | —     | Matchmaking rápido por nivel/XP con asignación automática de sala                        | RT     | M    | Empareja porcriteria sin intervención manual     |
| LOBBY-B-07 | ⬜    | —     | Invitaciones directas a partida (a amigos o por usuario)                                 | RT     | S    | Receptor se une con un clic                      |
| LOBBY-B-08 | ⬜    | —     | Transición sala → partida: crear `Match` en BD, arrancar loop, unir a la room            | BE, RT | M    | Todos los clientes entran en la misma partida    |
| LOBBY-F-03 | ⬜    | —     | Pantalla de "conectando a partida" y errores de sala recuperables                        | FE     | S    | Error de sala no deja la pantalla en blanco      |
| LOBBY-F-04 | ⬜    | —     | Invitaciones entrantes (modal/toast) y unirse en un clic                                 | FE     | S    | Notificación visible y accionable                |
| GAME-B-13  | ⬜    | —     | Persistir resultado al terminar: `Match`, `MatchPlayer`, kills, ganador, XP              | DB, BE | M    | El historial aparece en el perfil                |
| GAME-B-14  | ⬜    | —     | Reconexión a partida en curso con tiempo de gracia                                       | RT     | M    | El jugador vuelve a su partida                   |
| GAME-B-15  | ⬜    | —     | Limpieza de partidas terminadas/abandonadas y liberación de memoria                      | BE     | S    | Sin fuga de memoria tras 100 partidas            |
| STAT-B-01  | ⬜    | —     | Servicio de estadísticas derivadas de partidas (victorias, derrotas, kills, ratio, XP)   | BE     | M    | Cálculo correcto con datos de prueba             |
| STAT-B-02  | ⬜    | —     | `GET /api/users/:username/stats` y `GET /api/users/me/matches` (historial paginado)      | BE     | S    | Endpoints responden y paginan                    |
| STAT-B-03  | ⬜    | —     | `GET /api/leaderboard` con orden por XP o victorias y filtros                            | BE     | S    | Ranking correcto con paginación                  |
| STAT-B-04  | ⬜    | —     | Recompensa de XP y subida de nivel al ganar                                              | BE     | S    | XP sube solo al ganar                            |
| STAT-B-05  | ⬜    | —     | Catálogo de logros + seeding (first_blood, survivor, hat_trick, win_streak, marathon)    | DB     | M    | 5+ logros definidos                              |
| STAT-B-06  | ⬜    | —     | Evaluación de logros al terminar partida + evento de logro desbloqueado                  | BE, RT | M    | Logro llega al cliente en vivo                   |
| STAT-B-07  | ⬜    | —     | `GET /api/users/:username/achievements` y propias                                        | BE     | S    | Logros con fecha de obtención                    |
| STAT-F-01  | ⬜    | —     | Vista de estadísticas con gráficos ligeros (CSS o librería pequeña)                      | FE     | M    | Gráficos con datos reales                        |
| STAT-F-02  | ⬜    | —     | Tabla de historial de partidas con paginación                                            | FE     | S    | Se puede paginar el historial                    |
| STAT-F-03  | ⬜    | —     | Leaderboard con el usuario actual resaltado                                              | FE     | M    | Destaca tu fila                                  |
| AI-01      | ⬜    | —     | Interfaz de bot con el mismo contrato de jugador (entrada y salida)                      | BE     | M    | Bot se mueve con las mismas reglas que un humano |
| AI-02      | ⬜    | —     | Pathfinding A\* o BFS sobre la cuadrícula con obstáculos dinámicos                       | BE     | M    | Encuentra rutas válidas                          |
| QA-03      | ⬜    | —     | Tests e2e de partida completa: 2 clientes → lobby → partida → fin → estadísticas         | QA     | L    | Flujo cubierto de punta a punta                  |
| QA-04      | ⬜    | —     | Cero errores ni warnings en la consola de Chrome en todas las vistas                     | QA     | S    | Checklist por vista en verde                     |

_Al finalizar este bloque ya no debería quedar ningún área social o de persistencia vacía: chat, amistades, perfiles, estadísticas y salida de partida deben convivir con el juego y no depender de mocks temporales._

## Bloque 5

_Bonus, pulido y evaluación._

| ID        | Check | Login | Tarea                                                                                  | Capas | Est. | Hecho cuando                                                |
| --------- | ----- | ----- | -------------------------------------------------------------------------------------- | ----- | ---- | ----------------------------------------------------------- |
| AI-03     | ⬜    | —     | Evaluación de peligro: matriz de zonas de explosión con temporizadores de bomba        | BE    | L    | El bot no muere por no esquivar                             |
| AI-04     | ⬜    | —     | Selección de objetivo: bloque rompi­ble más cercano, jugador o huida                   | BE    | M    | Decisiones con sentido                                      |
| AI-05     | ⬜    | —     | Política de decisión (huir > colocar bomba > moverse) con algo de aleatoriedad         | BE    | M    | Comportamiento no determinista pero competente              |
| AI-06     | ⬜    | —     | Relleno automático de slots con bots y dificultad configurable                         | BE    | S    | Se puede arrancar una partida solo con bots                 |
| AI-07     | ⬜    | —     | Tests: el bot no se atasca y sobrevive N ticks en mapa dado                            | QA    | M    | Tests en verde, sin flakiness                               |
| AI-08     | ⬜    | —     | Métricas "human-like": tiempo de reacción y registro de la decisión tomada             | BE    | S    | El bot se puede "explicar" en logs (módulo pide explicable) |
| TRN-B-01  | ⬜    | —     | Servicio de torneo: crear, unirse, estados (`OPEN`/`IN_PROGRESS`/`FINISHED`)           | BE    | M    | Ciclo de vida del torneo completo                           |
| TRN-B-02  | ⬜    | —     | Inscripción (8 jugadores) y emparejamientos de primera ronda (4 partidas)              | BE    | M    | Ronda 1 generada automáticamente                            |
| TRN-B-03  | ⬜    | —     | Progresión de rondas hasta la final y campeón                                          | BE    | L    | Un ganador tras todas las rondas                            |
| TRN-B-04  | ⬜    | —     | Persistencia de rondas y resultados + consulta de historial                            | DB    | M    | Historial consultable                                       |
| TRN-B-05  | ⬜    | —     | Notificación de "tu turno" y arranque automático al terminar cada ronda                | RT    | S    | Los jugadores saber que les toca                            |
| TRN-F-01  | ⬜    | —     | Lista de torneos, crear/unirse y contador de participantes                             | FE    | M    | Visible y usable                                            |
| TRN-F-02  | ⬜    | —     | Vista del bracket (rondas, cruces, ganadores)                                          | FE    | M    | Se entiende de un vistazo                                   |
| TRN-F-03  | ⬜    | —     | Pantalla de espera/turno y resultado final del torneo                                  | FE    | M    | Flujo completo visible                                      |
| GAME-B-16 | ⬜    | —     | Personalización: blast radius, nº de bombas, velocidad y velocidad de tick por partida | BE    | M    | Configuración aplica en partida                             |
| GAME-B-17 | ⬜    | —     | Power-ups / bloques especiales (bonus)                                                 | BE    | M    | Recogibles con efecto real                                  |
| STAT-F-04 | ⬜    | —     | Vista de logros (bloqueado/desbloqueado) y toast al desbloquear en partida             | FE    | M    | Toast + perfil actualizado                                  |
| STAT-F-05 | ⬜    | —     | Indicador de nivel y progreso de XP en perfil y navbar                                 | FE    | S    | Barra de progreso visible                                   |
| FE-06     |  🟡   | ozamora-, brivera     | `locales/{es,en,fr}.ts` + `useLanguageStore` + selector de idioma                      | FE    | M    | Tres idiomas cambiables en caliente                         |
| FE-07     | ⬜    | —     | Accesibilidad básica: foco visible, labels, contraste y teclado en menús y modales     | FE    | M    | Se navega todo con teclado                                  |
| QA-05     | ⬜    | —     | Prueba multiusuario: 4 navegadores, partida completa, sin desync ni corrupción         | QA    | L    | Grabado y documentado (**requisito 42**)                    |
| QA-06     | ⬜    | —     | Prueba de reconexión: cortar backend, reconectar y recuperar la partida                | QA    | M    | El jugador vuelve a su partida                              |
| QA-07     | ⬜    | —     | Revisión de seguridad: cookies, headers, helmet, validación de inputs, secretos        | QA    | M    | Sin hallazgos abiertos                                      |
| QA-08     | ⬜    | —     | Rendimiento: 4 clientes, latencia media, tamaño de mensajes y FPS                      | QA    | M    | Números medidos y documentados                              |
| QA-09     | ⬜    | —     | Accesibilidad básica: navegación por teclado y reader + revisión de contraste          | QA    | S    | Sin bloqueos para teclado                                   |
| QA-10     | ⬜    | —     | Checklist final de Definition of Done con evidencia por punto del subject              | QA    | S    | Cada punto tiene captura o log                              |
| DOC-03    | ⬜    | —     | README: roles del equipo, metodología y herramientas de PM                             | DOC   | S    | Responde a las preguntas de evaluación                      |
| DOC-04    | ⬜    | —     | README: ERD del esquema y features mapeadas a cada responsable                         | DOC   | M    | Diagrama + tabla de features                                |
| DOC-05    | ⬜    | —     | README: tabla módulo → puntos, justificación técnica y uso de IA                       | DOC   | M    | Todas las notas del subject cubiertas                       |
| DOC-06    | ⬜    | —     | README: contribuciones individuales y retos superados                                  | DOC   | M    | Uno por persona, específico                                 |
| DOC-07    | ⬜    | —     | Wiki: actualizar `HOME`, `ROADMAP` y `FASE1` con el estado real y enlaces              | DOC   | S    | La wiki no contradice el código                             |
| DOC-08    | ⬜    | —     | Guía de contribución y proceso de PR en la wiki                                        | DOC   | S    | Sigue el flujo un contributor nuevo                         |
| DOC-09    | ⬜    | —     | Ensayo de defensa: guion de demo de 5–8 min + FAQ de evaluación                        | DOC   | M    | Ensayo hecho por el equipo                                  |

_Este último bloque queda para cerrar valor extra y dejar el proyecto presentable: bonus elegidos, QA de demo, accesibilidad, seguridad, rendimiento y documentación final. Si algo llega aquí sin criterio de aceptación claro, todavía no debería moverse a Done._

## Guía rápida

1. Mira el índice y entra al bloque que toque ahora.
2. Recorre cada bloque de arriba a abajo: el orden ya está pensado para desbloquear trabajo sin saltos.
3. Usa `✅` cuando una tarea esté lista o cerrada, `🟡` cuando esté en progreso y `❌` si se rechaza o se aparca.
4. Rellena `Login` con la persona que la está llevando.
5. Antes de mover una tarea a Done, revisa que cumple literalmente el campo `Hecho cuando`.
6. Si una tarea depende de algo anterior, no la tomes todavía aunque esté visible.
7. Si una persona tiene una tarea en marcha, no le asignes otra hasta que libere WIP.
