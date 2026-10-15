# Guía Completa de Socket.IO: Arquitectura, Diferencias e Implementación Fullstack

Esta guía detalla el funcionamiento de Socket.IO, su comparativa con WebSocket nativo y los pasos necesarios para implementarlo de forma profesional y segura en un entorno Fullstack (NestJS en backend y React en frontend con proxy Nginx/Vite).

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

## 2. Lo que necesitas para implementar Socket.IO

### En el Backend (NestJS / Node.js)

1. **Librerías principales:**
   ```bash
   pnpm add @nestjs/websockets @nestjs/platform-socket.io socket.io
   pnpm add -D @types/socket.io
   ```
2. **Dependencias de soporte (Auth & Cookies):**
   ```bash
   pnpm add cookie @nestjs/jwt passport-jwt
   pnpm add -D @types/cookie
   ```

### En el Frontend (React / Vite)

1. **Librería cliente:**
   ```bash
   pnpm add socket.io-client
   ```
2. **Gestión de estado global (opcional pero recomendada):** `zustand` para desacoplar los eventos del ciclo de vida de los componentes React.

### En la Red (Nginx / Vite Proxy)

Configurar el reenvío de las cabeceras HTTP de actualización (`Upgrade` y `Connection`) hacia la ruta `/socket.io/`.

---

## 3. Implementación en Backend (NestJS)

NestJS abstrae Socket.IO usando el concepto de **Gateways** (`@WebSocketGateway`).

### A. Estructura de un Gateway Autenticado

El siguiente gateway extrae y valida la cookie JWT en el handshake de la conexión, administra salas y maneja desconexiones.

```typescript
// backend/src/modules/events/events.gateway.ts
import {
  WebSocketGateway,
  WebSocketServer,
  SubscribeMessage,
  OnGatewayConnection,
  OnGatewayDisconnect,
  ConnectedSocket,
  MessageBody,
} from "@nestjs/websockets";
import { Server, Socket } from "socket.io";
import { JwtService } from "@nestjs/jwt";
import * as cookie from "cookie";

@WebSocketGateway({
  cors: {
    origin: ["https://localhost:8443", "http://localhost:5173"],
    credentials: true,
  },
  namespace: "/", // Namespace raíz
})
export class EventsGateway implements OnGatewayConnection, OnGatewayDisconnect {
  @WebSocketServer()
  server: Server;

  constructor(private readonly jwtService: JwtService) {}

  // 1. Validar conexión y autenticar mediante cookie
  async handleConnection(client: Socket) {
    try {
      const rawCookie = client.handshake.headers.cookie;
      if (!rawCookie) {
        throw new Error("No cookie found");
      }

      const parsedCookies = cookie.parse(rawCookie);
      const token = parsedCookies["access_token"]; // Nombre de vuestra cookie HttpOnly

      if (!token) {
        throw new Error("Token missing");
      }

      // Validar JWT
      const payload = await this.jwtService.verifyAsync(token, {
        secret: process.env.JWT_SECRET || "secretKey",
      });

      // Guardamos la información del usuario en el socket para reutilizarla
      client.data.user = payload;
      console.log(
        `[Socket Connected] User: ${payload.username} (${client.id})`,
      );
    } catch (err) {
      console.warn(`[Socket Rejected] Unauthorized connection: ${client.id}`);
      client.disconnect(true);
    }
  }

  // 2. Gestionar la desconexión
  handleDisconnect(client: Socket) {
    const user = client.data.user;
    if (user) {
      console.log(
        `[Socket Disconnected] User: ${user.username} (${client.id})`,
      );
    }
  }

  // 3. Manejar evento básico (Ping / Pong)
  @SubscribeMessage("ping")
  handlePing(@ConnectedSocket() client: Socket): void {
    client.emit("pong", { serverTime: Date.now() });
  }

  // 4. Unirse a una sala específica (ej. Partida de Bomberman)
  @SubscribeMessage("join_room")
  handleJoinRoom(
    @ConnectedSocket() client: Socket,
    @MessageBody() roomId: string,
  ): void {
    client.join(roomId);
    console.log(`User ${client.data.user?.username} joined room: ${roomId}`);

    // Notificar a los demás miembros de la sala
    this.server.to(roomId).emit("user_joined", {
      userId: client.data.user?.id,
      username: client.data.user?.username,
    });
  }

  // 5. Salir de una sala
  @SubscribeMessage("leave_room")
  handleLeaveRoom(
    @ConnectedSocket() client: Socket,
    @MessageBody() roomId: string,
  ): void {
    client.leave(roomId);
    this.server.to(roomId).emit("user_left", {
      userId: client.data.user?.id,
    });
  }
}
```

### B. Registrar el Gateway en el Módulo

```typescript
// backend/src/modules/events/events.module.ts
import { Module } from "@nestjs/common";
import { EventsGateway } from "./events.gateway";
import { JwtModule } from "@nestjs/jwt";

@Module({
  imports: [
    JwtModule.register({
      secret: process.env.JWT_SECRET || "secretKey",
    }),
  ],
  providers: [EventsGateway],
  exports: [EventsGateway],
})
export class EventsModule {}
```

---

## 4. Implementación en Frontend (React + TypeScript)

En aplicaciones React, inicializar sockets dentro de un `useEffect` tradicional puede provocar múltiples conexiones indeseadas debido a los dobles re-renders de `React.StrictMode`. La mejor arquitectura es crear un **Singleton/Store con Zustand**.

### A. Store Global de Socket (`useSocketStore.ts`)

```typescript
// frontend/src/stores/useSocketStore.ts
import { create } from "zustand";
import { io, Socket } from "socket.io-client";

interface SocketState {
  socket: Socket | null;
  isConnected: boolean;
  connect: () => void;
  disconnect: () => void;
}

export const useSocketStore = create<SocketState>((set, get) => ({
  socket: null,
  isConnected: false,

  connect: () => {
    // Si ya existe una instancia activa, no reconectar
    if (get().socket) return;

    // Al dejar vacío o usar rutas relativas, Socket.io usa window.location.origin
    // permitiendo que Nginx o el proxy de Vite manejen el tráfico sin colisiones de puerto
    const socketInstance: Socket = io({
      path: "/socket.io/",
      withCredentials: true, // Envía cookies HttpOnly automáticamente
      transports: ["websocket", "polling"], // Prioriza WebSocket
      autoConnect: true,
      reconnectionAttempts: 5,
      reconnectionDelay: 1000,
    });

    socketInstance.on("connect", () => {
      console.log("✅ Socket connected:", socketInstance.id);
      set({ isConnected: true });
    });

    socketInstance.on("disconnect", (reason) => {
      console.warn("❌ Socket disconnected:", reason);
      set({ isConnected: false });
    });

    socketInstance.on("connect_error", (err) => {
      console.error("Socket connection error:", err.message);
      set({ isConnected: false });
    });

    set({ socket: socketInstance });
  },

  disconnect: () => {
    const { socket } = get();
    if (socket) {
      socket.disconnect();
      set({ socket: null, isConnected: false });
    }
  },
}));
```

### B. Hook personalizado para escuchar eventos sin fugas de memoria

```typescript
// frontend/src/hooks/useSocketEvent.ts
import { useEffect } from "react";
import { useSocketStore } from "../stores/useSocketStore";

export function useSocketEvent<T>(
  eventName: string,
  handler: (data: T) => void,
) {
  const socket = useSocketStore((state) => state.socket);

  useEffect(() => {
    if (!socket) return;

    socket.on(eventName, handler);

    // Limpieza obligatoria al desmontar el componente
    return () => {
      socket.off(eventName, handler);
    };
  }, [socket, eventName, handler]);
}
```

### C. Uso en un Componente React (Lobby / Chat)

```tsx
// frontend/src/features/lobby/LobbyPage.tsx
import React, { useState, useCallback } from "react";
import { useSocketStore } from "../../stores/useSocketStore";
import { useSocketEvent } from "../../hooks/useSocketEvent";

interface UserJoinedPayload {
  userId: number;
  username: string;
}

export function LobbyPage() {
  const { socket, isConnected } = useSocketStore();
  const [logs, setLogs] = useState<string[]>([]);

  // Escuchar cuando entra un usuario
  const handleUserJoined = useCallback((data: UserJoinedPayload) => {
    setLogs((prev) => [...prev, `Chef ${data.username} ha entrado a la sala`]);
  }, []);

  useSocketEvent<UserJoinedPayload>("user_joined", handleUserJoined);

  // Emitir evento para unirse a una sala
  const joinMatchRoom = () => {
    if (socket && isConnected) {
      socket.emit("join_room", "room_arena_1");
    }
  };

  return (
    <div className="p-6 bg-slate-900 text-white rounded-lg">
      <div className="flex items-center gap-2 mb-4">
        <span
          className={`h-3 w-3 rounded-full ${
            isConnected ? "bg-green-500" : "bg-red-500"
          }`}
        />
        <span>{isConnected ? "Conectado a la cocina" : "Desconectado"}</span>
      </div>

      <button
        onClick={joinMatchRoom}
        className="px-4 py-2 bg-orange-600 hover:bg-orange-700 rounded font-bold"
      >
        Unirse a Sala Arena 1
      </button>

      <div className="mt-4 bg-slate-950 p-4 rounded h-40 overflow-y-auto">
        <h4 className="text-xs text-slate-400 font-mono mb-2">EVENTOS:</h4>
        {logs.map((log, index) => (
          <p key={index} className="text-sm text-slate-300 font-mono">
            {log}
          </p>
        ))}
      </div>
    </div>
  );
}
```

---

## 5. Configuración de Red e Infraestructura (Proxying)

Para que los WebSockets no fallen por CORS ni problemas de certificado SSL, el tráfico debe pasar por el proxy inverso.

### Nginx (`nginx.conf`)

Es fundamental definir los encabezados `Upgrade` y `Connection`:

```nginx
location /socket.io/ {
    proxy_pass http://backend:3000; # Nombre del servicio interno en Docker
    proxy_http_version 1.1;

    # Cabeceras requeridas para WebSockets
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    # Evita que Nginx cierre conexiones largas sin actividad
    proxy_read_timeout 86400s;
    proxy_send_timeout 86400s;
}
```

### Vite Dev Server (`vite.config.ts`)

Durante el desarrollo local con `make dev`:

```typescript
server: {
  proxy: {
    '/socket.io': {
      target: 'http://localhost:3000',
      ws: true, // Habilita proxying de WebSockets
      changeOrigin: true,
    },
  },
}
```

---

## 6. Patrones de Emisión más Usados en Socket.IO

| Objetivo                                     | Sintaxis en Servidor (NestJS / Socket.IO)      |
| :------------------------------------------- | :--------------------------------------------- |
| Enviar solo al socket emisor                 | `client.emit('event', data)`                   |
| Enviar a todos en el servidor                | `this.server.emit('event', data)`              |
| Enviar a todos excepto al emisor (Broadcast) | `client.broadcast.emit('event', data)`         |
| Enviar a todos en una sala                   | `this.server.to('room-1').emit('event', data)` |
| Enviar a la sala excepto al emisor           | `client.to('room-1').emit('event', data)`      |
