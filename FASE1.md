# Estado del Proyecto: Fase 1

## Criterio de clasificación

- **Done**: existe en el código o en la configuración y la evidencia disponible permite considerarlo implementado.
- **Partially done**: existe una base funcional o una configuración inicial, pero falta una parte importante o la verificación completa.
- **Still to do**: no existe todavía una implementación utilizable o falta realizar una tarea necesaria.
- **Pendiente de verificación**: la configuración parece correcta, pero no se pudo comprobar ejecutando el sistema en el entorno actual.

## Resumen ejecutivo

El proyecto tiene una base de infraestructura y scaffolding, pero todavía no tiene implementada la funcionalidad principal de la Fase 1. El estado real es:

- **Infraestructura base**: parcialmente completada y configurada.
- **Backend**: scaffold funcional mínimo, sin módulos de negocio, autenticación ni WebSockets.
- **Persistencia**: schema Prisma inicial, sin migraciones ni servicio Prisma integrado en NestJS.
- **Frontend**: aplicación React/Vite inicial, todavía equivalente al starter de Vite.
- **Autenticación**: no iniciada.
- **Motor de juego 2D**: no iniciado.
- **Comunicación en tiempo real**: proxy preparado, gateway y cliente inexistentes.

No debe interpretarse `Done` como “producto terminado”. En los apartados técnicos significa que la pieza base está presente; la ejecución end-to-end queda indicada de forma independiente en la checklist de verificación.

## Frontend (Cliente Visual y Motor 2D)

### Done

- React y React DOM están declarados en `frontend/package.json`.
- Vite está configurado como herramienta de desarrollo y build.
- TypeScript está configurado mediante `tsconfig.app.json` y `tsconfig.node.json`.
- ESLint está configurado.
- Existen los puntos de entrada `frontend/src/main.tsx` y `frontend/src/App.tsx`.
- Existen hojas de estilo base en `frontend/src/App.css` e `frontend/src/index.css`.
- Existen assets iniciales del scaffold (`hero.png`, `react.svg` y `vite.svg`).
- El script declarado para producción es `pnpm run build`.

### Partially done

- `App.tsx` renderiza una pantalla React, pero sigue siendo la pantalla inicial de Vite con el contador y los logos del scaffold.
- El Dockerfile del frontend está preparado para crear un bundle estático y servirlo mediante Nginx.
- La aplicación tiene una base compilable en configuración, pero el build no pudo ejecutarse en el entorno de auditoría porque el binario `node` no estaba disponible en el `PATH`.

### Still to do

#### Dependencias y estilos

- Instalar y configurar Tailwind CSS, PostCSS y Autoprefixer, o documentar la decisión de utilizar otra estrategia de estilos.
- Instalar Zustand para el estado global.
- Instalar Axios o definir una alternativa consistente para las llamadas HTTP.
- Instalar `socket.io-client`.
- Instalar Pixi.js.

#### Shell de aplicación

- Sustituir la pantalla inicial de Vite por el shell real de la aplicación.
- Crear la navegación principal.
- Crear las vistas de registro, inicio de sesión y estado de sesión.
- Mostrar el usuario autenticado, username y avatar o placeholder.
- Mostrar un indicador de conexión online/offline.
- Definir estados de carga, error, sesión expirada y usuario no autenticado.

#### Autenticación y comunicación

- Crear un store de autenticación.
- Ejecutar `GET /api/auth/me` al cargar la aplicación.
- Mantener el usuario, el estado de carga y el error de sesión.
- Crear un store de Socket.io.
- Abrir una única conexión cuando el usuario esté autenticado.
- Usar `withCredentials: true` para enviar la cookie de sesión.
- Mostrar el estado real de la conexión en la interfaz.

#### Motor 2D

- Crear el componente `GameViewport`.
- Montar una instancia de Pixi.js dentro de un contenedor React.
- Gestionar el tamaño mediante `ResizeObserver`.
- Añadir una escena animada de prueba.
- Validar que el ticker funciona con un objetivo de 60 FPS.
- Destruir la aplicación Pixi, listeners, children y canvas al desmontar.
- Evitar instancias duplicadas al cambiar de vista o durante hot reload.
- Verificar la vista en escritorio y móvil.

## Backend (Lógica de Negocio y Motor de Juego)

### Done

- NestJS está configurado en `backend`.
- Existen `main.ts`, `app.module.ts`, `app.controller.ts` y `app.service.ts`.
- `main.ts` registra el prefijo global `api`.
- Existe el endpoint `GET /api/health`, implementado en `src/health/health.controller.ts`.
- El healthcheck devuelve `{ status: 'ok' }` desde el controlador.
- Están declarados scripts de build, lint, tests unitarios y tests e2e.
- La aplicación puede escuchar en el puerto definido por `PORT`, con `3000` como valor predeterminado.

### Partially done

- El backend tiene un scaffold NestJS válido, pero `AppModule` solo importa los controladores base y el controlador de salud.
- `GET /api/` todavía devuelve la respuesta predeterminada `Hello World!`.
- Existe una carpeta `src/health`, pero no existe la estructura modular prevista bajo `src/modules`.
- La infraestructura de red contempla `/socket.io/`, pero no existe todavía un gateway Socket.io que pueda recibir conexiones.
- Hay tests base configurados, pero la ejecución no pudo validarse por un problema de permisos en `backend/node_modules`.

### Still to do

#### Organización del backend

- Crear módulos separados para autenticación, usuarios, salud y eventos.
- Definir límites claros entre controladores, servicios, DTOs, guards y persistencia.
- Mover o adaptar el healthcheck a la estructura modular definitiva.
- Sustituir el endpoint de ejemplo por endpoints de dominio reales.

#### Validación

- Instalar `class-validator` y `class-transformer`.
- Crear DTOs para los endpoints públicos.
- Registrar un `ValidationPipe` global.
- Usar como mínimo `whitelist: true` y `forbidNonWhitelisted: true`.
- Añadir tests para payloads válidos, inválidos y campos no permitidos.

#### WebSockets y motor de juego

- Instalar y configurar la dependencia de gateway Socket.io.
- Crear un gateway autenticado.
- Implementar `handleConnection`.
- Implementar `handleDisconnect`.
- Extraer la cookie de autenticación desde los headers del handshake.
- Validar el JWT antes de aceptar la conexión.
- Implementar el evento de prueba `ping` con respuesta `pong`.
- Definir los eventos iniciales del motor de juego.
- Gestionar correctamente clientes desconectados y errores de autenticación.
- Verificar el handshake pasando por Nginx y no solo contra el backend directo.

## Persistencia y Seguridad de Datos

### Done

- Prisma está instalado en el backend.
- PostgreSQL está configurado como datasource de Prisma.
- Existe `backend/prisma/schema.prisma`.
- El schema contiene modelos para `User`, `Match`, `MatchPlayer`, `Friendship`, `Tournament`, `TournamentMatch`, `Achievement`, `UserAchievement` y `ChatMessage`.
- El modelo `User` contiene al menos `id`, `username`, `email` y `createdAt`.
- Prisma Client se genera durante el proceso de build de la imagen del backend.

### Partially done

- El modelo `User` utiliza actualmente `password String?`; el roadmap necesita `passwordHash` para almacenar únicamente hashes.
- Faltan `avatarUrl` y `updatedAt` en `User`.
- La relación entre Prisma y PostgreSQL está declarada, pero no hay migraciones versionadas.
- El Dockerfile genera Prisma Client, pero el arranque ejecuta `prisma db push`, que no sustituye a un flujo de migraciones versionado.
- No existe `backend/prisma/migrations`.
- No existe todavía un `PrismaService` integrado en NestJS.

### Still to do

#### Schema y migraciones

- Cambiar `password` por `passwordHash String`.
- Añadir `avatarUrl String?`.
- Añadir `updatedAt DateTime @updatedAt`.
- Revisar índices, restricciones únicas y relaciones del schema.
- Crear la migración inicial con `prisma migrate dev --name init` en un entorno de desarrollo válido.
- Versionar la carpeta `backend/prisma/migrations`.
- Cambiar el arranque de producción a `prisma migrate deploy`.
- Definir cómo se ejecutan las migraciones en una instalación limpia.
- Verificar que el volumen existente no oculta diferencias entre schema y migraciones.

#### Integración NestJS

- Crear `PrismaService`.
- Crear `PrismaModule`.
- Exportar el módulo para los módulos que consulten la base de datos.
- Gestionar conexión y desconexión de Prisma durante el ciclo de vida de NestJS.
- Añadir tests de acceso a datos.

#### Autenticación

- Instalar y configurar Argon2id.
- Instalar y configurar JWT y las dependencias de Passport si se mantiene esa estrategia.
- Instalar y configurar `cookie-parser` o una estrategia equivalente.
- Implementar `POST /api/auth/register`.
- Validar username, email y password mediante DTOs.
- Rechazar usuarios duplicados de forma controlada.
- Hashear contraseñas antes de persistirlas.
- Implementar `POST /api/auth/login`.
- Verificar credenciales sin revelar si existe el usuario.
- Generar JWTs firmados con una clave configurada por entorno.
- Enviar el JWT en una cookie `HttpOnly`, `Secure` y `SameSite=Lax`.
- Implementar `GET /api/auth/me`.
- Crear un `JwtAuthGuard` que lea el token desde la cookie.
- No devolver nunca `passwordHash` en las respuestas.
- Añadir logout e invalidación o expiración de sesión según el diseño final.
- Añadir OAuth y 2FA solo si forman parte del alcance aprobado.

## Infraestructura y Red (DevOps)

### Done

- `docker-compose.yml` define los servicios `postgres`, `backend`, `frontend` y `nginx`.
- PostgreSQL utiliza un volumen persistente.
- El backend depende del healthcheck de PostgreSQL.
- El frontend depende del healthcheck del backend.
- Nginx escucha internamente en HTTPS mediante el puerto `443`.
- El acceso externo está publicado mediante el puerto `8443`.
- El Makefile genera certificados autofirmados en `certs`.
- Nginx redirige `/` al frontend.
- Nginx redirige `/api/` al backend.
- Nginx tiene una ubicación para `/socket.io/`.
- La configuración de Socket.io incluye las cabeceras `Upgrade` y `Connection`.
- Existe un `.env.example` en la raíz.
- La configuración de entorno se comparte con PostgreSQL y el backend.

### Partially done

- La documentación de roadmap utiliza el nombre `database`, mientras Docker Compose utiliza `postgres`.
- HTTPS está publicado externamente como `https://localhost:8443`, no directamente en el puerto `443`.
- El Dockerfile del frontend construye un bundle estático; no actúa como proxy hacia un servidor Vite de desarrollo.
- Nginx está preparado para WebSockets, pero no se puede considerar operativo hasta que exista el gateway del backend y un cliente que conecte.
- Los healthchecks y el arranque completo están declarados, pero no se verificaron en esta auditoría ejecutando todo el stack.

### Still to do

- Decidir si se mantiene `postgres` o se renombra a `database`.
- Alinear Compose, Makefile, README y Wiki con el nombre definitivo.
- Revisar el timeout de WebSocket para conexiones de larga duración.
- Confirmar las cabeceras `Upgrade` y `Connection` con una conexión real.
- Confirmar que Nginx conserva cookies y credenciales en las peticiones API.
- Confirmar que el proxy funciona con `ws` y `wss` según el entorno.
- Levantar una instalación limpia con `make` o el comando oficial definitivo.
- Confirmar que los cuatro contenedores alcanzan estado saludable.
- Confirmar `https://localhost:8443` desde un navegador.
- Confirmar `GET https://localhost:8443/api/health` con HTTP 200.
- Documentar la gestión de certificados de desarrollo y sus limitaciones.
- Documentar variables obligatorias y valores de producción seguros.

## Estado de las verificaciones ejecutadas

### Verificaciones estáticas completadas

- [x] Se revisó la estructura actual de `backend/src`.
- [x] Se revisó la estructura actual de `frontend/src`.
- [x] Se revisaron las dependencias declaradas en ambos `package.json`.
- [x] Se revisó `backend/prisma/schema.prisma`.
- [x] Se confirmó que no existe `backend/prisma/migrations`.
- [x] Se confirmó que `backend/Dockerfile` ejecuta `prisma db push --skip-generate` al arrancar.
- [x] Se confirmó que no hay gateway WebSocket en el backend.
- [x] Se confirmó que `frontend/src/App.tsx` sigue siendo el starter de Vite.
- [x] Se confirmó que no hay dependencias declaradas para Pixi.js, Zustand, Axios, Socket.io, Tailwind ni autenticación.

### Verificaciones bloqueadas por el entorno

- [ ] `pnpm run build` del backend: bloqueado por `Permission denied` al crear directorios dentro de `backend/node_modules/.pnpm`.
- [ ] Tests del backend: bloqueados por el mismo problema de permisos en `backend/node_modules`.
- [ ] `pnpm run build` del frontend: bloqueado porque el binario `node` no estaba disponible en el `PATH` del entorno de ejecución.
- [ ] Arranque completo de Docker Compose: pendiente de ejecutar en un entorno Docker funcional.
- [ ] Verificación HTTPS desde navegador: pendiente.
- [ ] Verificación WebSocket extremo a extremo: pendiente.
- [ ] Verificación de rendimiento Pixi a 60 FPS: pendiente porque Pixi.js aún no está integrado.

## Definition of Done de la Fase 1

Los tres primeros puntos están configurados en los archivos del proyecto, pero deben volver a verificarse con una ejecución limpia antes de marcarlos como completados operacionalmente.

- [ ] Una instalación limpia inicia todos los servicios con un único comando.
- [ ] Todos los contenedores alcanzan un estado saludable.
- [ ] `https://localhost:8443` carga la aplicación mediante HTTPS.
- [ ] `GET https://localhost:8443/api/health` responde con HTTP 200 y `{ "status": "ok" }`.
- [ ] La base de datos se inicializa mediante migraciones versionadas.
- [ ] El schema desplegado coincide con las migraciones versionadas.
- [ ] Se puede registrar un usuario.
- [ ] Las contraseñas se almacenan únicamente como hashes Argon2id.
- [ ] Se puede iniciar sesión con credenciales válidas.
- [ ] El login devuelve una cookie HTTP-only, Secure y SameSite adecuada.
- [ ] Credenciales inválidas producen un error controlado sin filtrar información sensible.
- [ ] `GET /api/auth/me` devuelve el usuario autenticado sin `passwordHash`.
- [ ] Un cliente autenticado establece una conexión Socket.io mediante `wss://localhost:8443/socket.io/`.
- [ ] El servidor rechaza conexiones WebSocket sin autenticación válida.
- [ ] El cliente puede intercambiar `ping` / `pong`.
- [ ] La interfaz muestra el estado online/offline real.
- [ ] La vista de juego renderiza un canvas Pixi.js estable a 60 FPS.
- [ ] El canvas se adapta al tamaño del contenedor.
- [ ] El canvas, ticker, listeners y recursos se destruyen correctamente al desmontar.
- [ ] No hay canvas duplicados después de navegar o hacer hot reload.
- [ ] No hay errores de consola, promesas rechazadas sin gestionar ni assets faltantes.

## To-do priorizado de la Fase 1

### Prioridad 0: desbloquear y verificar el entorno

- [ ] Corregir los permisos de `backend/node_modules`.
- [ ] Asegurar que Node.js y pnpm estén disponibles en el entorno de trabajo.
- [ ] Ejecutar build, lint, tests unitarios y tests e2e del backend.
- [ ] Ejecutar build, typecheck y lint del frontend.
- [ ] Ejecutar Docker Compose desde un entorno limpio.

### Prioridad 1: persistencia y autenticación

- [ ] Corregir el modelo `User`.
- [ ] Crear y versionar la migración inicial.
- [ ] Reemplazar `db push` por `migrate deploy`.
- [ ] Integrar Prisma con NestJS mediante `PrismaService` y `PrismaModule`.
- [ ] Implementar registro, login, sesión y guard JWT.
- [ ] Añadir tests de seguridad y de cookies.

### Prioridad 2: estructura backend y tiempo real

- [ ] Crear los módulos de backend.
- [ ] Activar validación global y DTOs.
- [ ] Implementar el gateway autenticado.
- [ ] Verificar `ping` / `pong` desde el navegador a través de Nginx.

### Prioridad 3: cliente visual y motor 2D

- [ ] Sustituir el starter de Vite por el shell de la aplicación.
- [ ] Añadir estado global de autenticación.
- [ ] Integrar Socket.io y el indicador de conexión.
- [ ] Integrar Pixi.js mediante `GameViewport`.
- [ ] Validar resize, cleanup, ausencia de duplicados y rendimiento.

### Prioridad 4: cierre de Fase 1

- [ ] Actualizar la documentación de nombres y puertos.
- [ ] Ejecutar el checklist completo en Docker y navegador.
- [ ] Resolver errores de consola y promesas no gestionadas.
- [ ] Marcar como completados únicamente los criterios demostrados con una verificación reproducible.