# Guía Completa de Socket.IO: Arquitectura, Diferencias e Implementación Fullstack

Esta guía detalla el funcionamiento de Socket.IO, su comparativa con WebSocket nativo y los pasos necesarios para implementarlo de forma profesional y segura en un entorno Fullstack (NestJS en backend y React en frontend con proxy Nginx/Vite).

Las secciones 2 a 5 describen cómo está montado **en este proyecto** (`main`). Los eventos concretos están en [[SOCKET_EVENTS]].

---

## 1. Socket.IO vs. WebSocket Nativo: ¿Cuál es la diferencia?

Una confusión común es asumir que Socket.IO es simplemente una implementación de WebSockets. En realidad, **Socket.IO es una librería construida por encima de WebSocket**, añadiendo un protocolo propio de transporte y características de alto nivel.

```text
┌─────────────────────────────────────────────────────────┐
│                       Socket.IO                         │
│  (Eventos con nombre, Salas, Reconexión, Heartbeat)     │
├────────────────────────────┬────────────────────────────┤
│     Engine.IO (Motor)      │    HTTP Long-Polling       │
│  (Gestor de transporte)    │   (Fallback automático)    │
├────────────────────────────┴────────────────────────────┤
│             WebSocket Protocol (RFC 6455)               │
├─────────────────────────────────────────────────────────┤
│                          TCP                            │
└─────────────────────────────────────────────────────────┘
```

### Tabla Comparativa

| Característica                | WebSocket Nativo (`ws` / API del Navegador)                                                 | Socket.IO (`socket.io` / `socket.io-client`)                                                  |
| :---------------------------- | :------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------- |
| **Naturaleza**                | Protocolo estandarizado a nivel de transporte IETF (RFC 6455).                              | Librería completa de aplicación con protocolo propio (`Engine.IO`).                           |
| **Mecanismo de Mensajería**   | Solo envía y recibe cadenas de texto o buffers binarios planos (`ws.send(data)`).           | Sistema orientado a eventos con nombre (`emit('action', payload)`).                           |
| **Multiplexación / Canales**  | No tiene. Debes parsear un JSON manualmente para discernir el tipo de mensaje.              | Soporta namespaces y eventos nombrados nativamente.                                           |
| **Salas (_Rooms_)**           | No existen. Tienes que guardar los sockets en arrays o Sets y hacer bucles manuales.        | Integrado de serie: `socket.join('room-1')`, `to('room-1').emit()`.                           |
| **Manejo de Desconexión**     | Requiere implementar algoritmos de `ping/pong` (_heartbeat_) manuales para detectar caídas. | Detección automática de caída mediante latidos de Engine.IO.                                  |
| **Reconexión Automática**     | No tiene. Si la red cae, el socket muere; debes reintentar la conexión por código.          | Reconexión automática con retraso exponencial (_exponential backoff_).                        |
| **Compatibilidad / Fallback** | Si la red o firewall bloquea WebSockets, la conexión falla.                                 | Comienza por HTTP Long-Polling y hace un _Upgrade_ transparente a WebSocket.                  |
| **Interoperabilidad**         | Un cliente WebSocket nativo puede hablar con cualquier servidor WebSocket.                  | Un cliente nativo no puede hablar con un servidor Socket.IO (requiere su cliente específico). |

---

## 2. Cómo está montado en este proyecto

> La lista completa de eventos (qué se emite, con qué payload y a quién llega) está en [[SOCKET_EVENTS]]. Esta guía explica **cómo** está montado.

```text
Navegador                         Nginx :8443                 Backend (NestJS :3000)
─────────                         ───────────                 ──────────────────────
chatSocket  ── wss /socket.io/ ──►  location /socket.io/  ──►  namespace /chat  → ChatGateway
gameSocket  ── wss /socket.io/ ──►  (Upgrade + Connection) ──►  namespace /game  → GameGateway
                cookie access_token                             WsJwtAuthService (middleware)
```

- **Dos namespaces**, cada uno con su gateway y su socket en el cliente:
  - `/chat` (`backend/src/chat/chat.gateway.ts`): presencia, amigos, lobby y chat global.
  - `/game` (`backend/src/game/game.gateway.ts`): matchmaking y partida.
- Los dos comparten la misma conexión física (`/socket.io/`): Socket.IO multiplexa los namespaces.
- **Autenticación** con la cookie `access_token` del login, leída en el handshake. No se manda ningún token a mano.

### Dependencias reales

**Backend** (`backend/package.json`):
```bash
pnpm add @nestjs/websockets @nestjs/platform-socket.io socket.io @nestjs/jwt cookie
```
- `socket.io` y `cookie` (v2) ya traen sus tipos: no hacen falta `@types/socket.io` ni `@types/cookie`.
- No se usa `passport-jwt`: la verificación la hace `JwtService` directamente.

**Frontend** (`frontend/package.json`):
```bash
pnpm add socket.io-client zustand
```

---

## 3. Backend (NestJS)

### Archivos

| Archivo | Qué hace |
| :--- | :--- |
| `backend/src/auth/ws-jwt-auth.service.ts` | Middleware de handshake: lee la cookie, verifica el JWT y guarda `{ id, username }` en `socket.data.user` |
| `backend/src/realtime/websocket-options.ts` | Opciones CORS compartidas por los dos gateways (orígenes desde `FRONTEND_URL`) |
| `backend/src/realtime/socket-registry.service.ts` | Registro `userId → socket activo` por namespace; reemplaza el socket anterior (`session:replaced`) |
| `backend/src/chat/chat.gateway.ts` | Namespace `/chat` |
| `backend/src/game/game.gateway.ts` | Namespace `/game` |

### A. Autenticación en el handshake

El JWT se valida **antes** de aceptar la conexión, con un middleware del namespace. Si falla, el cliente recibe `connect_error` con `Unauthorized` y la conexión nunca llega a `handleConnection`:

```typescript
// backend/src/auth/ws-jwt-auth.service.ts (resumido)
attach(namespace: Namespace): void {
  namespace.use((socket, next) => {
    void this.authenticate(socket, next);
  });
}

private async authenticate(socket: Socket, next: (err?: Error) => void) {
  try {
    const cookieHeader = socket.handshake.headers.cookie ?? '';
    const token = parseCookie(cookieHeader).access_token; // de 'cookie' v2
    if (!token) return next(new Error('Unauthorized'));

    // El secreto viene del JwtModule global (AuthModule), sin fallback.
    const payload = await this.jwtService.verifyAsync<AccessTokenPayload>(token);
    socket.data.user = { id: payload.sub, username: payload.username };
    next();
  } catch {
    next(new Error('Unauthorized'));
  }
}
```

Cada gateway lo engancha en `afterInit`:

```typescript
afterInit(server: Namespace): void {
  this.wsAuth.attach(server);
}
```

### B. Estructura de un gateway

```typescript
// backend/src/chat/chat.gateway.ts (resumido)
@WebSocketGateway({ namespace: '/chat', ...websocketOptions })
export class ChatGateway implements OnGatewayInit, OnGatewayConnection, OnGatewayDisconnect {
  @WebSocketServer()
  server!: Namespace; // con namespace, es un Namespace, no un Server

  async handleConnection(client: Socket) {
    const user = client.data.user as WsUser; // ya verificado por el middleware
    this.registry.register('chat', user.id, client); // expulsa el socket anterior
    await client.join(`user:${user.id}`);            // sala personal
    // ... presencia online y aviso a amigos
  }

  @SubscribeMessage('chat:send')
  async handleSend(@ConnectedSocket() client: Socket, @MessageBody() body: unknown) {
    // El payload llega como unknown y se valida a mano (readString, longitud...).
    // La identidad sale de client.data.user, nunca del payload.
    this.server.emit('chat:message', message);
  }
}
```

- **Salas** que usa el servidor: `user:<userId>`, `lobby:<lobbyId>` y `match:<gameId>`.
- **Errores:**
  - En `/chat` se capturan y se mandan como `lobby:error` `{ message }`.
  - En `/game` se lanza `WsException` y Nest la entrega como el evento `exception`.
- **Emitir desde fuera de un gateway:** `UsersController` inyecta `ChatGateway` y usa su `server` para avisar a `user:<id>` (por ejemplo `friend:incoming_request` tras una llamada REST).

### C. Registro en módulos

```typescript
// backend/src/chat/chat.module.ts
@Module({
  imports: [AuthModule, LobbyModule, PrismaModule, RealtimeModule],
  providers: [ChatGateway],
  exports: [ChatGateway],
})
export class ChatModule {}
```

`AuthModule` exporta `JwtModule` y `WsJwtAuthService`. `RealtimeModule` exporta `SocketRegistryService`. `GameModule` importa `ChatModule` para avisar a los amigos al empezar y acabar una partida.

### D. Un socket por usuario en `/chat`

`SocketRegistryService` guarda un único socket activo por usuario en `/chat`. Si el mismo usuario abre otra conexión (otra pestaña u otro navegador), el socket anterior recibe `session:replaced` y se desconecta. `/game` no usa el registro.

> ⚠️ El equipo decidió permitir **varias pestañas** pero **un solo navegador**. Esto todavía no está implementado (`RT-05` / `AUTH-B-15` en el [[TO-DO]]).

---

## 4. Frontend (React + TypeScript)

### A. Los sockets: `frontend/src/lib/socket.ts`

Los dos sockets se crean **una sola vez** al cargar el módulo, así `React.StrictMode` no puede duplicar conexiones:

```typescript
const SOCKET_URL = import.meta.env.VITE_WS_URL || window.location.origin;

const options = {
  withCredentials: true, // manda la cookie HttpOnly en el handshake
  autoConnect: false,    // se conectan solo cuando hay sesión
  transports: ['websocket', 'polling'],
};

export const chatSocket = io(`${SOCKET_URL}/chat`, options);
export const gameSocket = io(`${SOCKET_URL}/game`, options);
```

La reconexión es la de Socket.IO por defecto (reintentos con backoff exponencial).

### B. Estado de conexión: `frontend/src/stores/useSocketStore.ts`

El store **no crea** los sockets; los conecta, los desconecta y expone el estado:

- `isConnected`: sigue a `chatSocket` (`connect`, `disconnect`, `connect_error`).
- `sessionReplaced`: pasa a `true` con `session:replaced`. Entonces `connect()` ya no reconecta y `SessionReplacedOverlay` tapa la página con un botón de recargar.
- `connect()` / `disconnect()`: abren y cierran los dos sockets. Los llama `AppLayout` cuando cambia `isAuthenticated`.

### C. Escuchar eventos sin fugas

Cada store registra sus listeners y devuelve la función que los quita, para usarla como limpieza de un `useEffect`:

```typescript
// frontend/src/features/chat/store/useChatStore.ts (resumido)
initChatListeners: () => {
  const handleIncoming = (msg: ChatMessage) =>
    set((state) => ({ messages: [...state.messages, msg] }));

  chatSocket.on('chat:message', handleIncoming);
  return () => chatSocket.off('chat:message', handleIncoming);
},
```

```tsx
// En el componente
useEffect(() => initChatListeners(), [initChatListeners]);
```

> No existe todavía un hook genérico `useSocketEvent` (`RT-F-04`): cada feature hace su `on` / `off`.

El protocolo de la partida (unirse, reconectar, enviar input) está aislado en `frontend/src/features/game/net/gameConnection.ts`.

---

## 5. Red e infraestructura

### Nginx (`nginx/nginx.conf`)

```nginx
location /socket.io/ {
    proxy_pass http://backend:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
    proxy_buffering off;
    proxy_set_header X-Real-IP $remote_addr;
}
```

- `Upgrade` y `Connection` son imprescindibles para pasar de HTTP a WebSocket.
- Los timeouts de 1 h evitan que Nginx corte una partida larga; `proxy_buffering off` evita retrasos en los mensajes.

### Vite en desarrollo (`frontend/vite.config.ts`, `make dev`)

```typescript
proxy: {
  '/socket.io': {
    target: apiProxyTarget, // el backend
    ws: true,               // proxy de WebSockets
    xfwd: true,             // manda X-Forwarded-*
  },
},
```

### CORS

Los gateways aceptan los orígenes de `FRONTEND_URL` (separados por comas). Sin esa variable:
- **desarrollo:** `http://localhost:5173` y `https://localhost:8443`;
- **producción:** solo `https://localhost:8443`.

Lo define `backend/src/realtime/websocket-options.ts`.

---

## 6. Patrones de Emisión más Usados en Socket.IO

| Objetivo                                     | Sintaxis en Servidor (NestJS / Socket.IO)      |
| :------------------------------------------- | :--------------------------------------------- |
| Enviar solo al socket emisor                 | `client.emit('event', data)`                   |
| Enviar a todos en el servidor                | `this.server.emit('event', data)`              |
| Enviar a todos excepto al emisor (Broadcast) | `client.broadcast.emit('event', data)`         |
| Enviar a todos en una sala                   | `this.server.to('room-1').emit('event', data)` |
| Enviar a la sala excepto al emisor           | `client.to('room-1').emit('event', data)`      |
