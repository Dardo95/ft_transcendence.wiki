# Guia de Desarrollo Frontend: React, Zustand, Pixi.js & Tailwind CSS

> ⚠️ **Los ejemplos de código de esta guía son didácticos** y se escribieron antes de montar el frontend. En `main`:
> - la sesión se consulta con `GET /api/auth/session`, que siempre responde 200 con `{ user }` o `{ user: null }` (no existe `/api/auth/me`);
> - el store de auth es `src/features/auth/store/useAuthStore.ts`; los de socket e idioma, `src/stores/useSocketStore.ts` y `src/locales/useLanguageStore.ts`;
> - los textos están en carpetas por idioma: `src/locales/{en,es,it}/{app,auth,legal,profile,project}.ts`;
> - los componentes UI van en minúsculas (`src/components/ui/button.tsx`) y el juego vive en `src/features/game/` (`src/features/game/components/GameViewport.tsx`, PR #105);
> - no hay endpoint de leaderboard: las estadísticas no se reclaman como módulo (ver [[TO-DO]]).
>
> Endpoints reales: [[API]]. Eventos reales: [[SOCKET_EVENTS]].

**Stack Principal:** React 19, TypeScript 5+, Vite, Tailwind CSS v4, Zustand 5, Pixi.js v8, Socket.IO Client.

---

## 1. Arquitectura General y Mapa de Responsabilidades

En una Single Page Application (SPA) para un juego multijugador en tiempo real con WebSockets y renderizado WebGL, la separación de responsabilidades no es una sugerencia estética: es una necesidad de rendimiento crítico.

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                 NAVEGADOR WEB (CLIENTE)                                 │
│                                                                                         │
│  ┌──────────────────────────────────────────────┐  ┌──────────────────────────────────┐ │
│  │             CAPA DOM / REACT 19              │  │        CAPA CANVAS WEBGL         │ │
│  │  - Autenticación (Login, Registro, Modal)    │  │  - Pixi.js Application (v8)      │ │
│  │  - App Shell (Header, Navigation, Footer)    │  │  - Tilemap de la cocina          │ │
│  │  - Social Dock (Amigos, Chat Global/Privado) │  │  - Sprites (Chefs, Cajas, Mesas) │ │
│  │  - HUD Flotante (Vidas, Bombas, Tiempo)      │  │  - Animaciones (Ollas, Llamas)   │ │
│  │  - Switcher i18n & Perfil de Usuario         │  │  - Interpolación visual (60 FPS) │ │
│  └──────────────────────┬───────────────────────┘  └─────────────────┬────────────────┘ │
│                         │ (Lectura / Acciones)                       │ (Lectura directa)│
│                         ▼                                            ▼                  │
│  ┌───────────────────────────────────────────────────────────────────────────────────┐  │
│  │                                 ZUSTAND STORES                                    │  │
│  │  - useAuthStore: user, isAuthenticated, isLoading, checkAuth()                    │  │
│  │  - useSocketStore: socketInstance, isConnected, latency                           │  │
│  │  - useLanguageStore: currentLang, translations (Persist en LocalStorage)          │  │
│  │  - useChatStore / useGameStore: estados transitorios reactivos                    │  │
│  └──────────────────────────────┬────────────────────────────────────────────────────┘  │
│                                 │                                                       │
└─────────────────────────────────┼───────────────────────────────────────────────────────┘
                                  │
         ┌────────────────────────┴────────────────────────┐
         │                                                 │
         ▼ HTTPS (REST)                                    ▼ WSS (WebSocket / Socket.IO)
┌─────────────────────────────────┐               ┌─────────────────────────────────┐
│      NestJS REST API            │               │      NestJS EventsGateway       │
│  - /api/auth/* (Cookies HttpOnly│               │  - Handshake validado por cookie│
│  - /api/users/* (Perfiles, Amigo│               │  - Tick Loop del juego (30 Hz)  │
│  - /api/users/*/stats (Stats)   │               │  - Broadcast por salas (Rooms)  │
└─────────────────────────────────┘               └─────────────────────────────────┘
```

### Reglas de Frontera Arquitectónica

1. **React no renderiza entidades del juego:** El reconciliador de React y el DOM virtual jamás deben enterarse de las coordenadas $x, y$ de los personajes ni de las bombas a 30-60 Hz.
2. **Pixi.js no renderiza formularios ni ventanas de chat:** Pixi.js se dedica exclusivamente al lienzo de dibujo 2D acelerado por hardware (WebGL/WebGPU). Formularios, botones de configuración, historiales de mensajes y modales son responsabilidad nativa del DOM con Tailwind CSS.
3. **Zustand actúa como puente imperativo y reactivo:** Los callbacks de red (`socket.on(...)`) y los bucles del juego (`ticker.add(...)`) leen y actualizan el estado de Zustand de forma imperativa sin necesidad de forzar renders en el árbol de componentes.

---

## 2. Tipado Estricto con TypeScript: Contratos y Patrones

### A. Tipos Compartidos (`@transcendence/shared`)

El frontend nunca debe inventar o duplicar las interfaces de los paquetes de red ni de los modelos de base de datos. Se consumen desde el workspace compartido:

```typescript
// ejemplo (no existe este archivo; los tipos del juego están en src/features/game/ y en @transcendence/shared)
import type {
  GameStateDTO,
  PlayerDTO,
  BombDTO,
  Direction,
} from "@transcendence/shared";

export interface ViewportConfig {
  tileSize: number;
  gridWidth: number;
  gridHeight: number;
  debugMode?: boolean;
}

export type MovementIntent = Direction;
```

### B. Herencia de Props en Componentes UI

- **Elementos Nativos Interactivos (`Button`, `Input`):** Deben extender los atributos nativos de React mediante `React.ButtonHTMLAttributes<HTMLButtonElement>` o `React.InputHTMLAttributes<HTMLInputElement>`. Esto permite pasar libremente `disabled`, `type`, `autoFocus`, `aria-*` y eventos `onKeyDown`/`onClick` sin redeclararlos manualmente.
- **Contenedores y Wrappers Visuales (`Card`, `Modal`):** **No** deben heredar de `HTMLAttributes<HTMLDivElement>`. Se define una interfaz cerrada (`{ children: React.ReactNode; className?: string }`). Esto previene malas prácticas de accesibilidad (como colocar eventos de click en un `div` en lugar de un botón interactivo).

```tsx
// frontend/src/components/ui/button.tsx (versión real basada en shadcn)
import React from "react";

interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: "primary" | "secondary" | "danger";
  isLoading?: boolean;
}

export function Button({
  variant = "primary",
  isLoading = false,
  className = "",
  children,
  disabled,
  ...props
}: ButtonProps) {
  const baseStyles =
    "px-4 py-2 font-semibold rounded-lg transition-colors focus:outline-none focus:ring-2";
  const variants = {
    primary:
      "bg-orange-500 hover:bg-orange-600 text-white focus:ring-orange-400",
    secondary:
      "bg-zinc-800 hover:bg-zinc-700 text-zinc-200 focus:ring-zinc-600",
    danger: "bg-red-600 hover:bg-red-700 text-white focus:ring-red-400",
  };

  return (
    <button
      disabled={disabled || isLoading}
      className={`${baseStyles} ${variants[variant]} ${disabled ? "opacity-50 cursor-not-allowed" : ""} ${className}`}
      {...props}
    >
      {isLoading ? "Cargando..." : children}
    </button>
  );
}
```

---

## 3. Guía de Hooks: Cuándo Usar y Cuándo NO Usar

### 1. `useState`

- **Cuándo usar:** Datos puramente locales que mueren con el componente y cuya alteración requiere redibujar la vista (ej. el texto de un input, pestañas activas de un modal).
- **Cuándo NO usar:**
  - Variables mutables que no afectan visualmente al DOM (usa `useRef`).
  - Instancias de Socket.io o de la aplicación Pixi (usa Zustand o archivos modulares).
  - Estados compartidos entre varias páginas distantes (usa Zustand).

### 2. `useEffect`

- **Cuándo usar:** Sincronización con APIs del navegador o sistemas externos (listeners globales de teclado en `window`, `ResizeObserver`, timers `setInterval`).
- **Regla estricta:** Todo efecto con listeners o suscripciones **debe retornar su función de limpieza (cleanup)**.

```tsx
useEffect(() => {
  const handleKeyDown = (e: KeyboardEvent) => {
    if (e.repeat) return; // Evita el auto-repeat del sistema operativo
    if (e.code === "Space") {
      dropBomb();
    }
  };

  window.addEventListener("keydown", handleKeyDown);
  return () => {
    window.removeEventListener("keydown", handleKeyDown);
  };
}, [dropBomb]);
```

### 3. `useCallback`

- **Cuándo usar:** Cuando una función se pasa como prop a un componente hijo memorizado con `React.memo` o cuando dicha función forma parte del array de dependencias de un `useEffect`.
- **Cuándo NO usar:** Para cada función simple dentro de un componente estándar (añade sobrecarga innecesaria al evaluar dependencias).

### 4. `useMemo`

- **Cuándo usar:** Cálculos computacionalmente costosos o transformaciones complejas de matrices y arrays que no deben recalcularse en cada render salvo que cambien sus datos de origen:

```tsx
const filteredLeaderboard = useMemo(() => {
  return players
    .filter((p) => p.matchesPlayed > 0)
    .sort((a, b) => b.wins - a.wins);
}, [players]);
```

### 5. `useRef`

- **Cuándo usar:**
  1. Capturar nodos directos del DOM (`<div ref={canvasContainerRef} />`).
  2. Almacenar valores mutables entre renders **sin forzar un re-render** (por ejemplo, el último timestamp de un tick o el ID de un `requestAnimationFrame`).

---

## 4. Estado Global con Zustand: Patrones para Tiempo Real

Zustand ofrece una ventaja fundamental frente a React Context: **los componentes pueden suscribirse únicamente a fragmentos atómicos del estado**, y su API permite acceder imperativamente mediante `getState()` y `setState()` fuera del ciclo de vida de React.

### A. Store de Autenticación con Cookies HttpOnly y Guard Blindado

El JWT viaja en una cookie segura `HttpOnly`. El frontend jamás almacena el token en variables; consulta la validez de la sesión llamando a `/api/users/me` o `/api/auth/me`.

```typescript
// frontend/src/features/auth/store/useAuthStore.ts
import { create } from "zustand";
import { authService } from "../service/authService";
import type { User, AuthCredentials } from "../types/auth";

interface AuthState {
  user: User | null;
  isAuthenticated: boolean;
  isLoading: boolean;
  checkAuth: () => Promise<void>;
  login: (credentials: AuthCredentials) => Promise<void>;
  register: (credentials: AuthCredentials) => Promise<void>;
  logout: () => Promise<void>;
}

export const useAuthStore = create<AuthState>((set, get) => ({
  user: null,
  isAuthenticated: false,
  isLoading: true, // Arranca en true para dar tiempo al handshake inicial

  checkAuth: async () => {
    try {
      const user = await authService.getMe();
      set({ user, isAuthenticated: true });
    } catch {
      set({ user: null, isAuthenticated: false });
    } finally {
      // SIEMPRE apagar isLoading, tanto si hubo éxito como error
      set({ isLoading: false });
    }
  },

  login: async (credentials: AuthCredentials) => {
    set({ isLoading: true });
    try {
      await authService.login(credentials);
      const user = await authService.getMe();
      set({ user, isAuthenticated: true });
    } catch (err) {
      set({ user: null, isAuthenticated: false });
      throw err;
    } finally {
      set({ isLoading: false });
    }
  },

  register: async (credentials: AuthCredentials) => {
    set({ isLoading: true });
    try {
      await authService.register(credentials);
      // Tras registrar con éxito, iniciar sesión de inmediato
      await get().login(credentials);
    } finally {
      set({ isLoading: false });
    }
  },

  logout: async () => {
    set({ isLoading: true });
    try {
      await authService.logout();
    } finally {
      set({ user: null, isAuthenticated: false, isLoading: false });
    }
  },
}));
```

### B. Store de Socket.IO con Reconexión y Acceso Imperativo

```typescript
// frontend/src/stores/useSocketStore.ts
import { create } from "zustand";
import { io, Socket } from "socket.io-client";

interface SocketState {
  socket: Socket | null;
  isConnected: boolean;
  latency: number;
  connect: () => void;
  disconnect: () => void;
}

export const useSocketStore = create<SocketState>((set, get) => ({
  socket: null,
  isConnected: false,
  latency: 0,

  connect: () => {
    if (get().socket?.connected) return;

    // Ruta relativa /socket.io/: el proxy de Nginx o Vite enruta al backend
    const socketInstance = io({
      path: "/socket.io/",
      withCredentials: true,
      transports: ["websocket", "polling"],
      autoConnect: true,
      reconnectionAttempts: 10,
      reconnectionDelay: 1000,
    });

    socketInstance.on("connect", () => {
      set({ isConnected: true });
    });

    socketInstance.on("disconnect", () => {
      set({ isConnected: false });
    });

    socketInstance.on("pong", (data: { serverTime: number }) => {
      const ping = Date.now() - data.serverTime;
      set({ latency: ping });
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

---

## 5. Integración del Motor Gráfico Pixi.js (v8) en React

El motor gráfico WebGL debe instanciarse de manera asíncrona, sincronizarse con un contenedor del DOM mediante `ResizeObserver` y garantizar su destrucción total al desmontarse el componente.

```tsx
// real: frontend/src/features/game/components/GameViewport.tsx (la lógica de Pixi está en features/game/engine/GameEngine.ts)
import { useEffect, useRef } from "react";
import { Application, Container, Graphics } from "pixi.js";
import { useSocketStore } from "../../../stores/useSocketStore";

interface GameViewportProps {
  mapWidth?: number;
  mapHeight?: number;
}

export function GameViewport({
  mapWidth = 15,
  mapHeight = 13,
}: GameViewportProps) {
  const containerRef = useRef<HTMLDivElement>(null);
  const TILE_SIZE = 40;

  useEffect(() => {
    let app: Application | null = null;
    let isMounted = true;
    let resizeObserver: ResizeObserver | null = null;

    const initPixi = async () => {
      if (!containerRef.current) return;

      const pixiApp = new Application();

      await pixiApp.init({
        width: mapWidth * TILE_SIZE,
        height: mapHeight * TILE_SIZE,
        backgroundColor: 0x0f172a, // slate-900
        resolution: window.devicePixelRatio || 1,
        autoDensity: true,
        antialias: false, // Estilo pixel-art nítido
      });

      // Si el usuario navegó fuera mientras el canvas terminaba de inicializar
      if (!isMounted) {
        pixiApp.destroy(true, { children: true });
        return;
      }

      app = pixiApp;
      containerRef.current.appendChild(pixiApp.canvas);

      // Contenedor principal de capas del juego
      const worldStage = new Container();
      pixiApp.stage.addChild(worldStage);

      // Dibujar cuadrícula de prueba (cocina)
      const gridGraphics = new Graphics();
      for (let x = 0; x < mapWidth; x++) {
        for (let y = 0; y < mapHeight; y++) {
          if (
            x === 0 ||
            y === 0 ||
            x === mapWidth - 1 ||
            y === mapHeight - 1 ||
            (x % 2 === 0 && y % 2 === 0)
          ) {
            // Muro de acero fijo
            gridGraphics.rect(
              x * TILE_SIZE,
              y * TILE_SIZE,
              TILE_SIZE,
              TILE_SIZE,
            );
            gridGraphics.fill(0x334155); // slate-700
          }
        }
      }
      worldStage.addChild(gridGraphics);

      // Adaptación de tamaño mediante ResizeObserver
      resizeObserver = new ResizeObserver((entries) => {
        for (const entry of entries) {
          const { width } = entry.contentRect;
          const targetWidth = mapWidth * TILE_SIZE;
          const scale = Math.min(width / targetWidth, 1.2);
          worldStage.scale.set(scale);
        }
      });

      if (containerRef.current) {
        resizeObserver.observe(containerRef.current);
      }

      // Escuchar eventos del socket de manera imperativa
      const socket = useSocketStore.getState().socket;
      if (socket) {
        socket.on("game_tick", (payload: any) => {
          // Actualización de entidades sin re-renders en React
        });
      }
    };

    initPixi();

    // CLEANUP OBLIGATORIO
    return () => {
      isMounted = false;
      if (resizeObserver) {
        resizeObserver.disconnect();
      }
      const socket = useSocketStore.getState().socket;
      if (socket) {
        socket.off("game_tick");
      }
      if (app) {
        app.destroy(true, { children: true, texture: false });
      }
    };
  }, [mapWidth, mapHeight]);

  return (
    <div className="relative w-full flex justify-center items-center bg-slate-950 p-4 rounded-xl border border-slate-800 shadow-2xl">
      <div
        ref={containerRef}
        className="overflow-hidden rounded-lg shadow-inner max-w-full"
      />
    </div>
  );
}
```

---

## 6. Buenas Prácticas y Errores Críticos a Evitar (Guía Expandida)

Esta sección cubre las trampas técnicas más comunes que pueden arruinar el rendimiento de la aplicación, provocar descalificaciones en defensas de código o generar bugs silenciosos difíciles de rastrear.

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                           MATRIZ DE RIESGOS EN EL FRONTEND                              │
├──────────────────────────────┬────────────────────────────┬─────────────────────────────┤
│          CATEGORÍA           │     PRÁCTICA PELIGROSA     │      SOLUCIÓN CORRECTA      │
├──────────────────────────────┼────────────────────────────┼─────────────────────────────┤
│ 1. Red y Cookies             │ Guardar JWT en LocalStorage│ Cookies HttpOnly + SameSite │
│ 2. URLs de Red               │ Dominios absolutos fijos   │ Rutas relativas con Proxy   │
│ 3. Ciclo de Vida y Pixi      │ Ignorar StrictMode Cleanup │ app.destroy(true, children) │
│ 4. Frecuencia de Renders     │ Guardar GameState en React │ Zustand atómico / Pixi Loop │
│ 5. Event Listeners           │ Olvidar removeEventListener│ Retorno de limpieza en Hook │
│ 6. Internacionalización      │ Forzar recarga de ventana  │ Diccionario reactivo puro   │
└──────────────────────────────┴────────────────────────────┴─────────────────────────────┘
```

### 1. El Pantallazo Negro por Bloqueo de `isLoading`

- **El Error:** Declarar `isLoading: true` en el store de autenticación y olvidar apagarlo cuando la llamada a la API falla o da error de red (`catch`).
- **La Consecuencia:** Tu componente `ProtectedRoute` comprueba `if (isLoading) return <LoadingSpinner />`. Al recargar con F5 sin sesión o con el backend apagado, la aplicación se queda eternamente colgada en una pantalla negra o con el spinner infinito sin redirigir a `/login`.
- **La Solución:** Usa siempre la cláusula `finally` en tus acciones asíncronas de Zustand:
  ```typescript
  checkAuth: async () => {
    try {
      const user = await getMe();
      set({ user, isAuthenticated: true });
    } catch {
      set({ user: null, isAuthenticated: false });
    } finally {
      set({ isLoading: false }); // Se ejecuta SIEMPRE
    }
  };
  ```

### 2. Duplicación de Lienzos WebGL por `React.StrictMode`

- **El Error:** No implementar la función de limpieza (`cleanup`) en el `useEffect` que inicializa `new Application()` de Pixi.js.
- **La Consecuencia:** En entorno de desarrollo (`make dev`), React monta, desmonta y vuelve a montar intencionadamente cada componente para auditar fugas de memoria. Si no limpias la instancia previa, verás aparecer **dos o tres canvas superpuestos**, consumiendo el triple de memoria de la GPU y provocando parpadeos.
- **La Solución:** Controlar con un booleano `isMounted` si la promesa asíncrona de `.init()` se resuelve tras desmontar, y ejecutar `app.destroy(true, { children: true })`.

### 3. La Trampa de los Dominios Absolutos (`ERR_CONNECTION_REFUSED`)

- **El Error:** Escribir `fetch('https://localhost:8443/api/...')` o `io('https://localhost:8443')` en el código fuente.
- **La Consecuencia:** En producción (`make`), Nginx escucha en el 8443 y todo funciona; pero al cambiar al modo de desarrollo (`make dev`), Nginx no corre y Vite sirve en el 5173 hacia NestJS en el 3000. La llamada intenta ir al 8443 inexistente y el navegador bloquea la petición con `ERR_CONNECTION_REFUSED`.
- **La Solución:** **Usar siempre rutas relativas** (`/api` y `/socket.io`). El navegador asume el protocolo, host y puerto actuales, delegando la redirección al proxy de Vite en desarrollo o a Nginx en producción.

### 4. Vulnerabilidad XSS y Persistencia de Sesión

- **El Error:** Guardar el token JWT en `localStorage` o `sessionStorage`, o exponerlo dentro de variables globales de JavaScript.
- **La Consecuencia:** Cualquier script de terceros o vulnerabilidad XSS en el chat podría leer `localStorage.getItem('jwt')` y secuestrar la identidad del usuario.
- **La Solución:** El token debe residir exclusivamente en una cookie enviada con los flags `HttpOnly`, `SameSite=Strict` (o `Lax`) y `Secure`. En tus clientes HTTP (`fetch` o `axios`), añade siempre `credentials: 'include'` (o `withCredentials: true`).

### 5. Saturación del Hilo Principal por Estados de Alta Frecuencia

- **El Error:** Guardar cada paquete `game_state` entrante (a 30 FPS) en un estado de React (`useState(gameState)`).
- **La Consecuencia:** React intenta reconciliar el DOM virtual 30 veces por segundo. El recolector de basura de JavaScript satura el hilo principal, provocando caídas de fotogramas, desincronización de controles y congelamientos visuales.
- **La Solución:** Mantén las posiciones geométricas de las entidades dentro de Pixi.js o en un búfer tipado mutable. React solo debe escuchar eventos esporádicos (cambio de ronda, muerte de un jugador, fin de partida).

### 6. Olvido de Eliminación de Suscripciones en Sockets y Ventana

- **El Error:** Hacer `socket.on('message', ...)` o `window.addEventListener('keydown', ...)` sin su respectivo `socket.off()` o `window.removeEventListener()` en el retorno del efecto.
- **La Consecuencia:** Cada vez que el usuario navega entre el Lobby y la Partida, se crea un listener adicional en memoria. Al cabo de tres partidas, presionar la barra espaciadora emitirá tres bombas idénticas y los mensajes del chat se recibirán triplicados.

### 7. Manejo Defectuoso de Rutas y Layouts (`<Outlet />` vs. `children`)

- **El Error:** Tratar los componentes de layout de `react-router-dom` v6+ como simples contenedores con `children`.
- **La Consecuencia:** Los componentes anidados no se renderizan, dejando el fondo general (`bg-slate-950`) completamente vacío a pesar de que la URL indica una ruta válida.
- **La Solución:** El componente layout (`AppLayout`) debe incluir obligatoriamente `<Outlet />` donde se insertarán las vistas secundarias.

---

## 7. Internacionalización (i18n): Sistema Ligero con Zustand

Para cumplir con el requerimiento de soporte multi-idioma (mínimo 3 idiomas: ES, EN, IT) sin sobrecargar el proyecto con librerías externas pesadas (como `i18next`), se utiliza un store reactivo con autocompletado estricto en TypeScript y persistencia en `localStorage`.

### A. Diccionarios de Idioma Tipados

```typescript
// real: frontend/src/locales/en/*.ts
export const en = {
  app: {
    title: "ft_bomberman",
    connecting: "Connecting to server...",
  },
  auth: {
    loginTitle: "Kitchen Access",
    usernameLabel: "Chef Name",
    passwordLabel: "Secret Recipe (Password)",
    enterButton: "Enter Kitchen",
  },
  hud: {
    bombs: "Pots",
    lives: "Lives",
    time: "Time",
  },
};

// real: frontend/src/locales/es/*.ts
export const es: typeof en = {
  app: {
    title: "ft_bomberman",
    connecting: "Conectando al servidor...",
  },
  auth: {
    loginTitle: "Acceso a la Cocina",
    usernameLabel: "Nombre de Chef",
    passwordLabel: "Receta Secreta (Contraseña)",
    enterButton: "Entrar a la Cocina",
  },
  hud: {
    bombs: "Ollas",
    lives: "Vidas",
    time: "Tiempo",
  },
};

// real: frontend/src/locales/it/*.ts
export const it: typeof en = {
  app: {
    title: "ft_bomberman",
    connecting: "Connessione al server...",
  },
  auth: {
    loginTitle: "Accesso alla Cucina",
    usernameLabel: "Nome dello Chef",
    passwordLabel: "Ricetta Segreta (Password)",
    enterButton: "Entra in Cucina",
  },
  hud: {
    bombs: "Pentole",
    lives: "Vite",
    time: "Tempo",
  },
};
```

### B. Inferencia de Claves Anidadas y Store con Zustand

```typescript
// frontend/src/locales/useLanguageStore.ts
import { create } from "zustand";
import { persist, createJSONStorage } from "zustand/middleware";
import { en } from "./en";
import { es } from "./es";
import { it } from "./it";

export type Language = "es" | "en" | "it";

const translations = { es, en, it };

// Generación de rutas por puntos recursivas: "auth.loginTitle" | "hud.bombs"
type NestedKeyOf<T> = T extends object
  ? {
      [K in keyof T]: `${Exclude<K, symbol>}${"" extends NestedKeyOf<T[K]> ? "" : `.${NestedKeyOf<T[K]>}`}`;
    }[keyof T]
  : "";

export type TranslationKey = NestedKeyOf<typeof en>;

interface LanguageState {
  language: Language;
  setLanguage: (lang: Language) => void;
  t: (path: TranslationKey) => string;
}

export const useLanguageStore = create<LanguageState>()(
  persist(
    (set, get) => ({
      language: "es",

      setLanguage: (lang: Language) => {
        set({ language: lang });
      },

      t: (path: TranslationKey): string => {
        const lang = get().language;
        const dict = translations[lang] || translations.es;
        const keys = path.split(".");
        let current: any = dict;

        for (const key of keys) {
          if (current && typeof current === "object" && key in current) {
            current = current[key];
          } else {
            return "";
          }
        }

        return typeof current === "string" ? current : "";
      },
    }),
    {
      name: "app_lang",
      storage: createJSONStorage(() => localStorage),
    },
  ),
);
```

### C. Selector de Idioma Visual en Tailwind CSS

```tsx
// frontend/src/components/layout/LanguageSwitcher.tsx
import {
  useLanguageStore,
  type Language,
} from "../../locales/useLanguageStore";

const AVAILABLE_LANGUAGES: { code: Language; label: string }[] = [
  { code: "es", label: "ES" },
  { code: "en", label: "EN" },
  { code: "it", label: "IT" },
];

export function LanguageSwitcher() {
  const { language, setLanguage } = useLanguageStore();

  return (
    <div className="flex items-center bg-slate-900 border border-slate-700 rounded-lg p-0.5 gap-1">
      {AVAILABLE_LANGUAGES.map(({ code, label }) => (
        <button
          key={code}
          type="button"
          onClick={() => setLanguage(code)}
          className={`px-2 py-0.5 text-xs font-bold rounded transition-colors ${
            language === code
              ? "bg-orange-500 text-white shadow-sm"
              : "text-slate-400 hover:text-white hover:bg-slate-800"
          }`}
        >
          {label}
        </button>
      ))}
    </div>
  );
}
```

---

## 8. Verificación y Control de Calidad Pre-Evaluación

Antes de cada merge a `main` o presentación frente a evaluadores, ejecuta estrictamente la siguiente batería de comprobaciones en la carpeta `frontend/`:

```bash
# 1. Validación de tipos sin compilar archivos (TypeScript)
pnpm run typecheck

# 2. Análisis estático y reglas de arquitectura
pnpm run lint

# 3. Compilación limpia para producción
pnpm run build
```

Una vez que los tres comandos finalicen en verde sin advertencias ni errores, levanta el proyecto empaquetado final mediante:

```bash
make
```

Abre Google Chrome en `https://localhost:8443`, presiona `F12` y comprueba que la pestaña **Console** se mantenga con **cero errores y cero advertencias de JavaScript**.
