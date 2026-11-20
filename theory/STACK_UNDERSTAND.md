# Arquitectura y Stack Tecnológico: Bomberman (ft_transcendence)

## Recommended Stack

### 1. Frontend

- **UI Framework:** React (Vite template for fast builds)
- **Styling Solution:** TailwindCSS
- **Game Canvas Renderer:** Pixi.js (Alternative: Phaser.js)
- **State Management:** Zustand or React Context (for lobby/chat state)

### 2. Backend

- **Runtime & Language:** Node.js (v20+) with TypeScript
- **Framework:** NestJS
- **Transport Layer:** WebSockets via `@nestjs/websockets` (Socket.io engine)
- **Architecture Pattern:** Monolithic server-authoritative loop (server calculates tile collisions, bomb blasts, and ticks)

### 3. Database & Data Layer

- **Database Engine:** PostgreSQL 16
- **ORM Layer:** Prisma ORM
- **Migration Workflow:** `prisma db push` (sin migraciones versionadas)

### 4. Infrastructure & Security

- **Container Orchestration:** Docker Compose
- **Reverse Proxy:** Nginx (acting as SSL termination for HTTPS and WebSocket reverse proxy)
- **Authentication Flow:** JWT stored in HTTP-only, SameSite Cookies
- **Password Encryption:** Argon2id

## 1. Diagrama de Interacción Global

```text
               [ NAVEGADOR DEL JUGADOR ]
               ┌───────────────────────┐
               │    React + Tailwind   │ (UI: menús, chat, perfil)
               │      Zustand Store    │ (Estado reactivo global)
               │        Pixi.js        │ (Lienzo 2D a 60 FPS)
               └───────────┬───────────┘
                           │
                           │ HTTPS (443 / 8443) & WSS
                           ▼
               [ PUERTA DE ENTRADA: NGINX ]
               ┌───────────────────────────┐
               │ • Certificados SSL / TLS  │
               │ • Proxy HTTP y WebSockets │
               └─────────────┬─────────────┘
                             │
            ┌────────────────┴────────────────┐
            │ Red Interna Docker              │
            ▼ (HTTP /api/*)                   ▼ (WS /socket.io/*)
  [ CONTROLADORES REST ]             [ GATEWAY WEBSOCKET ]
            │                                 │
            └───────────────┬─────────────────┘
                            ▼
               [ SERVIDOR CEREBRO: NESTJS ]
               ┌───────────────────────────┐
               │ • Bucle de juego autoritativo (20-30 ticks/s)
               │ • Validación DTOs y Seguridad (Argon2id / JWT)
               └─────────────┬─────────────┘
                             │
                             ▼ Consultas tipadas
                   [ PRISMA ORM ]
                             │
                             ▼ TCP (5432)
               [ BASE DE DATOS: POSTGRESQL ]
               ┌───────────────────────────┐
               │ Usuarios y amistades      │
               └───────────────────────────┘
```

---

## 2. Componentes del Stack: Rol y Funcionamiento

### A. Frontend (Navegador)

- **React (Vite):** Gestiona la interfaz tradicional (formularios de inicio de sesión, tarjetas de perfil, lista de amigos y paneles de navegación). Vite proporciona compilación y recarga en caliente ultrarrápida sin la sobrecarga de Server-Side Rendering (SSR).

- **TailwindCSS:** Solución de estilos basada en clases utilitarias para maquetar toda la aplicación rápidamente sin lidiar con colisiones de CSS global.

- **Pixi.js:** Motor gráfico 2D acelerado por hardware (WebGL). Su única responsabilidad es pintar sobre un `<canvas>` las posiciones del mapa, las bombas y los personajes a 60 FPS estables.

- **Zustand:** Gestor de estado ligero. Almacena fuera del árbol de renderizado de React el estado de autenticación (usuario conectado) y la instancia del socket, permitiendo actualizar componentes sin forzar re-renderizados innecesarios en la pantalla.

### B. Backend (Servidor)

- **Node.js (v20+) & TypeScript:** Entorno de ejecución que comparte el mismo tipado (interfaces de datos, coordenadas y eventos) entre el cliente y el servidor.

- **NestJS:** Framework estructurado en módulos, controladores y servicios. Mantiene el código ordenado para el trabajo en equipo y centraliza la inyección de dependencias.

- **Socket.io (`@nestjs/websockets`):** Canal bidireccional en tiempo real que maneja salas de juego (`rooms`), reconexiones y sincronización de eventos entre clientes.

- **Server-Authoritative Game Loop:** Bucle en el servidor (ej. 20 a 30 ticks por segundo) que calcula la lógica de Bomberman (validación de muros, cuenta atrás de 3 segundos por bomba, cálculo de explosiones en cruz y daño). El cliente nunca decide si una bomba explota o si puede atravesar una casilla; solo envía intenciones de movimiento y obedece al servidor.

### C. Persistencia y Datos

- **PostgreSQL 16:** Base de datos relacional para almacenar información duradera: credenciales de usuarios y amistades. Las partidas y el chat viven solo en memoria (el chat global no se guarda y las partidas no se persisten).

- **Prisma ORM:** Capa intermedia que traduce modelos de TypeScript a consultas SQL seguras mediante el cliente autogenerado, evitando escribir sentencias SQL manuales.

- **Sincronización del esquema (`prisma db push`):** al arrancar, el backend aplica `schema.prisma` directamente sobre la base de datos, sin archivos de migración. Es más simple, pero no guarda historial: si un cambio borra columnas o tablas, hay que empezar desde una base vacía (`make fclean && make`). El equipo decidió no usar `prisma migrate` (2026-11-20).

### D. Infraestructura y Seguridad

- **Docker Compose:** Orquesta los 4 contenedores (`frontend`, `backend`, `postgres`, `nginx`) para que el proyecto arranque de forma limpia con un solo comando.

- **Nginx:** Proxy inverso que intercepta el puerto externo (443 / 8443). Aplica cifrado SSL/TLS (HTTPS/WSS) hacia el exterior y distribuye el tráfico interno: peticiones REST a `/api`, sockets a `/socket.io` y archivos web a la raíz `/`.

- **JWT en Cookies HTTP-only SameSite:** Tras el login, el servidor firma un token JWT y lo inyecta en una cookie protegida. El navegador la adjunta de forma automática en cada petición HTTP y en el handshake de WebSockets, impidiendo el robo de tokens mediante scripts maliciosos (XSS).

- **Argon2id:** Algoritmo resistente a ataques de fuerza bruta por GPU/ASIC utilizado para hashear las contraseñas antes de guardarlas en PostgreSQL.

---

## 3. Flujos de Comunicación Paso a Paso

### Flujo 1: Autenticación de Usuario (REST)

```text
[ Cliente (React) ]              [ Nginx ]              [ NestJS (Auth) ]        [ PostgreSQL ]
         │                           │                          │                      │
   1. Envía login                    │                          │                      │
      POST /api/auth/login ─────────►│                          │                      │
                               2. Redirige                      │                      │
                                  petición ────────────────────►│                      │
                                                                │ 3. Consulta usuario  │
                                                                │    vía Prisma ──────►│
                                                                │◄─────────────────────┘
                                                                │ 4. Valida Argon2id
                                                                │ 5. Genera JWT
                                     │◄─────────────────────────┤
                               6. Devuelve Set-Cookie           │
                                  (HttpOnly, Secure)            │
         │◄──────────────────────────┤                          │
   7. Guarda cookie en navegador     │                          │

```

---

### Flujo 2: Bucle de Juego en Tiempo Real (WebSockets)

```text
[ Jugador A (Pixi) ]          [ Nginx ]          [ NestJS (Loop) ]         [ Jugador B (Pixi) ]
         │                        │                      │                         │
   1. Pulsa "Espacio"             │                      │                         │
      emit('game:input') ────────►│                      │                         │
                            2. Redirige                  │                         │
                               paquete ─────────────────►│                         │
                                                         │ 3. Valida:              │
                                                         │    ¿Tiene bombas?       │
                                                         │    ¿Casilla libre?      │
                                                         │ 4. Registra bomba       │
                                                         │    en tick interno      │
                                                         │                         │
                                  │◄─────────────────────┤                         │
                            5. Difusión global           │                         │
                               emit('game:state')        │                         │
         │◄───────────────────────┤                      │                         │
         │                        ├───────────────────────────────────────────────►│
   6. Pixi dibuja la bomba        │                      │         6. Pixi dibuja la bomba
      en coordenada (X, Y)        │                      │            en coordenada (X, Y)
```

> El cliente manda `game:input` con `{ action: 'place-bomb' }` y el servidor difunde `game:state` 20 veces por segundo a la sala `match:<gameId>`. La cookie solo lleva `Secure` en producción. Detalle de todos los eventos: [[SOCKET_EVENTS]].
