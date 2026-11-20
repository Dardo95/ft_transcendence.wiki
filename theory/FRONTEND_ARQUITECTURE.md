# 🎨 Arquitectura y Guía Exhaustiva del Frontend (ft_transcendence: Bomberman)

> ⚠️ **Los ejemplos de código de esta guía son didácticos** y se escribieron antes de montar el frontend. En `main`:
> - la sesión se consulta con `GET /api/auth/session`, que siempre responde 200 con `{ user }` o `{ user: null }` (no existe `/api/auth/me`);
> - el store de auth es `src/features/auth/store/useAuthStore.ts`; los de socket e idioma, `src/stores/useSocketStore.ts` y `src/locales/useLanguageStore.ts`;
> - los textos están en carpetas por idioma: `src/locales/{en,es,it}/{app,auth,legal,profile,project}.ts`;
> - los componentes UI van en minúsculas (`src/components/ui/button.tsx`) y el juego vive en `src/features/game/` (`src/features/game/components/GameViewport.tsx`, PR #105);
> - el cliente HTTP es `src/api/api.ts` (`apiFetch`, con `fetch` nativo, sin axios).
>
> Endpoints reales: [[API]]. Eventos reales: [[SOCKET_EVENTS]].

Este documento centraliza toda la documentación técnica, arquitectónica y formativa del **Frontend** para el proyecto `ft_transcendence`. Está diseñado específicamente para el sub-equipo de cliente visual y motor de renderizado (`brivera` y `ozamora-`).

---

## 📑 Tabla de Contenidos

1. [Mapeo de Infraestructura y Red (Docker + Nginx)](#1-mapeo-de-infraestructura-y-red-docker--nginx)
2. [El Stack Tecnológico: Rol de cada herramienta](#2-el-stack-tecnológico-rol-de-cada-herramienta)
3. [Glosario Técnico de TypeScript y Web (Para desarrolladores de C)](#3-glosario-técnico-de-typescript-y-web-para-desarrolladores-de-c)
4. [Flujo de Autenticación, Cookies JWT y NestJS](#4-flujo-de-autenticación-cookies-jwt-y-nestjs)
5. [Estructura Modular de Carpetas (`frontend/src`)](#5-estructura-modular-de-carpetas-frontendsrc)
6. [Gestión de Estado Global con Zustand](#6-gestión-de-estado-global-con-zustand)
7. [Sistema de Multi-idioma (Internacionalización / i18n)](#7-sistema-de-multi-idioma-internacionalización--i18n)
8. [Integración de Pixi.js en React (`<GameViewport />`)](#8-integración-de-pixijs-en-react-gameviewport-)
9. [Requisitos Obligatorios del Subject de 42](#9-requisitos-obligatorios-del-subject-de-42)
10. [Checklist Paso a Paso para la Fase 1](#10-checklist-paso-a-paso-para-la-fase-1)

---

## 1. Mapeo de Infraestructura y Red (Docker + Nginx)

El frontend no funciona de forma aislada; convive dentro de una red de contenedores orquestada por Docker y protegida por un proxy inverso Nginx.

```text
                           NAVEGADOR WEB (CHROME)
                                      │
               ┌──────────────────────┴──────────────────────┐
               │    HTTPS: https://localhost:8443            │
               │    WSS:   wss://localhost:8443/socket.io     │
               └──────────────────────┬──────────────────────┘
                                      │
                                      ▼
                        [ CONTENEDOR NGINX (Proxy) ]
                      (Puerto externo 8443 -> SSL 443)
                                      │
               ┌──────────────────────┴──────────────────────┐
               │                                             │
      Ruta `/` │                                    Ruta `/api/` y `/socket.io/`
               ▼                                             ▼
  [ CONTENEDOR FRONTEND ]                           [ CONTENEDOR BACKEND ]
  • Nginx interno (puerto 80)                       • NestJS (puerto 3000)
  • Sirve archivos estáticos (dist/)                • API REST y Gateway WebSocket
  • Redirección SPA: try_files -> index.html        • Valida cookies JWT
```

### Modos de Ejecución en el Makefile:

1. **Modo Producción (`make` / `make all`):**
   - El `Dockerfile` del frontend ejecuta `pnpm run build`, compila la aplicación a archivos estáticos en `/app/dist` y los copia a un contenedor `nginx:alpine`.
   - Su configuración interna maneja `try_files $uri $uri/ /index.html;`, permitiendo que el enrutamiento SPA no devuelva error 404 al recargar una ruta secundaria.
2. **Modo Desarrollo (`make dev`):**
   - Utiliza `docker-compose.dev.yml`. Monta la carpeta local `./frontend` con volúmenes en caliente.
   - Lanza `pnpm dev` en el puerto `5173`.
   - `vite.config.ts` incluye proxy inverso hacia `http://backend:3000` para `/api` y `/socket.io`, con polling activo (`usePolling: true`).

---

## 2. El Stack Tecnológico: Rol de cada herramienta

| Tecnología           | Categoría            | ¿Para qué sirve en Bomberman?                                                                                               |
| :------------------- | :------------------- | :-------------------------------------------------------------------------------------------------------------------------- |
| **Vite**             | Build Tool / Bundler | Empaqueta, compila TypeScript/JSX y provee el servidor con Hot Module Replacement (HMR). Es como el `Makefile` / `clang`.   |
| **React 19**         | UI Library / Shell   | Gestiona el DOM tradicional: menús, modales, formularios de login, listas de amigos, chat y perfil.                         |
| **Tailwind CSS**     | Styling Engine       | Clases de utilidad para diseño visual responsive sin colisiones de CSS global. Requisito obligatorio del subject.           |
| **Zustand**          | State Management     | La **memoria viva** global en RAM. Guarda el usuario conectado y el estado del socket sin provocar re-renders innecesarios. |
| **Pixi.js**          | 2D WebGL Renderer    | Dibuja la cuadrícula, jugadores y bombas a **60 FPS** sobre un `<canvas>`. No calcula colisiones, solo renderiza.           |
| **Socket.io Client** | Real-Time Transport  | Escucha y envía eventos en tiempo real con el servidor NestJS pasando cookies de sesión en el handshake.                    |

### La diferencia clave: Vite vs. Zustand

- **Vite** actúa en **tiempo de compilación y desarrollo**: transforma archivos `.tsx` en JavaScript estándar comprensible para el navegador.
- **Zustand** actúa en **tiempo de ejecución en el navegador**: almacena variables globales en la memoria RAM mientras el usuario interactúa con la aplicación.

---

## 3. Glosario Técnico de TypeScript y Web (Para desarrolladores de C)

### A. `interface` (Equivalente al `typedef struct` en C)

Define la estructura obligatoria de un objeto. No genera código en JavaScript; solo le sirve a TypeScript para validar tipos antes de compilar.

```typescript
interface User {
  id: number; // En C: int id;
  username: string; // En C: char *username;
}
```

### B. `fetch` (El `curl` nativo del navegador)

Función asíncrona estándar para realizar peticiones HTTP (GET, POST, etc.) sin librerías externas.

```typescript
const res = await fetch("/api/auth/me", { credentials: "include" });
```

### C. `Promise` (El ticket de restaurante)

Un objeto que representa un valor que aún no está disponible, pero lo estará en el futuro (o fallará con un error). Tiene tres estados: pendiente, resuelta (`resolved`) o rechazada (`rejected`).

### D. `async` y `await` (Asincronía sin congelar el navegador)

En C, un `recv()` bloqueante congela el hilo. En el navegador, congelar el hilo detendría los clics y el canvas de Pixi.js.

- `async`: Indica que una función realiza operaciones que toman tiempo.
- `await`: Pausa la ejecución de la función hasta que se resuelva la Promesa, permitiendo que el navegador siga renderizando y escuchando eventos mientras tanto.

### E. Inferencia de tipos y `res.json()`

- `const res = await fetch(...)`: TypeScript sabe por defecto que `res` es de tipo `Response` (contiene cabeceras, código de estado `res.status`, `res.ok`, etc.).
- `await res.json()`: Por la red solo viaja texto plano en bruto (`char *stream`). `.json()` analiza sintácticamente (_parsea_) ese texto y lo convierte en un objeto manipulable en memoria de JavaScript.

### F. Funciones Flecha (`=>`) y Retorno Implícito

La flecha `=>` es una sintaxis estándar de función en JavaScript. Si no se usan llaves `{ }`, la flecha actúa como un `return` directo:

```typescript
// (set) => ({ ... })
// Los paréntesis ({ indican que se hace un return automático del objeto literal:
export const useAuthStore = create<AuthStore>((set) => ({
  user: null,
}));
```

---

## 4. Flujo de Autenticación, Cookies JWT y NestJS

El proyecto implementa autenticación sin almacenamiento de tokens en `localStorage` (para evitar vulnerabilidades de robo XSS).

### Conceptos de Seguridad:

1. **JWT (JSON Web Token):** Cadena firmada criptográficamente por NestJS con `JWT_SECRET`. Contiene el identificador y rol del usuario.
2. **Cookie HTTP-Only:** El backend envía el token en la cabecera `Set-Cookie` con los flags `HttpOnly`, `Secure` y `SameSite=Lax`. JavaScript no tiene acceso a leer esta cookie mediante `document.cookie`.
3. **`credentials: 'include'` / `withCredentials: true`:** Obligatorio en cada llamada `fetch` y conexión de `Socket.io` para que el navegador adjunte automáticamente la cookie en cada petición.
4. **`JwtAuthGuard`:** Clase guardiana en NestJS que intercepta las peticiones. Si la cookie contiene un JWT válido, permite el acceso; si no, devuelve error `401 Unauthorized`.

### El Endpoint Vital: `GET /api/auth/me` (real: `GET /api/auth/session`)

Cuando un usuario recarga la página con **F5**, toda la memoria de React y Zustand se destruye. Sin embargo, las cookies del navegador persisten.

```text
[ Usuario pulsa F5 ]
         │
         ▼
[ React monta App.tsx ]
         │
         ▼
[ useAuthStore.checkAuth() ] ───► GET /api/auth/me (adjunta Cookie automáticamente)
                                            │
                             ┌──────────────┴──────────────┐
                             │                             │
                     Respuesta 200 OK              Respuesta 401
                     (Cookie válida)              (No hay sesión)
                             │                             │
                             ▼                             ▼
                     Zustand: user = data          Zustand: user = null
                     Mantiene sesión activa        Muestra pantalla de Login
```

---

## 5. Estructura Modular de Carpetas (`frontend/src`)

Estructura real en `main` (organizada por _features_ desde el PR #105):

```text
frontend/src/
├── api/
│   └── api.ts            # apiFetch: VITE_API_URL, credentials:'include', manejo de 401
├── assets/               # Sprites, texturas, avatar por defecto
├── components/
│   ├── layout/           # Header, Footer, layouts público/privado, guards (ProtectedRoute, PublicOnlyRoute), layoutStyles.ts
│   └── ui/               # Primitivas basadas en shadcn (button, input, card, alert-dialog, sonner…)
├── features/             # Un módulo por dominio: components/ + service/ + store/
│   ├── auth/             # Login, registro, perfil propio/público, useAuthStore
│   ├── chat/             # GlobalChat, useChatStore, useLobbyStore
│   ├── friends/          # Amigos, solicitudes, bloqueados, invitaciones al lobby
│   ├── lobby/            # Modo de juego, mapa, ajustes, matchmaking
│   ├── legal/            # Layout de Términos y Privacidad
│   └── game/             # Juego Pixi.js (independiente de React)
│       ├── components/   # GameViewport.tsx, EndScreenOverlay.tsx
│       ├── engine/       # GameEngine.ts (instancia Pixi y bucle de render)
│       ├── map/ players/ bombs/   # Capas de tiles, jugadores, bombas, explosiones y power-ups
│       ├── hud/          # GameTopBar, GameSidebar y su modelo
│       ├── input/        # keyboard.ts (gana la última tecla) y piloto de la demo
│       ├── net/          # gameConnection.ts (unirse, reconectar, input)
│       ├── demo/         # Mundo de la demo jugable de /rules
│       └── hooks/ lib/ pixi/
├── lib/                  # socket.ts (sockets /chat y /game), imageCrop.ts, utils.ts
├── locales/              # {en,es,it}/{app,auth,legal,profile,project}.ts + useLanguageStore
├── pages/                # Una página por ruta (Landing, Lobby, Game, Profile, Rules, Terms, Privacy, NotFound…)
├── stores/
│   └── useSocketStore.ts # Ciclo de vida de los dos sockets
├── App.tsx               # Rutas (lazy + Suspense)
├── main.tsx
└── index.css             # Tailwind y tokens
```

Los tipos compartidos con el backend vienen de `@transcendence/shared` (ver [[SHARED_TYPES]]); no hay carpeta `src/types/`.

---

## 6. Gestión de Estado Global con Zustand

### Implementación del Store de Autenticación (real: `features/auth/store/useAuthStore.ts`)

```typescript
import { create } from "zustand";

interface User {
  id: number;
  username: string;
  email: string;
  avatarUrl?: string;
}

interface AuthStore {
  user: User | null;
  isLoading: boolean;
  login: (username: string, password: string) => Promise<boolean>;
  checkAuth: () => Promise<void>;
  logout: () => Promise<void>;
}

export const useAuthStore = create<AuthStore>((set) => ({
  user: null,
  isLoading: true,

  checkAuth: async () => {
    try {
      const res = await fetch("/api/auth/me", { credentials: "include" });
      if (res.ok) {
        const data: User = await res.json();
        set({ user: data, isLoading: false });
      } else {
        set({ user: null, isLoading: false });
      }
    } catch {
      set({ user: null, isLoading: false });
    }
  },

  login: async (username, password) => {
    const res = await fetch("/api/auth/login", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      credentials: "include",
      body: JSON.stringify({ username, password }),
    });

    if (res.ok) {
      const data: User = await res.json();
      set({ user: data });
      return true;
    }
    return false;
  },

  logout: async () => {
    await fetch("/api/auth/logout", { method: "POST", credentials: "include" });
    set({ user: null });
  },
}));
```

### Implementación del Store de WebSockets (`stores/useSocketStore.ts`)

Permite conectar y desconectar el socket, actualizando el estado de la conexión de forma reactiva:

```typescript
import { create } from "zustand";
import { io, Socket } from "socket.io-client";

interface SocketStore {
  socket: Socket | null;
  isConnected: boolean;
  connect: () => void;
  disconnect: () => void;
}

export const useSocketStore = create<SocketStore>((set, get) => ({
  socket: null,
  isConnected: false,

  connect: () => {
    if (get().socket) return;

    const socket = io({
      path: "/socket.io",
      withCredentials: true,
      transports: ["websocket"],
    });

    socket.on("connect", () => set({ isConnected: true }));
    socket.on("disconnect", () => set({ isConnected: false }));

    set({ socket });
  },

  disconnect: () => {
    get().socket?.disconnect();
    set({ socket: null, isConnected: false });
  },
}));
```

---

## 7. Sistema de Multi-idioma (Internacionalización / i18n)

Para evitar conflictos en Git y textos desordenados, cada idioma se separa en un archivo `.ts` propio. TypeScript valida que ningún idioma carezca de traducciones.

### Diccionario Base (real: `locales/es/*.ts`)

```typescript
export const es = {
  common: {
    login: "Iniciar Sesión",
    logout: "Cerrar Sesión",
    online: "En línea",
    offline: "Desconectado",
  },
  auth: {
    username: "Nombre de usuario",
    password: "Contraseña",
    submit: "Entrar",
  },
  game: {
    waitingPlayers: "Esperando jugadores...",
    dropBomb: "Poner Bomba",
  },
};

export type TranslationKeys = typeof es;
```

### Diccionario en Inglés tipado estrictamente (real: `locales/en/*.ts`)

```typescript
import { TranslationKeys } from "./es";

export const en: TranslationKeys = {
  common: {
    login: "Log In",
    logout: "Log Out",
    online: "Online",
    offline: "Offline",
  },
  auth: {
    username: "Username",
    password: "Password",
    submit: "Sign In",
  },
  game: {
    waitingPlayers: "Waiting for players...",
    dropBomb: "Drop Bomb",
  },
};
```

### Store de Idioma (real: `locales/useLanguageStore.ts`)

```typescript
import { create } from "zustand";
import { es, TranslationKeys } from "../locales/es";
import { en } from "../locales/en";

type Lang = "es" | "en";
const translations: Record<Lang, TranslationKeys> = { es, en };

interface LanguageStore {
  currentLang: Lang;
  t: TranslationKeys;
  setLanguage: (lang: Lang) => void;
}

export const useLanguageStore = create<LanguageStore>((set) => ({
  currentLang: "es",
  t: es,
  setLanguage: (lang) =>
    set({
      currentLang: lang,
      t: translations[lang],
    }),
}));
```

---

## 8. Integración de Pixi.js en React (`<GameViewport />`)

En React 19 y en modo estricto de desarrollo, los componentes pueden montarse y desmontarse repetidamente. Para evitar **fugas de memoria** o la acumulación de múltiples etiquetas `<canvas>` en la página, la inicialización y destrucción de Pixi deben gestionarse cuidadosamente:

```tsx
import { useEffect, useRef } from "react";
import { Application, Graphics } from "pixi.js";

export const GameViewport = () => {
  const containerRef = useRef<HTMLDivElement>(null);
  const appRef = useRef<Application | null>(null);

  useEffect(() => {
    let isMounted = true;
    const app = new Application();

    const initEngine = async () => {
      await app.init({
        width: 800,
        height: 600,
        backgroundColor: 0x0f172a, // Slate-900
        resolution: window.devicePixelRatio || 1,
        autoDensity: true,
      });

      if (!isMounted || !containerRef.current) {
        app.destroy(true, { children: true });
        return;
      }

      containerRef.current.appendChild(app.canvas);
      appRef.current = app;

      // Elemento gráfico de prueba a 60 FPS
      const player = new Graphics().rect(0, 0, 32, 32).fill(0x38bdf8);
      player.x = 400;
      player.y = 300;
      app.stage.addChild(player);

      // Ticker independiente del árbol de React
      app.ticker.add((ticker) => {
        player.rotation += 0.01 * ticker.deltaTime;
      });
    };

    initEngine();

    // Limpieza estricta al desmontar el componente
    return () => {
      isMounted = false;
      if (appRef.current) {
        appRef.current.destroy(true, { children: true });
        appRef.current = null;
      }
    };
  }, []);

  return (
    <div className="flex flex-col items-center justify-center p-4">
      <div
        ref={containerRef}
        className="overflow-hidden rounded-lg border border-slate-700 shadow-2xl"
      />
    </div>
  );
};
```

---

## 9. Requisitos Obligatorios del Subject de 42

1. **Páginas Legales Accesibles:**
   - Rutas `/terms-of-service` y `/privacy-policy` navegables y vinculadas de forma visible en el Footer de la aplicación.
   - Contenido real referente a políticas de cookies y uso de datos del usuario (no dejar textos vacíos ni _Lorem Ipsum_).
2. **Cero Errores en Consola:**
   - La consola de Google Chrome no debe mostrar advertencias de React (claves `key` ausentes en listas, hooks mal utilizados) ni promesas no capturadas.
3. **Soporte Multiusuario Simultáneo:**
   - Dos o más pestañas/navegadores deben poder interactuar simultáneamente sin colisiones de sesión en el cliente.
4. **Indicador en Tiempo Real:**
   - La barra de navegación debe reflejar el estado actual del WebSocket (punto verde = conectado / punto rojo = desconectado).

---

## 10. Checklist Paso a Paso para la Fase 1

- [ ] **Dependencias:** Instalar `tailwindcss`, `zustand`, `socket.io-client`, `pixi.js` y `react-router-dom` en `frontend/package.json`.
- [ ] **Layout Shell:** Diseñar el cascarón visual en `App.tsx` (Navbar con estado online/offline, área de contenido y Footer).
- [ ] **Rutas Base:** Configurar React Router para navegar entre `/`, `/login`, `/game`, `/terms-of-service` y `/privacy-policy`.
- [ ] **Store Auth:** Conectar `checkAuth()` al inicio de la aplicación contra `GET /api/auth/me`.
- [ ] **Canvas Pixi:** Montar `<GameViewport />` y verificar que el bucle corre a 60 FPS sin canvas duplicados al navegar.
- [ ] **Socket Gateway:** Comprobar recepción de eventos y emisión de `ping`/`pong` a través de `https://localhost:8443`.
