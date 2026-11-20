# Plan De Aprendizaje Del Frontend

## Objetivo

Aprender y construir el frontend de `ft_transcendence` paso a paso, empezando desde los conceptos básicos y manteniendo una arquitectura comprensible para principiantes.

La base actual es:

```text
React + TypeScript + Vite + pnpm
```

Conservaremos la configuración actual de Vite, TypeScript, ESLint, Docker y Nginx. Primero estudiaremos la teoría y después implementaremos cada parte con comprobaciones.

## Ruta De Aprendizaje

Esta es la sección principal del documento. Se debe seguir de arriba abajo. Las secciones posteriores desarrollan cada fase en el mismo orden.

| Orden | Fase                          | Resultado esperado                                         |
| ----: | ----------------------------- | ---------------------------------------------------------- |
|     0 | Orientación                   | Saber qué archivos y herramientas existen.                 |
|     1 | HTML, CSS y navegador         | Entender cómo aparece la aplicación en el navegador.       |
|     2 | TypeScript, JSX y componentes | Crear componentes tipados y pasar Props.                   |
|     3 | Estado y eventos              | Representar cambios de la interfaz correctamente.          |
|     4 | Calidad y herramientas        | Instalar, comprobar y construir sin romper el proyecto.    |
|     5 | Design system y layout shell  | Construir la base visual reutilizable sin navegación real. |
|     6 | Arquitectura y Estado         | Separar componentes, funcionalidades, servicios y tipos.   |
|     7 | HTTP y autenticación          | Consultar el backend y representar carga y errores.        |
|     8 | WebSockets y lobby            | Recibir eventos y sincronizar usuarios.                    |
|     9 | Tablero y partida             | Representar Bomberman con autoridad del servidor.          |
|    10 | Tests y producción            | Verificar y servir el frontend en Docker/Nginx.            |

### Regla De Avance

No se salta una fase porque una biblioteca permita ocultar el concepto. Por ejemplo, no se instalará Zustand antes de entender `useState`, Props y elevación del Estado, y no se conectará Socket.IO antes de comprender HTTP, eventos y estados de carga.

### Orden Físico Del Documento

```text
Objetivo y ruta principal
  ↓
Estado y reglas del plan
  ↓
Preparación del proyecto y herramientas
  ↓
Fundamentos web, Vite y flujo de arranque
  ↓
React, TypeScript, JSX, Props y Estado
  ↓
Design system, formularios y layout shell
  ↓
Arquitectura y Estado
  ↓
HTTP, WebSockets y lobby
  ↓
Prácticas con respuestas inmediatas
  ↓
Verificación, límites y decisiones
  ↓
Apéndice de instrucciones para futuras IA
```

## Índice

- [1. Objetivo](#objetivo)
- [2. Ruta de aprendizaje](#ruta-de-aprendizaje)
    - [Regla de avance](#regla-de-avance)
    - [Orden físico del documento](#orden-físico-del-documento)
    - [Desglose de las fases](#desglose-de-las-fases)
- **3. Estado y reglas del plan**
    - [Estado actual](#estado-actual)
    - [Estado actual del documento](#estado-actual-del-documento)
    - [Relación con MAIN_PLAN.md](#relación-con-main_planmd)
        - [Prioridad actual de implementación](#prioridad-actual-de-implementación)
        - [FE-01 completada: TailwindCSS, PostCSS y Autoprefixer](#fe-01-completada-tailwindcss-postcss-y-autoprefixer)
            - [Cómo se mantiene este plan](#cómo-se-mantiene-este-plan)
            - [Límites](#límites)
            - [Decisiones de la conversación](#decisiones-de-la-conversación)
- **4. Preparación del proyecto**
    - [Glosario básico](#glosario-básico)
    - [Inventario de archivos](#inventario-de-archivos)
    - [Clasificación de las herramientas](#clasificación-de-las-herramientas)
    - [Utilidad de las herramientas para Bomberman](#utilidad-de-las-herramientas-para-bomberman)
    - [ESLint](#eslint)
    - [Instalación de dependencias con pnpm](#instalación-de-dependencias-con-pnpm)
    - [Dependencias futuras](#dependencias-futuras)
        - [Orden de instalación por Bloques](#orden-de-instalación-por-bloques)
- **5. Fundamentos de web y Vite**
    - [Vocabulario básico](#vocabulario-básico)
    - [Diferencia entre React y Vite](#diferencia-entre-react-y-vite)
    - [Flujo de arranque detallado](#flujo-de-arranque-detallado)
    - [CSS y assets](#css-y-assets)
    - [Docker y Nginx](#docker-y-nginx)
    - [Proxy del desarrollo](#proxy-del-desarrollo)
- **6. React, TypeScript y JSX**
    - [Conceptos fundamentales de React](#conceptos-fundamentales-de-react)
    - [JSX en profundidad](#jsx-en-profundidad)
    - [Recordatorio de sintaxis](#recordatorio-de-sintaxis-react-typescript-y-jsx)
    - [Props y componentes en profundidad](#props-y-componentes-en-profundidad)
    - [Estado en React en profundidad](#estado-en-react-en-profundidad)
    - [Referencia desde C y C++](#referencia-desde-c-y-c)
    - [Reglas prácticas de componentes](#reglas-prácticas-de-componentes)
    - [Por qué crear un componente para algo pequeño](#por-qué-crear-un-componente-para-algo-pequeño)
- **7. Formularios y arquitectura**
    - [Formularios controlados](#formularios-controlados)
    - [Estado local y estado compartido](#estado-local-y-estado-compartido)
    - [Arquitectura inicial recomendada](#arquitectura-inicial-recomendada)
- **8. Comunicación con el backend**
    - [Comunicación HTTP básica](#comunicación-http-básica)
    - [HTTP y WebSocket](#http-y-websocket-no-son-lo-mismo)
- **9. Prácticas**
    - [Bloques de práctica](#bloques-de-práctica)
    - [Comprobación de cada práctica](#comprobación-de-cada-práctica)
- **10. Verificación**
    - [Verificaciones](#verificaciones)
- [Apéndice operativo](#instrucciones-para-futuras-ia)
    - [Instrucciones para futuras IA](#instrucciones-para-futuras-ia)

## Glosario Básico

Estos acrónimos se explican aquí antes de utilizarlos en el resto del documento.

| Acrónimo | Significado en inglés             | Significado en español                                        |
| -------- | --------------------------------- | ------------------------------------------------------------- |
| HTML     | HyperText Markup Language         | Lenguaje de marcado de las páginas web.                       |
| CSS      | Cascading Style Sheets            | Hojas de estilo en cascada.                                   |
| DOM      | Document Object Model             | Representación de la página que el navegador puede modificar. |
| JSX      | JavaScript XML                    | Sintaxis parecida a HTML dentro de JavaScript o TypeScript.   |
| SPA      | Single-Page Application           | Aplicación de una sola página.                                |
| HMR      | Hot Module Replacement            | Sustitución rápida de módulos durante el desarrollo.          |
| API      | Application Programming Interface | Interfaz mediante la que dos programas se comunican.          |
| HTTP     | HyperText Transfer Protocol       | Protocolo usado para peticiones web.                          |
| JSON     | JavaScript Object Notation        | Formato habitual para intercambiar datos.                     |
| UI       | User Interface                    | Interfaz que utiliza el usuario.                              |
| URL      | Uniform Resource Locator          | Dirección de un recurso web.                                  |
| REST     | Representational State Transfer   | Estilo habitual para organizar APIs HTTP.                     |

## Estado Actual

> ⚠️ **Sección histórica:** describe el frontend al principio del Bloque 2. Hoy en `main` ya hay Zustand, router, Pixi (`src/features/game/`), sockets `/chat` y `/game`, lobby, perfil, amigos, chat global e i18n EN/ES/IT. El estado real de cada tarea está en [[TO-DO]].

- `src/App.tsx` ya monta `AppLayout` y `LoginForm`; la demo visual de Vite fue retirada.
- `src/index.css` conserva el tema Tailwind y los estilos globales mínimos del proyecto.
- `src/assets/` ya no contiene los assets del starter de Vite.
- `src/main.tsx` es el punto de entrada de React.
- `vite.config.ts` tiene proxy para `/api` y `/socket.io` hacia el backend.
- Docker construye el frontend y Nginx sirve la aplicación compilada.
- El frontend actual todavía no tiene conexión real con autenticación, partidas ni WebSockets.
- El plan se mantendrá actualizado después de cada decisión o bloque de implementación.

## Relación Con `MAIN_PLAN.md`

`MAIN_PLAN.md` es la fuente de verdad para el tablero del equipo, las dependencias y los Bloques de desbloqueo. `FRONTEND_PLAN.md` es la ruta de estudio y ejecución guiada del frontend.

### Orden De Bloqueo Aplicable Al Frontend

| Orden | Bloque en `MAIN_PLAN.md`                     | Tareas frontend relacionadas                            | Qué se puede hacer                                                                                  |
| ----: | -------------------------------------------- | ------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
|     0 | Bloque 0: base reproducible y bugs heredados | Prerrequisitos del proyecto                             | No iniciar una instalación si el entorno base no está reproducible.                                 |
|     1 | Bloque 1: núcleo compartido                  | `FE-01` y dependencias compartidas                      | Instalar/configurar TailwindCSS, PostCSS y Autoprefixer.                                            |
|     2 | Bloque 2: auth end-to-end y shell            | `AUTH-F-01`, `AUTH-F-02`, `AUTH-F-03`, `FE-02`, `FE-03` | Instalar Zustand junto al bloque de autenticación y construir design system/layout shell.           |
|     3 | Bloque 3: vertical jugable mínima            | `GAME-F-01` y `GAME-F-02` en M13                        | Instalar y usar Pixi.js para el cliente del tablero, después de tener realtime y contrato de juego. |

No se debe interpretar que todas las dependencias frontend se instalan juntas. El orden de ejecución es `FE-01` → `AUTH-F-01/02/03` → `FE-02`/`FE-03` → `GAME-F-01`.

Si este documento y `MAIN_PLAN.md` discrepan sobre una dependencia o criterio de aceptación, se debe señalar la discrepancia antes de marcar la tarea como hecha. El tablero de `MAIN_PLAN.md` decide el bloqueo; este documento decide cómo se estudia y se practica.

## Cómo Se Mantiene Este Plan

Este archivo es la versión visible y persistente del plan. Se actualizará después de cada bloque de aprendizaje, decisión técnica o implementación.

El plan original de la sesión se guardó temporalmente en la memoria interna del asistente como `/memories/session/plan.md`. Esa ruta no forma parte del repositorio ni aparece normalmente en VS Code. Este archivo es la versión que debe consultar el equipo.

Crear y actualizar este documento no consume una cantidad significativa de tokens: solo se modifican las secciones que cambian y no es necesario regenerarlo entero en cada conversación.

## Estado Actual Del Documento

**Última actualización:** 2026-10-01.

### Lo Que Ya Está Explicado

- Estructura completa del frontend y utilidad de cada archivo.
- Navegador, frontend, Node.js, pnpm, TypeScript, React, DOM, SPA, HMR y build.
- HTML, CSS, JSX y flujo `index.html → main.tsx → App.tsx → React DOM`.
- Diferencia entre React y Vite.
- ESLint y la clasificación de herramientas.
- Instalación, eliminación y actualización de dependencias con pnpm.
- Props, Estado, eventos, listas, `key`, formularios y renderizado condicional.
- Uso de `&&`, ternarios y cuidado con el valor `0`.
- Inmutabilidad, Estado derivado, Zustand y elevación del Estado.
- Comparaciones con C y C++.
- Arquitectura futura por componentes, funcionalidades, servicios y tipos.
- HTTP, estados de una petición y WebSocket.
- TailwindCSS, PostCSS y Autoprefixer ya están instalados y configurados para FE-01.
- Zustand y Pixi.js están decididos como próximas dependencias, pero todavía no están instalados.
- FE-01 está implementada y validada localmente; FE-02, FEM y FE-03 todavía no están implementadas.
- El orden de bloqueo se ha contrastado con `MAIN_PLAN.md`: FE-01 está en Bloque 1; AUTH-F-01/02/03, FE-02 y FE-03 en Bloque 2; Pixi/GAME-F-01 en Bloque 3.

### Situación Del Código

> ⚠️ Histórico, igual que "Estado Actual".

- El frontend conserva la base de Vite + React + TypeScript, con `AppLayout` y `LoginForm` como primera estructura propia.
- Se retiró el contenido visual y los assets por defecto de React/Vite.
- TailwindCSS `4.3.3`, `@tailwindcss/postcss`, PostCSS y Autoprefixer aparecen instalados en `frontend/package.json`.
- `frontend/postcss.config.mjs` configura el plugin PostCSS de Tailwind y Autoprefixer.
- `frontend/src/index.css` importa Tailwind y define el tema inicial de la arena.
- Los componentes actuales ya utilizan clases utilitarias Tailwind.
- Zustand y Pixi.js todavía no aparecen instalados en `frontend/package.json`.
- No existe todavía conexión real con autenticación, lobby, API o WebSocket.
- `wiki/` está ignorado por Git intencionadamente; el equipo copiará manualmente este archivo a su repositorio de wiki.

### Siguiente Paso Exacto

> ⚠️ Histórico: estos pasos ya se hicieron. Para saber qué coger ahora, mira [[TO-DO]].

El siguiente paso desbloqueado por `MAIN_PLAN.md` es `FE-02`, dentro del Bloque 2, después de `AUTH-F-01/02/03`:

1. Instalar las dependencias de `AUTH-F-01`, incluido Zustand.
2. Confirmar la sesión compartida de `AUTH-F-03`.
3. Crear los diez componentes de `FE-02` usando el tema Tailwind existente.
4. Ejecutar `typecheck`, `lint` y `build`.

Después se continuará con `FE-03`.

Pixi.js queda pospuesto al Bloque 3, cuando `GAME-F-01` pueda inicializar el viewport con realtime disponible.

No se implementará navegación real entre vistas en este bloque.

## TODO Principal

FE-01 no aparece aquí porque ya está completada y validada localmente.

1. **AUTH-F-01 — Dependencias de autenticación frontend**
    - Instalar Zustand, `react-router-dom` y `socket.io-client` según `MAIN_PLAN.md` (Axios se descartó: se usa `fetch`).
    - Validar que el build sigue funcionando.
2. **AUTH-F-02 — Cliente HTTP**
    - Crear el cliente común para base URL, cookies y errores (hecho: `src/api/api.ts`, `apiFetch` con `fetch`, sin interceptores).
3. **AUTH-F-03 — Estado de autenticación**
    - Crear el store de sesión.
    - Comprobar la sesión al iniciar la aplicación.
4. **FE-02/FEM — Design system mínimo**
    - Crear `Button`, `Input`, `Card`, `Modal`, `Toast`, `Badge`, `Spinner`, `Avatar`, `Tabs` y `Table`.
5. **FE-03 — Layout shell**
    - Crear `Navbar`, `Footer`, enlaces legales y contenedor responsive.
    - Resolver antes de marcarla como terminada la discrepancia de navegación real indicada por `MAIN_PLAN.md`.
6. **RT-F-01 — Store y ciclo de vida WebSocket**
    - Conectar el cliente cuando exista el gateway autenticado.
7. **GAME-F-01 — Viewport Pixi.js**
    - Instalar Pixi.js e inicializar el viewport solo en el Bloque 3.

### Criterio Para Marcar Una Tarea Como Hecha

Una tarea del TODO desaparece de la lista pendiente cuando:

- Su criterio de aceptación de `MAIN_PLAN.md` está cumplido.
- El código está integrado en el frontend actual.
- `pnpm run typecheck` pasa.
- `pnpm run lint` pasa.
- `pnpm run build` pasa.
- La evidencia o explicación queda documentada cuando corresponda.

## Prioridad Actual De Implementación

Esta prioridad sigue el orden de bloqueo de `MAIN_PLAN.md`. Las dependencias se instalarán en la iteración correspondiente, no todas juntas.

### FE-02: Design System Mínimo

**Bloque:** 2. Depende de `FE-01` y del shell de autenticación definido por `AUTH-F-03`.

**Objetivo:** crear componentes visuales reutilizables antes de construir pantallas grandes.

**Componentes incluidos:**

1. `Button`.
2. `Input`.
3. `Card`.
4. `Modal`.
5. `Toast`.
6. `Badge`.
7. `Spinner`.
8. `Avatar`.
9. `Tabs`.
10. `Table`.

**Criterio FEM: diez componentes reutilizables como módulo menor.**

Cada componente deberá tener:

- Props tipadas.
- Estilos coherentes con el tema.
- Variantes solo cuando exista una necesidad real.
- Estado de interacción cuando corresponda.
- Accesibilidad básica.
- Un ejemplo de uso.
- Una responsabilidad clara.

No se añadirán más componentes al design system por ahora. Los diez anteriores son suficientes para iniciar el proyecto.

### FE-03: Layout Shell

**Bloque:** 2. Depende de `FE-02` y `AUTH-F-03`.

**Objetivo:** crear la estructura visual común de la aplicación.

**Incluye:**

- `Navbar`.
- `Footer`.
- Enlaces legales.
- Contenedor responsive.
- Espacios y anchos máximos coherentes.
- Zonas preparadas para contenido futuro.

**Relaciones:** `FEMFE-02` y `AUTH-F-03`.

**Límite de estudio actual:** no se instalará ni configurará un sistema completo de rutas antes de estudiar la navegación.

**Discrepancia pendiente:** `MAIN_PLAN.md` describe el criterio de FE-03 como “navegación real en todas las vistas”, mientras que la decisión actual de este plan pospone la navegación real. Antes de marcar FE-03 como `Done`, el equipo debe reconciliar ambos criterios. El layout shell puede prepararse sin declarar la tarea terminada.

### Dependencias De Esta Prioridad

| Dependencia  | Tipo                              | Uso previsto                                           | Estado             |
| ------------ | --------------------------------- | ------------------------------------------------------ | ------------------ |
| TailwindCSS  | Herramienta/framework de estilos  | Clases utilitarias y tema visual.                      | Instalado FE-01.   |
| PostCSS      | Herramienta de transformación CSS | Integrar el pipeline de estilos.                       | Configurado FE-01. |
| Autoprefixer | Plugin de PostCSS                 | Añadir prefijos CSS cuando sean necesarios.            | Configurado FE-01. |
| Zustand      | Biblioteca de gestión de Estado   | Estado compartido cuando los componentes lo necesiten. | Por instalar.      |
| Pixi.js      | Biblioteca de renderizado 2D      | Tablero y elementos visuales del juego.                | Por instalar.      |

Zustand se instalará en el Bloque 2 mediante `AUTH-F-01`, junto con las dependencias de sesión que define `MAIN_PLAN.md`. Pixi.js se instalará en el Bloque 3, al iniciar `GAME-F-01`. No se utilizará código de Pixi antes de ese punto.

## Inventario De Archivos

| Archivo o carpeta             | Para qué sirve                                         |                    ¿Por defecto? |                                   ¿Se puede borrar? |
| ----------------------------- | ------------------------------------------------------ | -------------------------------: | --------------------------------------------------: |
| `frontend/package.json`       | Nombre, scripts y dependencias del frontend.           |  Sí, generado/adaptado por Vite. |                  No, salvo reconstruir el proyecto. |
| `frontend/pnpm-lock.yaml`     | Guarda las versiones exactas instaladas.               |               Generado por pnpm. |                   No manualmente; debe conservarse. |
| `frontend/index.html`         | Documento HTML base y elemento `#root`.                |           Sí, plantilla de Vite. |                                No. Se puede editar. |
| `frontend/vite.config.ts`     | Configura Vite, React, puerto, proxy HTTP y WebSocket. |        Sí, adaptado al proyecto. |                            No mientras usemos Vite. |
| `frontend/tsconfig.json`      | Une las configuraciones de TypeScript.                 |                              Sí. |                                     No recomendado. |
| `frontend/tsconfig.app.json`  | TypeScript para `src`, JSX y DOM.                      |                    Sí, adaptado. |                          No; participa en el build. |
| `frontend/tsconfig.node.json` | TypeScript para `vite.config.ts` y Node.js.            |                              Sí. |                No mientras exista `vite.config.ts`. |
| `frontend/eslint.config.js`   | Reglas de calidad, TypeScript y React Hooks.           |                    Sí, adaptado. |                                     No recomendado. |
| `frontend/Dockerfile`         | Construye la SPA y la sirve con Nginx.                 | No exactamente; es del proyecto. |                          No mientras usemos Docker. |
| `frontend/nginx.conf`         | Sirve `dist` y permite rutas SPA.                      |             No; es del proyecto. |                           No mientras usemos Nginx. |
| `frontend/README.md`          | Documentación heredada de Vite.                        |                              Sí. |                   Sí, aunque conviene reemplazarlo. |
| `frontend/.gitignore`         | Archivos que Git debe ignorar.                         |                              Sí. |                                     No recomendado. |
| `frontend/.dockerignore`      | Archivos que Docker no debe copiar.                    |                        Adaptado. |                                     No recomendado. |
| `frontend/node_modules/`      | Dependencias instaladas localmente.                    |                        Generada. | Sí; se regenera con `pnpm install`. No se versiona. |

## Clasificación De Las Herramientas

| Herramienta                   | Categoría                         | Función                                                    |
| ----------------------------- | --------------------------------- | ---------------------------------------------------------- |
| TypeScript                    | Lenguaje                          | Escribir JavaScript con tipos.                             |
| Node.js                       | Entorno de ejecución              | Ejecutar Vite, TypeScript y ESLint fuera del navegador.    |
| pnpm                          | Gestor de paquetes                | Instalar y mantener dependencias.                          |
| React                         | Biblioteca de interfaz            | Crear componentes, estado y eventos.                       |
| React DOM                     | Biblioteca de renderizado         | Montar React en el DOM del navegador.                      |
| Vite                          | Herramienta de desarrollo y build | Servidor local, HMR, proxy y compilación.                  |
| `@vitejs/plugin-react`        | Plugin de Vite                    | Permitir que Vite procese React y JSX.                     |
| ESLint                        | Herramienta de calidad            | Detectar errores y malas prácticas.                        |
| `typescript-eslint`           | Plugin y parser de ESLint         | Permitir que ESLint analice TypeScript.                    |
| `eslint-plugin-react-hooks`   | Plugin de ESLint                  | Comprobar el uso correcto de Hooks.                        |
| `eslint-plugin-react-refresh` | Plugin de ESLint                  | Comprobar compatibilidad con React Refresh.                |
| `@types/*`                    | Paquetes de tipos                 | Dar información a TypeScript sobre bibliotecas JavaScript. |
| Docker                        | Infraestructura                   | Construir y ejecutar el frontend en un contenedor.         |
| Nginx                         | Servidor web                      | Servir los archivos finales generados por Vite.            |

### Herramientas Instaladas Frente A Herramientas Propuestas

`frontend/package.json` es la fuente de verdad sobre lo instalado. Actualmente contiene React, React DOM, Vite, TypeScript y ESLint, además de sus plugins y tipos.

`wiki/SET-UP.md` documenta TailwindCSS, Pixi.js y Zustand. Son decisiones aprobadas para fases concretas, pero todavía no son dependencias instaladas del frontend.

No se debe decir que una biblioteca forma parte del stack instalado hasta que aparezca en `package.json` y en `pnpm-lock.yaml`.

### Categorías

| Categoría                 | Ejemplos                      | Significado                                         |
| ------------------------- | ----------------------------- | --------------------------------------------------- |
| Lenguaje                  | TypeScript                    | Sintaxis con la que escribimos el código.           |
| Entorno                   | Node.js                       | Ejecuta herramientas fuera del navegador.           |
| Gestor                    | pnpm                          | Instala y mantiene paquetes.                        |
| Biblioteca principal      | React                         | Construye la interfaz mediante componentes.         |
| Biblioteca auxiliar       | React DOM                     | Conecta React con el DOM del navegador.             |
| Herramienta de desarrollo | Vite                          | Sirve, transforma y compila el proyecto.            |
| Plugin                    | `@vitejs/plugin-react`        | Añade soporte de React a Vite.                      |
| Plugin auxiliar           | `eslint-plugin-react-hooks`   | Añade reglas de Hooks a ESLint.                     |
| Tipos                     | `@types/react`, `@types/node` | Ayudan a TypeScript durante el desarrollo.          |
| Calidad                   | ESLint                        | Detecta errores y malas prácticas.                  |
| Gestión de estado         | Zustand                       | Comparte datos entre funcionalidades y componentes. |
| Navegación                | `react-router-dom`            | Gestiona rutas de la aplicación.                    |
| Motor 2D                  | Pixi.js                       | Renderiza el tablero y elementos del juego.         |
| Tests                     | Vitest y Testing Library      | Comprueban lógica e interfaz.                       |
| Infraestructura           | Docker y Nginx                | Construyen y sirven la aplicación.                  |

Una biblioteca auxiliar no es necesariamente una biblioteca de React. Por ejemplo, `@vitejs/plugin-react` es un plugin de Vite y `eslint-plugin-react-hooks` es un plugin de ESLint.

## Utilidad De Las Herramientas Para Bomberman

La utilidad de una herramienta no se mide solo por que esté de moda. La decisión debe responder a un problema concreto del proyecto.

| Herramienta                   | Categoría                         | Utilidad concreta para Bomberman                                          |
| ----------------------------- | --------------------------------- | ------------------------------------------------------------------------- |
| TypeScript                    | Lenguaje                          | Define jugadores, bombas, casillas, eventos y respuestas del backend.     |
| Node.js                       | Entorno de ejecución              | Ejecuta Vite, TypeScript, ESLint y los comandos del proyecto.             |
| pnpm                          | Gestor de paquetes                | Instala versiones reproducibles y separa ejecución de desarrollo.         |
| React                         | Biblioteca de interfaz            | Divide lobby, jugadores, chat, HUD y pantallas en componentes.            |
| React DOM                     | Biblioteca auxiliar de React      | Monta el árbol React dentro del DOM del navegador.                        |
| Vite                          | Herramienta de desarrollo y build | Ofrece servidor rápido, HMR, proxy y build de producción.                 |
| `@vitejs/plugin-react`        | Plugin de Vite                    | Permite que Vite transforme React y JSX.                                  |
| ESLint                        | Herramienta de calidad            | Detecta Hooks incorrectos, variables sin usar e imports inútiles.         |
| `typescript-eslint`           | Plugin de ESLint                  | Permite que ESLint entienda TypeScript.                                   |
| `eslint-plugin-react-hooks`   | Plugin de ESLint                  | Comprueba las reglas de `useState` y otros Hooks.                         |
| `eslint-plugin-react-refresh` | Plugin de ESLint                  | Protege la compatibilidad con la recarga rápida de React.                 |
| `@types/*`                    | Paquetes de tipos                 | Da a TypeScript información sobre React, Node y otras bibliotecas.        |
| TailwindCSS                   | Herramienta de estilos            | Construye el tema visual, HUD, lobby y componentes FE-02.                 |
| PostCSS                       | Herramienta CSS                   | Procesa y transforma el CSS del pipeline de Tailwind.                     |
| Autoprefixer                  | Plugin de PostCSS                 | Añade prefijos CSS para compatibilidad entre navegadores.                 |
| Axios                         | Biblioteca cliente HTTP           | Centraliza peticiones, cookies, errores e interceptores de autenticación. |
| `react-router-dom`            | Biblioteca de navegación          | Organiza login, lobby, perfil y partida cuando llegue la navegación.      |
| Zustand                       | Biblioteca de Estado              | Comparte sesión, lobby, chat y Estado común sin prop drilling.            |
| `socket.io-client`            | Biblioteca cliente WebSocket      | Conecta el navegador con el gateway de tiempo real y la reconexión.       |
| Pixi.js                       | Biblioteca de renderizado 2D      | Renderiza tablero, jugadores, bombas y explosiones.                       |
| Vitest                        | Ejecutor de tests                 | Prueba reglas y funciones sin abrir una partida completa.                 |
| Testing Library               | Biblioteca de tests de interfaz   | Prueba componentes como los usaría una persona.                           |
| i18next                       | Biblioteca de traducciones        | Mantiene textos en español, inglés y francés si se activa el bonus.       |
| Zod                           | Biblioteca de validación          | Valida respuestas o datos externos antes de usarlos en la interfaz.       |
| Prettier                      | Herramienta de formato            | Mantiene un formato uniforme en el equipo.                                |
| Docker                        | Infraestructura                   | Reproduce Node, pnpm y el build en todos los ordenadores.                 |
| Nginx                         | Servidor web                      | Sirve `dist` y redirige rutas SPA en producción.                          |

La herramienta no sustituye al conocimiento del problema. React no decide las reglas de las bombas, TypeScript no valida por sí solo lo que envía un usuario y Socket.IO no convierte automáticamente el cliente en un juego sincronizado.

### Qué Ocurriría Sin Estas Herramientas

#### Lenguaje, entorno y gestor

Sin TypeScript los datos de jugadores, bombas y eventos podrían tener formas incorrectas sin detectarse hasta la ejecución. JavaScript seguiría siendo válido, pero exigiría más comprobaciones manuales.

Sin Node.js cada persona tendría que mantener versiones compatibles de las herramientas por separado. Docker ayuda a reproducir el entorno, pero Node sigue siendo necesario durante el desarrollo local y la construcción.

Sin pnpm podríamos usar npm, pero cambiaría el flujo documentado del equipo. Instalar paquetes manualmente haría imposible garantizar las mismas versiones.

#### Interfaz y build

Sin React tendríamos que manipular el DOM manualmente. Con un tablero, lobby, HUD y chat crecería el código repetido y sería más fácil dejar la interfaz en un estado incoherente.

Sin React DOM React no tendría el adaptador que monta sus componentes dentro de la página web.

Sin Vite podríamos usar Webpack u otra herramienta, pero tendríamos que mantener más configuración para transformar TypeScript, JSX, CSS, assets, proxy y build.

Los plugins de Vite y ESLint son auxiliares: no son la aplicación, pero conectan las herramientas principales con React, TypeScript, Hooks y HMR.

#### Calidad y tipos

Sin ESLint los errores pequeños llegarían a revisión o aparecerían como comportamientos sutiles durante una partida.

Sin `typescript-eslint`, ESLint no comprendería correctamente los archivos TypeScript. Sin `eslint-plugin-react-hooks`, podríamos usar Hooks en lugares incorrectos.

Sin `@types/*` la aplicación podría ejecutarse, pero el editor perdería autocompletado y muchas comprobaciones útiles.

#### Estilos y design system

Sin TailwindCSS mantendríamos más reglas CSS manuales para la paleta, estados, responsive y componentes FE-02. Se podría hacer, pero habría más duplicación.

Sin PostCSS y Autoprefixer, la integración y compatibilidad del pipeline CSS requerirían configuración adicional o trabajo manual.

#### Comunicación, Estado y navegación

Sin Axios `fetch` seguiría funcionando, pero repetiríamos la configuración de cookies, errores, base URL e interceptores en distintos lugares.

Sin Zustand podríamos pasar todo mediante Props, pero sesión, lobby y chat acabarían atravesando componentes que no usan esos datos. Zustand no reemplaza `useState`; organiza Estado compartido.

Sin `socket.io-client` usaríamos WebSocket nativo y tendríamos que construir reconexión, eventos, errores y contratos a mano.

`react-router-dom` se reservará para cuando exista navegación real. No instalarlo ahora evita añadir rutas antes de que el equipo haya estudiado el shell y sus dependencias.

#### Juego, tests y operación

Sin Pixi.js podríamos usar DOM o Canvas manual, pero tendríamos que crear más infraestructura para sprites, escenas, escalado y renderizado eficiente. Pixi.js se utilizará únicamente en el Bloque 3.

Sin Vitest y Testing Library dependeríamos más de pruebas manuales y podríamos romper componentes sin detectarlo.

Sin i18next los textos de varios idiomas quedarían dispersos. Sin Zod una respuesta externa inesperada podría romper la interfaz. Prettier no cambia el comportamiento, pero reduce ruido en revisiones.

Sin Docker y Nginx el despliegue seguiría siendo posible, pero habría más diferencias entre máquinas y habría que resolver de otra manera el servido de `dist` y las rutas SPA.

## ESLint

ESLint analiza el código y detecta problemas antes de ejecutar la aplicación.

Ejemplos:

- Variables sin utilizar.
- Imports innecesarios.
- Uso incorrecto de Hooks.
- Errores comunes de JavaScript o TypeScript.

ESLint pertenece al stack en la categoría **herramientas de desarrollo y calidad**, no en la categoría de bibliotecas de ejecución.

Se ejecuta con:

```bash
pnpm run lint
```

ESLint no sustituye a TypeScript:

```text
TypeScript → tipos y compilación
ESLint     → reglas de calidad y malas prácticas
```

## Diferencia Entre React Y Vite

```text
React = construye la interfaz
Vite  = prepara, sirve y compila el proyecto
```

React se ocupa de:

- Componentes.
- Props.
- Estado.
- Eventos.
- Actualización de la pantalla.

Vite se ocupa de:

- Servidor de desarrollo.
- HMR o recarga rápida de módulos.
- Transformar TypeScript y JSX.
- Proxy hacia el backend.
- Crear la carpeta `dist` para producción.

La relación es:

```text
Código React + TypeScript
            ↓
           Vite
            ↓
JavaScript y CSS para el navegador
```

Vite no es React y no define la interfaz del juego.

## Instalación De Dependencias Con pnpm

### Instalar lo que ya está declarado

```bash
cd frontend
pnpm install
```

Lee `package.json` y `pnpm-lock.yaml`, y crea o actualiza `node_modules`.

Se utiliza después de clonar el proyecto, después de borrar `node_modules` o cuando otra persona ha cambiado las dependencias.

### Añadir una biblioteca de ejecución

```bash
pnpm add nombre-del-paquete
```

Modifica:

- `package.json` en `dependencies`.
- `pnpm-lock.yaml`.
- `node_modules`.

### Añadir una herramienta de desarrollo

```bash
pnpm add -D nombre-del-paquete
```

La añade en `devDependencies`. Se utiliza para herramientas como tests, formateadores o análisis de código que no necesita el navegador en producción.

### Eliminar una dependencia

```bash
pnpm remove nombre-del-paquete
```

Actualiza `package.json`, `pnpm-lock.yaml` y `node_modules`.

### Actualizar dependencias

```bash
pnpm update
```

Puede cambiar varias versiones y debe usarse entendiendo qué se va a actualizar.

### Ejecutar una herramienta instalada

```bash
pnpm exec eslint .
```

Normalmente usaremos los scripts de `package.json`, por ejemplo `pnpm run lint`, porque documentan el comando oficial del proyecto.

### Ejecutar una herramienta temporal

```bash
pnpm dlx nombre-de-la-herramienta
```

Sirve para comandos puntuales. No añade automáticamente la herramienta al proyecto.

### Regla importante

No se debe editar manualmente `pnpm-lock.yaml`. Los comandos de pnpm lo mantienen sincronizado.

### Qué debe cambiar con cada instalación

| Acción                | `package.json` | `pnpm-lock.yaml` | `node_modules` | Código fuente |
| --------------------- | -------------: | ---------------: | -------------: | ------------: |
| `pnpm install`        | Normalmente no |   Normalmente no |             Sí |            No |
| `pnpm add paquete`    |             Sí |               Sí |             Sí |            No |
| `pnpm add -D paquete` |             Sí |               Sí |             Sí |            No |
| `pnpm remove paquete` |             Sí |               Sí |             Sí |            No |
| `pnpm run build`      |             No |               No |             No |            No |
| `pnpm run lint`       |             No |               No |             No |            No |

### Cuándo actualizar documentación

- `package.json`: cuando se añade, elimina o cambia una dependencia o script.
- `pnpm-lock.yaml`: lo actualiza pnpm automáticamente.
- `wiki/SET-UP.md`: cuando el equipo toma una decisión técnica.
- `frontend/README.md`: cuando cambian las instrucciones de instalación o ejecución.
- `Dockerfile`: cuando cambia la construcción o ejecución del contenedor.
- `vite.config.ts`: cuando cambia el servidor de desarrollo, el proxy o los plugins.

## Dependencias Futuras

Esta tabla reúne dependencias ya resueltas y futuras. Las futuras se utilizarán solo cuando se cumpla la condición indicada y respetando los Bloques de `MAIN_PLAN.md`.

| Biblioteca         | Categoría                    | Cuándo se usará                                                                                 | Estado      |
| ------------------ | ---------------------------- | ----------------------------------------------------------------------------------------------- | ----------- |
| TailwindCSS        | Estilos utilitarios          | FE-01: definir clases utilitarias, tema y paleta.                                               | Instalado   |
| PostCSS            | Herramienta CSS              | FE-01: procesar el pipeline de TailwindCSS.                                                     | Configurado |
| Autoprefixer       | Plugin de PostCSS            | FE-01: añadir compatibilidad CSS después de verificar la versión.                               | Configurado |
| Axios              | Cliente HTTP                 | AUTH-F-01: centralizar cookies, base URL, errores e interceptores.                              | Futuro      |
| Zustand            | Gestor de Estado             | AUTH-F-01/AUTH-F-03: sesión y Estado compartido posterior.                                      | Futuro      |
| `socket.io-client` | Cliente WebSocket            | AUTH-F-01/RT-F-01: conectar cuando el gateway autenticado pueda recibir conexiones.             | Futuro      |
| `react-router-dom` | Navegación                   | Cuando se desbloqueen las rutas reales de login, lobby, perfil y juego.                         | Futuro      |
| Pixi.js            | Renderizado 2D               | GAME-F-01: cuando realtime y el contrato de juego estén disponibles.                            | Futuro      |
| Vitest             | Tests                        | Cuando exista lógica o componentes suficientes para probar sin depender del navegador completo. | Futuro      |
| Testing Library    | Tests de interfaz            | Junto a Vitest, cuando existan componentes del design system y formularios.                     | Futuro      |
| i18next            | Traducciones                 | Solo si el equipo activa el bonus de multi-idioma `FE-06`.                                      | Futuro      |
| Zod                | Validación de datos externos | Cuando los contratos HTTP/WS necesiten validación adicional en el cliente.                      | Futuro      |
| Prettier           | Formateo                     | Solo si el equipo decide incorporarlo al flujo de calidad.                                      | Futuro      |

### Orden De Instalación Por Bloques

| Bloque | Tareas de `MAIN_PLAN.md`                                | Instalaciones o configuración permitida                                            | No hacer todavía                                                 |
| -----: | ------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
|      0 | `INF-*`, `SHR-01`, `SHR-03`, `SHR-04` y deuda urgente   | Verificar entorno, estructura y contratos base.                                    | No instalar dependencias frontend de producto.                   |
|      1 | `FE-01`, `SHR-02`, `SHR-05`                             | Validar TailwindCSS, PostCSS y Autoprefixer ya configurados.                       | No Zustand, router ni Pixi.js.                                   |
|      2 | `AUTH-F-01`, `AUTH-F-02`, `AUTH-F-03`, `FE-02`, `FE-03` | Axios, Zustand, Socket.IO Client y design system/layout shell según dependencias.  | No inicializar Pixi ni tablero.                                  |
|      3 | `RT-F-*`, `GAME-F-01`, `GAME-F-02`                      | Pixi.js y viewport del juego cuando exista contrato y realtime.                    | No añadir funcionalidades de bonus antes de la vertical jugable. |
|     4+ | `FE-04` en adelante y bloques posteriores               | Router, tests, i18n, Zod o Prettier solo si la tarea correspondiente está abierta. | No instalar por anticipación.                                    |

Zustand y Pixi.js son las decisiones actuales del proyecto para Estado compartido y renderizado 2D.

Las variables `VITE_*` se incorporan al código que llega al navegador. Por tanto, pueden contener URLs públicas, pero nunca contraseñas, tokens privados ni secretos.

## Desglose De Las Fases

La ruta se seguirá en orden. Una fase puede contener varias conversaciones o implementaciones, pero no se avanzará a la siguiente sin entender y comprobar la anterior.

Los nombres técnicos que aparecen en esta hoja de ruta son etiquetas de orientación. Se explicarán en las secciones posteriores antes de usarlos en una implementación.

### Fase 0: Orientación Y Estado Del Proyecto

**Objetivo:** saber qué existe antes de modificarlo.

Se estudia:

- Inventario de archivos.
- Dependencias instaladas.
- Scripts disponibles.
- Servidores de desarrollo y producción.
- Estado actual de `App.tsx`.

**Práctica:** arrancar la demo y localizar `index.html`, `main.tsx` y `App.tsx`.

**Avance permitido cuando:** se puede describir el recorrido desde el navegador hasta `App`.

### Fase 1: HTML, CSS Y El Navegador

**Objetivo:** entender dónde aparece la aplicación.

Se estudia:

- HTML y su función estructural.
- CSS y su función visual.
- DOM y montaje en `#root`.
- Assets de `src` y `public`.

**Práctica:** identificar qué estilos globales pertenecen a `index.css` y qué clases utilitarias vienen de TailwindCSS.

**Avance permitido cuando:** se entiende que React no reemplaza el navegador, sino que modifica la interfaz dentro del DOM.

### Fase 2: TypeScript, JSX Y Componentes

**Objetivo:** escribir componentes pequeños y tipados.

Se estudia:

- Tipos primitivos.
- `type` e `interface`.
- `.ts` frente a `.tsx`.
- JSX.
- Componentes.
- Props.
- Listas y `key`.

**Práctica:** crear mentalmente `PlayerCard`, `BombInfo` y `PlayerList` con Props de Bomberman.

**Avance permitido cuando:** se puede explicar qué datos recibe cada componente y qué parte solo representa.

### Fase 3: Estado Y Eventos

**Objetivo:** representar datos que cambian en la interfaz.

Se estudia:

- `useState`.
- Eventos de teclado y ratón.
- Inmutabilidad.
- Estado derivado.
- Renderizado condicional.
- Formularios controlados.

**Práctica:** contador de bombas, posición de práctica, estado `waiting/playing/finished` y login local.

**Avance permitido cuando:** se sabe qué debe ser Estado y qué dato debe calcularse.

### Fase 4: Calidad Y Herramientas

**Objetivo:** trabajar de forma reproducible y detectar errores pronto.

Se estudia:

- `pnpm install`.
- `pnpm add` y `pnpm add -D`.
- `typecheck`.
- ESLint.
- Build de Vite.
- Lockfile.

**Práctica:** ejecutar `typecheck`, `lint` y `build` después de una modificación pequeña.

**Avance permitido cuando:** se sabe qué comando usar y qué archivo debe cambiar al añadir una dependencia.

### Fase 5: Design System, Tailwind Y Layout Shell

**Objetivo:** construir una base visual reutilizable antes de crear pantallas completas.

Se estudia y se implementa:

- TailwindCSS.
- PostCSS y Autoprefixer.
- Tema y paleta visual.
- Clases utilitarias.
- `Button`, `Input`, `Card`, `Modal`, `Toast`, `Badge`, `Spinner`, `Avatar`, `Tabs` y `Table`.
- `Navbar`, `Footer` y contenedor responsive.

**Práctica de la fase:** construir una página de prueba sin navegación real que utilice los diez componentes y el layout shell.

**Avance permitido cuando:** se cumplen los criterios de la sección de prioridad y `typecheck`, `lint` y `build` pasan.

### FE-01 Completada: TailwindCSS, PostCSS Y Autoprefixer

FE-01 está completada localmente. No es una tarea pendiente del TODO principal.

#### Qué Se Instaló

- `tailwindcss@4.3.3`: genera clases utilitarias y procesa el tema visual.
- `@tailwindcss/postcss@4.3.3`: conecta Tailwind v4 con PostCSS.
- `postcss@8.5.28`: ejecuta una cadena de transformaciones sobre el CSS.
- `autoprefixer@10.6.1`: añade prefijos CSS cuando son necesarios para los navegadores configurados.

#### Por Qué Es Útil PostCSS

PostCSS es un procesador de CSS basado en plugins. No es un framework visual ni sustituye a Tailwind. Es la cadena que recibe el CSS escrito por el equipo y ejecuta transformaciones antes de entregarlo al navegador.

En este proyecto permite que el CSS pase por el plugin oficial de Tailwind:

```text
index.css
	↓
PostCSS
	↓
@tailwindcss/postcss
	↓
CSS final con utilidades y tema
```

Sin PostCSS tendríamos que configurar otra integración para que `@import "tailwindcss"`, las clases utilitarias y `@theme` se transformasen durante el build.

#### Por Qué Es Útil Autoprefixer

Autoprefixer analiza el CSS final y añade prefijos de compatibilidad cuando la configuración de navegadores los necesita. Por ejemplo, puede transformar algunas propiedades modernas en variantes compatibles con navegadores concretos.

No hace que una propiedad desconocida funcione mágicamente ni reemplaza las pruebas en navegador. Su utilidad es reducir trabajo manual y mantener una salida CSS más compatible.

Aunque los navegadores modernos necesitan menos prefijos que antes, se mantiene explícito porque forma parte del pipeline solicitado para FE-01 y también protege el CSS propio que añadiremos al design system.

#### Por Qué Es Útil TailwindCSS

TailwindCSS ofrece clases utilitarias para construir rápidamente:

- Layout responsive.
- Espaciado.
- Tipografía.
- Colores.
- Bordes y radios.
- Estados como `hover`, `focus` y `disabled`.
- Componentes visuales consistentes.

En Bomberman esto permite crear el HUD, lobby, formularios, tarjetas de jugadores y feedback de conexión usando una escala común en vez de inventar valores distintos en cada componente.

TailwindCSS no crea componentes React, no decide la arquitectura y no implementa el juego. Solo genera estilos a partir de las clases utilizadas.

### Fase 6: Arquitectura De La Aplicación

**Objetivo:** dividir la aplicación sin crear complejidad innecesaria.

Se estudia:

- Componentes reutilizables.
- Carpetas `components`, `features`, `services` y `types`.
- Estado local frente a estado compartido.
- Elevación del Estado.
- Zustand.

**Práctica:** separar una vista de lobby en encabezado, lista de jugadores, estado de partida y chat.

**Avance permitido cuando:** cada componente tiene una responsabilidad clara y no hay Estado duplicado sin necesidad.

### Fase 7: HTTP Y Autenticación

**Objetivo:** conectar la interfaz con operaciones normales del backend.

Se estudia:

- `fetch`.
- JSON.
- API REST.
- Estados `idle`, `loading`, `success` y `error`.
- Cookies de autenticación.
- Formularios de login y registro.

**Práctica:** consultar `/api/health` y representar carga, éxito y error.

**Avance permitido cuando:** una pantalla puede consultar datos sin mezclar la petición directamente con toda la interfaz.

### Fase 8: WebSockets Y Lobby

**Objetivo:** recibir eventos sin consultar continuamente mediante HTTP.

Se estudia:

- Conexión persistente.
- Eventos.
- Reconexión.
- Salas.
- Estado de conexión.
- `socket.io-client`.

**Práctica:** mostrar jugadores que entran y salen de un lobby.

**Avance permitido cuando:** se entiende qué datos son HTTP y cuáles son eventos en tiempo real.

### Fase 9: Tablero Y Partida

**Objetivo:** representar el estado de Bomberman.

Se estudia:

- Modelo de casillas.
- Jugadores.
- Bombas.
- Explosiones.
- Renderizado 2D.
- Inputs del jugador.
- Autoridad del servidor.

**Práctica:** mostrar un tablero estático y después conectarlo a eventos reales.

**Avance permitido cuando:** el cliente representa el estado del servidor y no inventa colisiones o resultados.

### Fase 10: Tests Y Producción

**Objetivo:** comprobar el frontend y preparar el despliegue.

Se estudia:

- Tests de componentes.
- Tests de servicios.
- Build de producción.
- Docker.
- Nginx.
- Rutas SPA.
- Errores de red.

**Práctica:** construir la imagen y verificar que una ruta de la SPA funciona después de refrescar.

**Avance permitido cuando:** la aplicación se puede construir, servir y comprobar de forma repetible.

### Estado De Las Fases

| Fase                             | Estado                | Próxima acción                                                |
| -------------------------------- | --------------------- | ------------------------------------------------------------- |
| 0. Orientación                   | Explicada             | Comprobar la demo actual con el servidor de desarrollo.       |
| 1. HTML, CSS y navegador         | Explicada en teoría   | Relacionar `index.html`, `index.css`, Tailwind y el DOM.     |
| 2. TypeScript, JSX y componentes | Explicada en teoría   | Practicar la división de `App.tsx`.                           |
| 3. Estado y eventos              | Explicada en teoría   | Practicar Props, `useState`, eventos y condiciones.           |
| 4. Calidad y herramientas        | Explicada en teoría   | Ejecutar los scripts después de un cambio pequeño.            |
| 5. Design system y layout shell  | FE-01 completada      | Bloque 2: AUTH-F-01/02/03 y después FE-02/FE-03.              |
| 6. Arquitectura                  | Explicada en teoría   | Bloque 2: AUTH-F-01/02/03 y después FE-02/FE-03.              |
| 7. HTTP y autenticación          | Pendiente de práctica | Explicar `fetch` y consultar `/api/health`.                   |
| 8. WebSockets y lobby            | Pendiente             | Conectar según RT-F-01 y sus dependencias.                    |
| 9. Tablero y partida             | Pendiente             | Bloque 3: GAME-F-01 con Pixi.js.                              |
| 10. Tests y producción           | Pendiente             | Probar la aplicación final y su contenedor.                   |

## Vocabulario Básico

### Navegador

Es el programa que ejecuta el frontend y muestra la aplicación al usuario. Ejemplos: Chrome, Firefox o Edge.

El navegador interpreta principalmente:

- HTML.
- CSS.
- JavaScript.

El navegador no ejecuta directamente nuestros archivos TypeScript originales. Vite transforma el proyecto antes de entregárselo.

### Frontend

Es la parte de la aplicación que ve y utiliza el usuario:

- Pantallas.
- Botones.
- Formularios.
- Tablero del juego.
- Chat.
- Animaciones.

En este proyecto está principalmente dentro de `frontend/`.

### Node.js

Node.js es un entorno que permite ejecutar JavaScript fuera del navegador. En el frontend se utiliza para ejecutar herramientas como Vite, TypeScript y ESLint.

Node.js no es React y no es el código que dibuja directamente la interfaz en el navegador.

### pnpm

pnpm es el gestor de paquetes del proyecto. Lee `package.json`, instala bibliotecas y mantiene `pnpm-lock.yaml`.

```text
pnpm → instala y administra paquetes
```

### TypeScript

TypeScript es el lenguaje utilizado para escribir el frontend. Es JavaScript con tipos y se transforma a JavaScript para el navegador.

```ts
const score: number = 0;
const playerName: string = "Player One";
```

Los tipos ayudan a detectar errores antes de ejecutar la aplicación.

### React

React es la biblioteca que utilizamos para construir la interfaz mediante componentes.

```text
App
├── Header
├── Lobby
├── Chat
└── GameBoard
```

React se ocupa de componentes, propiedades, estado, eventos y actualización de la pantalla.

### DOM

El DOM es la representación que el navegador crea de un documento HTML. React utiliza el DOM para mostrar y actualizar la interfaz.

En `index.html` existe el elemento:

```html
<div id="root"></div>
```

React utiliza ese elemento como punto de montaje de toda la aplicación.

### SPA

SPA significa **aplicación de una sola página**.

El navegador carga principalmente un `index.html` y React cambia el contenido sin recargar toda la página.

```text
El navegador carga index.html
            ↓
React cambia los componentes visibles
            ↓
La página no se recarga completamente
```

Esto no significa que solo exista una pantalla. Podemos tener login, perfil, lobby y juego; React cambia la vista dentro de la misma aplicación.

### HMR

HMR significa **recarga rápida de módulos**. Durante el desarrollo, Vite detecta cambios y actualiza la interfaz sin reiniciar manualmente toda la aplicación.

### Build

El build es el proceso de preparar el frontend para producción:

```text
TypeScript + JSX + CSS + assets
            ↓
          Vite
            ↓
      carpeta dist/
```

La carpeta `dist/` contiene los archivos que Nginx servirá al navegador.

## Flujo De Arranque Detallado

### `index.html`

Es el documento HTML inicial. Contiene:

- La etiqueta `html`.
- Metadatos.
- El título de la pestaña.
- El favicon.
- El elemento `#root`.
- La referencia a `src/main.tsx`.

El navegador comienza por este archivo.

### `src/main.tsx`

Es el punto de entrada de React.

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css";
import App from "./App.tsx";
```

Cada importación tiene una función:

- `StrictMode`: ayuda a detectar problemas durante el desarrollo.
- `createRoot`: conecta React con el DOM.
- `index.css`: carga los estilos globales.
- `App`: importa el componente principal.

Después se monta React:

```tsx
createRoot(document.getElementById("root")!).render(
	<StrictMode>
		<App />
	</StrictMode>,
);
```

El proceso es:

```text
Busca #root
  ↓
Crea una raíz React
  ↓
Renderiza App
  ↓
La interfaz aparece en el navegador
```

El signo `!` indica a TypeScript que confiamos en que `#root` existe en `index.html`.

### `src/App.tsx` Template

La demo actual contiene varios elementos de la plantilla de Vite:

- Importa `hero.png`.
- Importa los logos de React y Vite.
- Importa `App.css`.
- Muestra enlaces de documentación y redes de Vite.
- Tiene un contador de ejemplo.

Su estado actual se crea con:

```tsx
const [count, setCount] = useState(0);
```

El botón utiliza:

```tsx
onClick={() => setCount((count) => count + 1)}
```

El flujo del botón es:

```text
El usuario pulsa
      ↓
Se ejecuta onClick
      ↓
setCount cambia el estado
      ↓
React vuelve a renderizar App
      ↓
Se muestra el nuevo contador
```

Esta demo sirve para aprender React, pero no es todavía la arquitectura del juego.

### Flujo Completo

```text
index.html
    ↓
src/main.tsx
    ↓
src/App.tsx
    ↓
JSX, props, estado y eventos
    ↓
React DOM
    ↓
DOM del navegador
    ↓
Interfaz visible
```

## CSS Y Assets

### `index.css`

Contiene estilos globales, por ejemplo:

- Variables de color.
- Tipografía general.
- Márgenes globales.
- Estilos de `body`.
- Estilos de `#root`.

### `App.css` Template

Contiene estilos específicos de la demo actual de `App.tsx`, como `.hero`, `.counter`, `#center` y `#next-steps`.

Cuando dividamos la aplicación en componentes, podremos decidir si cada componente usa una hoja de estilos propia o una solución común.

### `src/assets` Template

Los archivos importados desde `src/assets` pasan por Vite:

```tsx
import logo from "./assets/react.svg";
```

Vite procesa el archivo y genera una ruta final con control de caché.

### `public` Template

Los archivos de `public` se sirven directamente desde la raíz web:

```text
public/favicon.svg → /favicon.svg
public/icons.svg   → /icons.svg
```

No se importan normalmente desde TypeScript. Se referencian mediante rutas públicas.

No se puede borrar un asset mientras exista una importación o referencia hacia él.

## Docker Y Nginx

### Dockerfile

El `Dockerfile` tiene dos etapas:

```text
Etapa 1: Node.js + pnpm + Vite → construye dist/
Etapa 2: Nginx                 → sirve dist/
```

Durante la construcción:

1. Usa Node.js.
2. Instala pnpm.
3. Instala dependencias con `pnpm install --frozen-lockfile`.
4. Copia el código.
5. Ejecuta `pnpm run build`.
6. Copia `dist` a la imagen de Nginx.

### Nginx

Nginx sirve los archivos estáticos de `dist`.

La regla:

```nginx
try_files $uri $uri/ /index.html;
```

permite que una ruta de una SPA siga funcionando al refrescar el navegador. Si el archivo solicitado no existe, Nginx devuelve `index.html` y React decide qué mostrar.

## Proxy Del Desarrollo

En `vite.config.ts`:

```ts
proxy: {
  '/api': 'http://backend:3000',
  '/socket.io': { target: 'http://backend:3000', ws: true },
}
```

Esto permite que el frontend de desarrollo llame a:

```text
/api/health
/socket.io
```

sin escribir directamente la dirección interna del backend en cada llamada.

El proxy de `/api` es HTTP. El proxy de `/socket.io` también permite WebSockets mediante `ws: true`.

## Conceptos Fundamentales De React

### Componente

Un componente React es una función que devuelve una interfaz mediante JSX.

```tsx
function Greeting() {
	return <h1>Hello</h1>;
}
```

La aplicación futura se dividirá progresivamente en componentes:

```text
App
├── Header
├── Sidebar
├── Lobby
├── PlayerCard
├── Chat
└── GameBoard
```

## JSX En Profundidad

### Qué Es JSX

JSX significa **JavaScript XML**. Es una sintaxis que permite escribir una estructura parecida a HTML dentro de JavaScript o TypeScript.

No es exactamente HTML y el navegador no ejecuta JSX directamente. Vite, mediante el plugin de React, transforma JSX en llamadas que React puede interpretar.

```tsx
function Welcome() {
	return <h1>Welcome to the arena</h1>;
}
```

Conceptualmente, React transforma esa escritura en una descripción de un elemento:

```text
Crear un elemento h1
Con el texto "Welcome to the arena"
Y mostrarlo dentro del árbol React
```

La ventaja es que la estructura visual y la lógica relacionada quedan cerca, pero eso no significa que debamos meter toda la lógica de la aplicación dentro del JSX.

### JSX Frente A HTML

| HTML                          | JSX                                               |
| ----------------------------- | ------------------------------------------------- |
| `class`                       | `className`                                       |
| `for`                         | `htmlFor`                                         |
| Atributos con texto           | Expresiones entre llaves                          |
| JavaScript separado           | Puede combinarse con la estructura del componente |
| Etiquetas no siempre cerradas | Las etiquetas deben cerrarse                      |

Ejemplo:

```tsx
const playerName = "Player One";
const score = 1200;

return (
	<article className="player-card">
		<h2>{playerName}</h2>
		<strong>{score}</strong>
	</article>
);
```

Las llaves `{}` significan: “salir de la escritura JSX y evaluar una expresión JavaScript o TypeScript”.

### Qué Puede Haber Dentro De JSX

Podemos utilizar:

- Variables.
- Propiedades.
- Expresiones matemáticas.
- Llamadas a funciones preparadas para mostrar datos.
- Operadores condicionales.
- Listas transformadas con `map`.

```tsx
const bombCount = 2;
const canPlaceBomb = bombCount > 0;

return (
	<section>
		<p>Bombs: {bombCount}</p>
		<p>Power: {canPlaceBomb ? "Ready" : "Empty"}</p>
	</section>
);
```

No se deben ejecutar efectos secundarios directamente dentro del JSX, como guardar en la base de datos, enviar eventos o modificar arrays. El JSX debe describir qué se muestra.

### JSX En El Tablero De Bomberman

Un tablero sencillo podría representar las casillas como una lista:

```tsx
type Tile = "floor" | "wall" | "crate" | "bomb";

function TileView({ tile }: { tile: Tile }) {
	return <div className={`tile tile-${tile}`} aria-label={tile} />;
}
```

El componente no decide toda la partida. Recibe una casilla y la representa.

```text
Motor del juego → produce el estado
Componente      → representa el estado
CSS             → define la apariencia
```

### JSX No Es Un Motor De Juego

JSX sirve para describir la interfaz, pero no calcula por sí solo:

- Colisiones.
- Explosiones.
- Movimiento válido.
- Sincronización de jugadores.
- Tiempo de las bombas.

Esas reglas pertenecerán al motor del juego o a servicios específicos. JSX recibirá el resultado y lo mostrará.

### JSX Y TypeScript

Los archivos que combinan TypeScript y JSX terminan en `.tsx`:

```text
.ts  → TypeScript sin JSX
.tsx → TypeScript con JSX
```

Por eso `App.tsx` puede tener tipos y componentes en el mismo archivo.

### Por Qué No Escribimos HTML Directamente

HTML estático funciona bien para una página que casi no cambia. Bomberman cambia constantemente:

```text
Posición del jugador
Estado de las bombas
Explosiones
Vidas
Puntuación
Jugadores conectados
```

Con JSX y React describimos la interfaz a partir del estado actual. Cuando el estado cambia, React actualiza las partes necesarias.

## Recordatorio De Sintaxis React, TypeScript Y JSX

Esta tabla servirá como referencia rápida durante las explicaciones y las prácticas.

| Sintaxis    | Qué significa                                | Ejemplo en Bomberman                    |
| ----------- | -------------------------------------------- | --------------------------------------- |
| `const`     | Variable que no se reasigna.                 | `const tileSize = 32`                   |
| `let`       | Variable que puede reasignarse.              | `let elapsedTime = 0`                   |
| `type`      | Define la forma de un dato.                  | `type Player = { id: number }`          |
| `interface` | Otra forma de definir la forma de un objeto. | `interface Bomb { x: number }`          |
| `string`    | Texto.                                       | `username: string`                      |
| `number`    | Número.                                      | `score: number`                         |
| `boolean`   | Verdadero o falso.                           | `isAlive: boolean`                      |
| `[]`        | Array o lista.                               | `players: Player[]`                     |
| ```         | ```                                          | Unión de valores posibles.              |
| `?`         | Propiedad opcional.                          | `avatarUrl?: string`                    |
| `=>`        | Función flecha.                              | `() => setOpen(true)`                   |
| `...`       | Copiar o combinar valores.                   | `{ ...player, score: 10 }`              |
| `{}` en JSX | Evaluar JavaScript dentro de JSX.            | `<span>{score}</span>`                  |
| `className` | Clase CSS de un elemento JSX.                | `<div className="tile" />`              |
| `onClick`   | Evento de pulsación.                         | `<button onClick={placeBomb}>`          |
| `map`       | Transformar una lista en elementos JSX.      | `players.map((player) => ...)`          |
| `filter`    | Crear una lista sin ciertos elementos.       | `players.filter((p) => p.isAlive)`      |
| `useState`  | Guardar estado que cambia.                   | `const [bombs, setBombs] = useState(1)` |

### Ejemplo Comentado De Sintaxis

```tsx
import { useState } from "react";

// `type` describe la forma de un jugador.
type Player = {
	id: number;
	username: string;
	score: number;
	isAlive: boolean;
};

// `type` también puede limitar los valores posibles.
type MatchStatus = "waiting" | "playing" | "finished";

type ScoreboardProps = {
	players: Player[];
	status?: MatchStatus; // `?` significa que la prop es opcional.
};

function Scoreboard({ players, status = "waiting" }: ScoreboardProps) {
	// `useState` devuelve el valor y una función para cambiarlo.
	const [showEliminated, setShowEliminated] = useState(false);

	// `filter` crea otra lista; no modifica `players`.
	const visiblePlayers = showEliminated
		? players
		: players.filter((player) => player.isAlive);

	return (
		<section className="scoreboard">
			<h2>Match: {status}</h2>

			<button onClick={() => setShowEliminated((current) => !current)}>
				{showEliminated ? "Hide eliminated" : "Show eliminated"}
			</button>

			<ul>
				{visiblePlayers.map((player) => (
					// `key` identifica cada elemento repetido.
					<li
						className={player.isAlive ? "alive" : "eliminated"}
						key={player.id}
					>
						<span>{player.username}</span>
						<strong>{player.score}</strong>
					</li>
				))}
			</ul>
		</section>
	);
}
```

Este ejemplo reúne la sintaxis que usaremos con frecuencia:

```text
TypeScript → tipos Player y MatchStatus
React      → useState y componente Scoreboard
JSX        → section, button, ul, li y expresiones {}
CSS        → clases scoreboard, alive y eliminated
Estado     → showEliminated
Props      → players y status
Lista      → map y key
```

## Props Y Componentes En Profundidad

### Props

Las props son datos que un componente padre entrega a un componente hijo. Son de solo lectura para el hijo.

```tsx
type PlayerCardProps = {
	name: string;
	score: number;
};

function PlayerCard({ name, score }: PlayerCardProps) {
	return (
		<article>
			<h2>{name}</h2>
			<strong>{score}</strong>
		</article>
	);
}
```

Uso desde el padre:

```tsx
<PlayerCard name="Player One" score={1200} />
```

El flujo normal es:

```text
Componente padre
      ↓ props
Componente hijo
```

### Qué Puede Ser Una Prop

Una prop puede ser:

- Texto.
- Número.
- Booleano.
- Array.
- Objeto.
- Otro componente JSX.
- Una función para avisar al padre.

```tsx
type PlayerInteractionProps = {
	username: string;
	score: number;
	isAlive: boolean;
	onSelect: (playerId: number) => void;
};
```

`onSelect` es una función que recibe un `number` y no devuelve ningún valor útil. El hijo puede llamarla cuando el usuario pulse sobre el jugador.

### Props No Se Modifican En El Hijo

Esto es incorrecto:

```tsx
type Player = {
	id: number;
	username: string;
	score: number;
};

function PlayerCard({ player }: { player: Player }) {
	player.score = 9999;
	return <p>{player.score}</p>;
}
```

El hijo debe avisar al padre:

```tsx
type PlayerScoreCardProps = {
	player: Player;
	onScoreChange: (playerId: number, score: number) => void;
};

function PlayerScoreCard({ player, onScoreChange }: PlayerScoreCardProps) {
	return (
		<button onClick={() => onScoreChange(player.id, player.score + 100)}>
			{player.username}: {player.score}
		</button>
	);
}
```

En Bomberman, un componente visual no debería cambiar directamente el score definitivo. El servidor calcula el resultado y el frontend recibe el nuevo estado.

### Props De Bomberman

```tsx
type BombermanPlayerProps = {
	username: string;
	position: { x: number; y: number };
	color: string;
	bombsAvailable: number;
	isAlive: boolean;
};

function BombermanPlayer({
	username,
	position,
	color,
	bombsAvailable,
	isAlive,
}: BombermanPlayerProps) {
	return (
		<div
			className={isAlive ? "player" : "player player--eliminated"}
			style={{ left: position.x * 32, top: position.y * 32, color }}
		>
			<span>{username}</span>
			<small>Bombs: {bombsAvailable}</small>
		</div>
	);
}
```

Este componente no sabe:

- Cómo se mueve el jugador.
- Si una casilla está ocupada.
- Si una bomba puede colocarse.
- Quién ganó la partida.

Solo recibe el resultado y lo representa.

## Estado En React En Profundidad

El estado guarda información que puede cambiar dentro de un componente.

```tsx
const [count, setCount] = useState(0);
```

- `count`: valor actual.
- `setCount`: función para cambiarlo.
- `0`: valor inicial.

Cuando se ejecuta `setCount`, React vuelve a renderizar el componente para mostrar el nuevo valor.

### Qué Debe Ser Estado

Una información merece Estado si:

1. Puede cambiar durante la vida del componente.
2. Ese cambio debe actualizar la interfaz.
3. No se puede calcular siempre a partir de Props u otros datos.

Ejemplos de Estado local:

```text
Modal abierto/cerrado
Texto escrito en un input
Pestaña seleccionada
Estado de carga de una petición
Mensaje de error
```

### Qué No Debe Ser Estado

No guardaremos como Estado algo que se pueda calcular:

```tsx
const [players, setPlayers] = useState<Player[]>([]);
const alivePlayers = players.filter((player) => player.isAlive);
```

`alivePlayers` no necesita su propio `useState`, porque siempre se obtiene desde `players`.

### Estado De Una Partida

Un modelo simplificado podría ser:

```tsx
type GamePlayer = {
	id: number;
	username: string;
	score: number;
	isAlive: boolean;
};

type Bomb = {
	id: number;
	position: { x: number; y: number };
	remainingSeconds: number;
};

type GameState = {
	status: "waiting" | "playing" | "finished";
	remainingSeconds: number;
	players: GamePlayer[];
	bombs: Bomb[];
};
```

En una primera práctica podría vivir en un componente:

```tsx
const [gameState, setGameState] = useState<GameState>(initialGameState);
```

Más adelante llegará por WebSocket. El componente seguirá utilizándolo de forma parecida, pero el origen de los cambios será el servidor.

### Actualizar Estado A Partir Del Valor Anterior

Cuando el nuevo valor depende del anterior, usaremos la función actualizadora:

```tsx
setBombs((currentBombs) => currentBombs - 1);
```

Es más seguro que:

```tsx
setBombs(bombs - 1);
```

especialmente cuando pueden ocurrir varios eventos seguidos.

### Actualizar Objetos Sin Mutarlos

```tsx
setGameState((current) => ({
	...current,
	remainingSeconds: current.remainingSeconds - 1,
}));
```

`...current` copia las propiedades anteriores y cambia solo `remainingSeconds`.

### Actualizar Un Jugador Dentro De Un Array

```tsx
setGameState((current) => ({
	...current,
	players: current.players.map((player) =>
		player.id === playerId ? { ...player, isAlive: false } : player,
	),
}));
```

Este patrón será útil cuando una explosión elimine a un jugador.

### Props Frente A Estado

| Concepto             | Props                            | Estado                                      |
| -------------------- | -------------------------------- | ------------------------------------------- |
| Quién lo proporciona | Componente padre                 | El propio componente o un gestor compartido |
| Quién lo modifica    | El padre cambia el valor enviado | El componente usa una función setter        |
| Uso principal        | Pasar información                | Guardar cambios de la interfaz              |
| Ejemplo              | Nombre y avatar del jugador      | Puntuación y posición actual                |

Inicialmente se usará `useState` para el estado local. Zustand se añadirá cuando varios componentes necesiten compartir el mismo estado.

## Referencia Desde C Y C++

Las comparaciones con C y C++ ayudan a orientarse, pero no son equivalencias exactas. TypeScript y React utilizan otro modelo de ejecución y otro sistema de memoria.

| TypeScript/React        | Idea aproximada en C/C++                                                       | Diferencia importante                                                                                                                |
| ----------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `type Player = { ... }` | `struct Player`                                                                | El `type` de TypeScript desaparece al compilar; sirve para comprobar el código, no para crear una estructura en tiempo de ejecución. |
| `interface Player`      | Una interfaz o contrato de C++                                                 | TypeScript comprueba la forma durante el desarrollo, pero no conserva la interfaz en JavaScript.                                     |
| `function PlayerCard()` | Una función que devuelve un valor                                              | Devuelve una descripción de interfaz, no imprime directamente en pantalla.                                                           |
| Props                   | Parámetros de una función, a menudo recibidos por valor o referencia constante | El hijo no debe modificar las Props; el padre decide el dato.                                                                        |
| `useState`              | Una variable cuyo cambio debe notificar al sistema                             | No se modifica directamente: se usa su setter para que React vuelva a renderizar.                                                    |
| `map`                   | Un bucle que construye otra colección                                          | Devuelve un nuevo array y es muy útil para generar elementos JSX.                                                                    |
| `filter`                | Construir una colección con elementos que cumplen una condición                | No muta el array original.                                                                                                           |
| `...player`             | Copiar campos de una estructura                                                | Es una copia superficial; los objetos anidados requieren más cuidado.                                                                |
| callback `onClick`      | Puntero a función o callback                                                   | React invoca la función cuando ocurre el evento.                                                                                     |
| `async/await`           | Esperar una operación de entrada/salida                                        | Trabaja con Promises y no bloquea el hilo como una espera bloqueante tradicional.                                                    |
| componente React        | Clase o módulo visual                                                          | React vuelve a ejecutar componentes cuando cambian sus datos y actualiza el DOM.                                                     |

### Ejemplo Comparativo De Estado

En C++ podríamos imaginar:

```cpp
int bombs = 2;
bombs = bombs - 1;
```

En React no basta con cambiar una variable local:

```tsx
let bombs = 2;
bombs = bombs - 1; // Cambia la variable, pero no actualiza la pantalla.
```

Usamos Estado:

```tsx
const [bombs, setBombs] = useState(2);
setBombs((currentBombs) => currentBombs - 1);
```

El setter cambia el valor y comunica a React que debe volver a renderizar el componente.

### Ejemplo Comparativo De Un Array

En C++ podemos modificar un `std::vector` directamente. En React preferimos crear un nuevo array:

```tsx
setPlayers((currentPlayers) => [...currentPlayers, newPlayer]);
```

La copia permite que React detecte claramente que el valor cambió. Es una regla práctica importante para el Estado de React.

### Qué Nos Aporta Esta Comparación

```text
TypeScript → tipos y estructuras conocidas, con comprobación en compilación
React      → funciones que describen la interfaz
Props      → datos de entrada de una función
Estado     → datos que además provocan una actualización visual
Eventos    → callbacks ejecutados por el navegador
```

La diferencia esencial es que React no es un programa que dibuja cada píxel manualmente. Describimos el resultado deseado y React reconcilia esa descripción con el DOM.

### Eventos

Los eventos permiten reaccionar a las acciones del usuario:

```tsx
<button onClick={() => setCount((count) => count + 1)}>Aumentar</button>
```

El flujo es:

```text
Usuario pulsa
      ↓
Se ejecuta el evento
      ↓
Cambia el estado
      ↓
React vuelve a renderizar
```

### Flujo De Arranque Actual

```text
index.html
    ↓
src/main.tsx
    ↓
src/App.tsx
    ↓
JSX y estado React
    ↓
React DOM
    ↓
Pantalla del navegador
```

`index.html` contiene `#root`. `main.tsx` busca ese elemento y monta `App` dentro de él. `App.tsx` devuelve la interfaz visible.

## Reglas Prácticas De Componentes

### Un Componente, Una Responsabilidad

Un componente debe tener una responsabilidad comprensible.

No conviene que `App.tsx` contenga a la vez:

- La navegación.
- El formulario de login.
- El chat.
- El tablero.
- Las llamadas HTTP.
- La conexión WebSocket.

Una separación inicial podría ser:

```text
App
├── AppLayout
├── Header
├── Navigation
├── LobbyView
├── PlayerCard
├── ChatPanel
└── GameBoard
```

Esto no significa crear muchos archivos desde el primer día. Primero se entiende el código en `App.tsx`; después se extraen componentes cuando una parte tenga una responsabilidad clara.

### Nombres De Componentes

Los componentes React empiezan con mayúscula:

```tsx
function PlayerCard() {
	return <article>Player One</article>;
}
```

Los elementos HTML empiezan con minúscula:

```tsx
<article>Player One</article>
```

React utiliza esta diferencia para saber si algo es un elemento HTML o un componente propio.

### Un Solo Padre JSX

Un componente debe devolver una raíz. Podemos usar un elemento real:

```tsx
return (
	<main>
		<h1>Lobby</h1>
		<p>Waiting for players</p>
	</main>
);
```

O un fragmento cuando no queremos añadir un elemento HTML:

```tsx
return (
	<>
		<h1>Lobby</h1>
		<p>Waiting for players</p>
	</>
);
```

### Listas Y `key`

Cuando una lista se genera con `map`, cada elemento necesita una `key` estable:

```tsx
const players = [
	{ id: 1, name: "Player One" },
	{ id: 2, name: "Player Two" },
];

function PlayerList() {
	return (
		<ul>
			{players.map((player) => (
				<li key={player.id}>{player.name}</li>
			))}
		</ul>
	);
}
```

La `key` permite a React distinguir qué elemento se ha añadido, eliminado o cambiado. No debe usarse el índice del array si la lista puede reordenarse.

### Renderizado Condicional

React puede mostrar una parte diferente según el estado:

```tsx
function LobbyStatus({ connected }: { connected: boolean }) {
	return connected ? <p>Connected</p> : <p>Connecting...</p>;
}
```

También se puede usar `&&` cuando solo existe una alternativa:

```tsx
{
	errorMessage && <p role="alert">{errorMessage}</p>;
}
```

### Cómo Funciona `&&`

`&&` significa “y”. En JavaScript, una expresión como:

```ts
condition && result;
```

se evalúa así:

```text
Si condition es verdadera → devuelve result
Si condition es falsa      → no muestra result
```

En JSX se utiliza para mostrar algo solo cuando se cumple una condición:

```tsx
{
	isConnected && <span>Connected</span>;
}
```

Equivale conceptualmente a:

```tsx
{
	isConnected ? <span>Connected</span> : null;
}
```

El operador `&&` es adecuado cuando solo queremos mostrar una alternativa. Si necesitamos mostrar una cosa u otra, suele ser más claro utilizar el operador ternario:

```tsx
{
	isConnected ? <span>Connected</span> : <span>Offline</span>;
}
```

Ejemplos de Bomberman:

```tsx
{
	isSpectator && <p>You are watching this match</p>;
}
{
	hasShield && <span className="power-up">Shield</span>;
}
{
	isGameOver && <button>Return to lobby</button>;
}
```

### Cuidado Con `0` Y `&&`

En JavaScript, `0` es falso, pero React puede terminar mostrando el propio `0` si se utiliza directamente:

```tsx
{
	players.length && <p>Players connected</p>;
}
```

Si `players.length` vale `0`, puede aparecer un `0` inesperado. Es más seguro comprobarlo explícitamente:

```tsx
{
	players.length > 0 && <p>Players connected</p>;
}
```

Para el juego necesitaremos condiciones como:

```text
Usuario no autenticado → Login
Usuario autenticado     → Lobby
Partida iniciada        → GameBoard
Conexión perdida        → Mensaje de reconexión
```

## Por Qué Crear Un Componente Para Algo Pequeño

No debemos crear una función o un componente para cada simple cambio de estilo.

Si solo cambia una clase CSS, lo normal es escribirlo directamente:

```tsx
<div className={isDanger ? "tile danger" : "tile"} />
```

También podemos calcular la clase antes del `return`:

```tsx
const tileClassName = isDanger ? "tile danger" : "tile";

return <div className={tileClassName} />;
```

### Cuándo No Crear Un Componente

No hace falta crear `DangerStyle()` si únicamente estamos cambiando una clase una vez. Eso añadiría un nombre y otro nivel de navegación sin aportar una responsabilidad nueva.

### Cuándo Sí Crear Un Componente

Un componente sí merece la pena cuando la parte visual:

- Se repite.
- Tiene Props propias.
- Tiene estado propio.
- Tiene eventos propios.
- Tiene reglas de accesibilidad.
- Tiene una estructura suficientemente compleja.
- Necesita sus propios tests.

Por ejemplo, un `PlayerToken` se repetirá para cada jugador y puede encapsular nombre, color, posición, estado vivo o eliminado, animación y selección:

```tsx
type PlayerTokenProps = {
	name: string;
	color: string;
	isAlive: boolean;
};

function PlayerToken({ name, color, isAlive }: PlayerTokenProps) {
	const className = isAlive ? "player-token" : "player-token eliminated";

	return (
		<button className={className} style={{ backgroundColor: color }}>
			{name}
		</button>
	);
}
```

Aquí el componente está justificado porque representa una unidad reutilizable del juego. El cambio de clase forma parte de su comportamiento, pero no es la única razón para crearlo.

### CSS Frente A Estilo Inline

Para estilos fijos, responsive, animaciones y pseudoestados como `:hover`, preferiremos clases CSS:

```tsx
<button className="bomb-button">Bomb</button>
```

El estilo inline puede ser útil para un valor dinámico que viene del estado, como la posición o el color de un jugador:

```tsx
<div style={{ left: `${player.x * tileSize}px` }} />
```

La regla práctica será:

```text
CSS       → apariencia y comportamiento visual general
Estado    → valores que cambian durante la partida
Componente → unidad visual con responsabilidad propia
```

### Eventos Y Funciones

El componente puede recibir una función como prop:

```tsx
type JoinButtonProps = {
	onJoin: () => void;
};

function JoinButton({ onJoin }: JoinButtonProps) {
	return <button onClick={onJoin}>Join match</button>;
}
```

El hijo no necesita saber cómo se une el usuario. Solo avisa al padre mediante `onJoin`.

```text
Padre define qué hacer
        ↓ onJoin
Hijo notifica que ocurrió la acción
```

### No Mutar El Estado

No debemos modificar directamente el valor del estado:

```tsx
// Incorrecto
players.push(newPlayer);
```

Debemos crear un nuevo array:

```tsx
setPlayers((players) => [...players, newPlayer]);
```

Para eliminar:

```tsx
setPlayers((players) => players.filter((player) => player.id !== playerId));
```

React detecta mejor los cambios cuando recibe un nuevo objeto o array.

### Estado Derivado

No debemos guardar en estado un valor que se puede calcular desde otro estado.

```tsx
const [players, setPlayers] = useState<Player[]>([]);
const playerCount = players.length;
```

No hace falta:

```tsx
const [playerCount, setPlayerCount] = useState(0);
```

Guardar ambas cosas podría producir inconsistencias.

## Formularios Controlados

En React, un input controlado tiene su valor en el estado:

```tsx
function LoginForm() {
	const [email, setEmail] = useState("");

	return (
		<input
			type="email"
			value={email}
			onChange={(event) => setEmail(event.target.value)}
		/>
	);
}
```

El flujo es:

```text
Usuario escribe
      ↓
onChange recibe el evento
      ↓
setEmail actualiza el estado
      ↓
value muestra el estado actual
```

Para formularios de login y registro también necesitaremos:

- Estado de cada campo.
- Errores de validación.
- Estado de envío.
- Mensaje de error del backend.
- Desactivación del botón mientras se envía.

## Estado Local Y Estado Compartido

### Estado Local

El estado local solo lo necesita un componente o una pequeña sección.

Ejemplos:

- Menú abierto o cerrado.
- Valor de un input.
- Pestaña activa.
- Modal visible.

Se implementa inicialmente con `useState`.

### Compartir Estado Mediante Props

Si dos componentes hermanos necesitan el mismo dato, el estado puede subir al padre:

```text
App
├── PlayerList
└── PlayerDetails
```

El estado se guarda en `App` y se entrega a ambos mediante props.

Esto se llama **elevar el estado**.

### Zustand

Zustand es una biblioteca externa de gestión de estado. Puede ser útil para:

- Usuario actual.
- Lobby.
- Lista de jugadores.
- Chat.
- Estado común de la partida.

No se instalará hasta que el estado compartido sea suficientemente complejo para justificarlo.

## Arquitectura Inicial Recomendada

Cuando dejemos la demo de Vite, la estructura puede evolucionar así:

```text
frontend/src/
├── main.tsx
├── App.tsx
├── app/
│   ├── AppLayout.tsx
│   └── routes.tsx
├── components/
│   ├── ui/
│   ├── layout/
│   └── players/
├── features/
│   ├── auth/
│   ├── lobby/
│   ├── chat/
│   └── game/
├── services/
│   ├── api.ts
│   └── socket.ts
├── state/
├── types/
├── assets/
└── styles/
```

### `components/`

Componentes reutilizables que no pertenecen a una única funcionalidad.

Ejemplos:

- Button.
- Modal.
- LoadingSpinner.
- Avatar.
- Panel.

### `features/`

Código agrupado por funcionalidad:

```text
features/auth/  → login y registro
features/lobby/ → salas y jugadores
features/chat/  → mensajes
features/game/  → tablero y partida
```

### `services/`

Código que comunica con sistemas externos:

- Peticiones HTTP al backend.
- Conexión Socket.IO.
- Transformación de respuestas.

Los componentes no deberían repetir directamente la configuración de `fetch` o Socket.IO.

### `types/`

Tipos compartidos del frontend:

```ts
type User = {
	id: number;
	username: string;
};
```

Los tipos no son datos reales. Solo describen la forma esperada de los datos.

## Comunicación HTTP Básica

HTTP se utiliza para operaciones que no necesitan actualización instantánea:

- Login.
- Registro.
- Perfil.
- Historial de partidas.
- Lista de amigos.

El frontend puede realizar una petición con `fetch`:

```ts
const response = await fetch("/api/health");
const data = await response.json();
```

El flujo general es:

```text
Componente o servicio frontend
          ↓ HTTP
Proxy de Vite
          ↓
Backend NestJS
          ↓
Respuesta JSON
```

### Estados De Una Petición

Una petición HTTP no tiene únicamente éxito o error. La interfaz debe contemplar:

```text
idle     → todavía no empezó
loading  → está esperando
success  → terminó correctamente
error    → terminó con error
```

Ejemplo conceptual:

```tsx
if (isLoading) return <p>Loading...</p>;
if (errorMessage) return <p role="alert">{errorMessage}</p>;
return <Profile user={user} />;
```

### HTTP Y WebSocket No Son Lo Mismo

| HTTP                              | WebSocket                                 |
| --------------------------------- | ----------------------------------------- |
| El cliente inicia una petición.   | La conexión permanece abierta.            |
| Ideal para datos puntuales.       | Ideal para eventos en tiempo real.        |
| Login, perfiles e historial.      | Movimiento, bombas y estado de partida.   |
| Respuesta y final de la petición. | Servidor y cliente pueden enviar eventos. |

El juego utilizará ambos:

```text
HTTP       → autenticar, crear o consultar una partida
WebSocket  → jugar y sincronizar el estado en tiempo real
```

## Bloques De Práctica

La teoría se dividirá en bloques grandes. Cada bloque debe terminar con una pequeña práctica y una comprobación antes de pasar al siguiente.

### Práctica 1: Dibujar Un Componente Sin Estado

Objetivo: entender que un componente recibe datos y devuelve JSX.

```tsx
type BombInfoProps = {
	remaining: number;
	blastRadius: number;
};

function BombInfo({ remaining, blastRadius }: BombInfoProps) {
	return (
		<section>
			<h2>Bombs</h2>
			<p>Available: {remaining}</p>
			<p>Blast radius: {blastRadius}</p>
		</section>
	);
}
```

Práctica mental:

```tsx
<BombInfo remaining={2} blastRadius={3} />
```

Deberíamos poder explicar:

- Qué datos llegan mediante Props.
- Qué elementos aparecen en pantalla.
- Por qué `BombInfo` no necesita `useState`.
- Qué ocurre si el padre cambia `remaining`.

**Respuesta:**

- Llegan `remaining` y `blastRadius` mediante Props.
- Aparecen un `section`, dos títulos o párrafos de información y sus valores.
- No necesita `useState` porque no modifica ni genera esos datos; solo los muestra.
- Si el padre cambia `remaining`, React vuelve a renderizar el hijo con el nuevo valor.

Aplicación a Bomberman: un componente de información no necesita conocer las reglas internas de una bomba. Solo representa los datos recibidos.

**Respuesta:** `BombInfo` recibe `remaining` y `blastRadius` mediante Props, muestra esos valores y no necesita Estado porque no los modifica. Si el padre cambia `remaining`, React vuelve a renderizar el componente con el nuevo valor.

### Práctica 2: Props De Un Jugador

Objetivo: distinguir datos visuales de lógica del juego.

```tsx
type PlayerCardProps = {
	username: string;
	score: number;
	isAlive: boolean;
};

function PlayerCard({ username, score, isAlive }: PlayerCardProps) {
	return (
		<article className={isAlive ? "player-card" : "player-card eliminated"}>
			<h2>{username}</h2>
			<p>Score: {score}</p>
			{isAlive && <span>Ready</span>}
		</article>
	);
}
```

El componente no decide si el jugador está vivo. El padre o el estado de la partida le entrega `isAlive`.

```text
Estado de partida → decide isAlive
PlayerCard        → muestra isAlive
CSS               → cambia la apariencia
```

**Respuesta:** `PlayerCard` no decide si un jugador está vivo. Recibe `isAlive`, muestra el estado correspondiente y aplica una clase CSS. La decisión debe venir del estado de la partida.

### Práctica 3: Estado De Una Bomba

Objetivo: entender que el estado cambia cuando el usuario actúa.

```tsx
function BombButton() {
	const [bombs, setBombs] = useState(2);

	function placeBomb() {
		if (bombs > 0) {
			setBombs((currentBombs) => currentBombs - 1);
		}
	}

	return (
		<button disabled={bombs === 0} onClick={placeBomb}>
			Place bomb ({bombs})
		</button>
	);
}
```

Este ejemplo sirve para practicar, pero no representa todavía la lógica real de la partida. En Bomberman el servidor será la autoridad y el cliente no podrá decidir por sí mismo si la bomba se ha colocado correctamente.

El frontend puede mostrar una respuesta optimista, pero deberá aceptar después el estado confirmado por el backend.

**Respuesta:** el ejercicio enseña a reducir un contador local y desactivar el botón al llegar a cero. En la partida real, el servidor debe confirmar la colocación porque el cliente no puede ser la autoridad.

### Práctica 4: Estado De Movimiento

Objetivo: diferenciar un evento de teclado de la posición definitiva.

```tsx
type Position = {
	x: number;
	y: number;
};

function PracticePlayer() {
	const [position, setPosition] = useState<Position>({ x: 1, y: 1 });

	function moveRight() {
		setPosition((current) => ({
			...current,
			x: current.x + 1,
		}));
	}

	return (
		<button onClick={moveRight}>
			Player at {position.x}, {position.y}
		</button>
	);
}
```

En el juego real:

```text
Tecla del usuario
      ↓
Cliente envía player:move
      ↓
Servidor comprueba colisiones
      ↓
Servidor envía nueva posición
      ↓
React o el motor 2D representa la posición
```

La posición local de esta práctica solo sirve para aprender `useState`; no debe convertirse en la autoridad de la partida multijugador.

**Respuesta:** el botón cambia una posición local, pero una posición válida en Bomberman depende de colisiones y reglas del servidor. El cliente enviará una intención de movimiento y representará la posición confirmada.

### Práctica 5: Condiciones De La Partida

Objetivo: elegir entre `&&` y el operador ternario.

Para mostrar solo un mensaje:

```tsx
{
	isConnected && <p>Connected to the arena</p>;
}
```

Para elegir entre dos mensajes:

```tsx
{
	isConnected ? <p>Connected</p> : <p>Disconnected</p>;
}
```

Para un estado de partida:

```tsx
{
	gameStatus === "waiting" && <LobbyWaiting />;
}
{
	gameStatus === "playing" && <GameBoard />;
}
{
	gameStatus === "finished" && <MatchResult />;
}
```

Si los estados son mutuamente excluyentes y más numerosos, puede resultar más claro utilizar una función o un `switch` que llenar el JSX de condiciones.

**Respuesta:** `&&` sirve para mostrar algo solo si una condición es verdadera; el ternario sirve para elegir entre dos resultados. Para muchos estados excluyentes, una función o `switch` mantiene el JSX legible.

### Práctica 6: Lista De Jugadores Y `key`

Objetivo: representar jugadores dinámicos.

```tsx
type Player = {
	id: number;
	username: string;
	score: number;
};

function PlayerList({ players }: { players: Player[] }) {
	return (
		<ul>
			{players.map((player) => (
				<li key={player.id}>
					{player.username}: {player.score}
				</li>
			))}
		</ul>
	);
}
```

La `key` es el identificador estable del jugador, no su posición actual en el array. Esto será importante cuando entren, salgan o se reordenen jugadores.

**Respuesta:** `map` convierte cada jugador en un elemento visual y `key={player.id}` permite a React identificarlo aunque cambie el orden. No debemos usar el índice del array como identidad de un jugador.

### Práctica 7: Formulario De Login

Objetivo: entender inputs controlados y estados de carga.

```tsx
function LoginForm() {
	const [username, setUsername] = useState("");
	const [isSubmitting, setIsSubmitting] = useState(false);

	function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
		event.preventDefault();
		setIsSubmitting(true);
	}

	return (
		<form onSubmit={handleSubmit}>
			<label>
				Username
				<input
					value={username}
					onChange={(event) => setUsername(event.target.value)}
				/>
			</label>
			<button disabled={isSubmitting || username.length === 0}>
				{isSubmitting ? "Signing in..." : "Sign in"}
			</button>
		</form>
	);
}
```

Todavía no llama al backend. La práctica se centra en:

- Leer el valor del input.
- Evitar el envío HTML tradicional.
- Desactivar el botón.
- Mostrar un texto distinto mientras se envía.

**Respuesta:** el input es controlado porque su valor vive en `username`; `onChange` actualiza el Estado; `preventDefault` evita la recarga tradicional; `isSubmitting` evita envíos repetidos mientras esperamos al backend.

### Práctica 8: Integración De Componentes

Objetivo: comprender la comunicación padre-hijo.

```text
MatchView
├── PlayerList  ← recibe players
├── BombInfo    ← recibe bombs y blastRadius
└── GameStatus  ← recibe gameStatus
```

El componente padre posee o recibe el estado general y entrega solo los datos necesarios a cada hijo.

No debemos pasar todo el objeto de la partida a todos los componentes si cada uno necesita solo una pequeña parte.

**Respuesta:** `MatchView` conserva o recibe el estado general y entrega a cada hijo únicamente los datos que necesita. `PlayerList` no necesita conocer el chat y `BombInfo` no necesita conocer toda la partida.

### Comprobación De Cada Práctica

Antes de implementar cada ejercicio real debemos responder:

1. ¿Qué componente es el padre?
   **Respuesta:** En el ejemplo es `MatchView`, que contiene `PlayerList`, `BombInfo` y `GameStatus`.
2. ¿Qué datos son Props?
   **Respuesta:** `players`, `bombs`, `blastRadius` y `gameStatus` son Props de los componentes que los necesitan.
3. ¿Qué datos cambian y necesitan Estado?
   **Respuesta:** La conexión, el estado de la partida, la posición confirmada, los jugadores, las bombas y los mensajes de error pueden cambiar. Solo serán Estado donde la interfaz necesite reaccionar a esos cambios.
4. ¿Quién puede modificar ese Estado?
   **Respuesta:** El componente propietario, un gestor de estado o el servicio que procesa eventos del backend. En la partida real, las reglas definitivas pertenecen al servidor.
5. ¿Qué ocurre cuando hay un error o una espera?
   **Respuesta:** Se muestra un estado visual explícito, como `loading`, `error`, `disconnected` o `waiting`, en vez de dejar la pantalla vacía.
6. ¿El componente representa la interfaz o contiene lógica de negocio?
   **Respuesta:** Un componente debería representar la interfaz y coordinar eventos. Las reglas como colisiones, explosiones y ganador deben vivir en el backend o en una lógica de juego separada.

La regla para Bomberman será:

```text
Servidor → autoridad de las reglas
Frontend → interacción y representación visual
Componente → unidad de interfaz
Servicio  → comunicación externa
Estado    → información que cambia
```

## Verificaciones

Después de cada bloque de implementación se ejecutarán:

```bash
cd frontend
pnpm run typecheck
pnpm run lint
pnpm run build
```

También comprobaremos:

- Que el servidor de desarrollo arranca con `pnpm dev`.
- Que `/api/health` atraviesa el proxy cuando el backend está levantado.
- Que Nginx puede refrescar rutas de la SPA.
- Que el cliente WebSocket conecta con `/socket.io` cuando exista el gateway.

## Límites

- No se borrarán archivos sin confirmación.
- No se rehacerán Vite, TypeScript, ESLint, Docker ni Nginx.
- No se instalarán dependencias sin explicar antes su función.
- El frontend será primero una aplicación web funcional y después incorporará el juego en tiempo real.
- `wiki/` está ignorado por Git a propósito; el equipo copiará manualmente este documento a su repositorio de wiki.
- No se implementarán varias fases de la ruta en una sola modificación de código si eso impide explicar y comprobar cada concepto.
- No se utilizarán Props, Estado, Zustand, WebSockets o un motor 2D en ejemplos prácticos antes de explicar su función.
- No se presentará una biblioteca opcional como una decisión tomada.
- No se añadirá TailwindCSS si no existe una decisión explícita de abandonar el CSS actual.
- No se añadirá un gestor de Estado global mientras el Estado local y la elevación de Estado sean suficientes.
- No se instalarán dependencias fuera del Bloque indicado por `MAIN_PLAN.md` aunque el código pudiera funcionar antes.
- No se mezclará la lógica de colisiones, bombas o victorias dentro de componentes visuales.
- El cliente no será la autoridad de una partida multijugador.
- No se confiará en coordenadas, puntuaciones o resultados enviados por el cliente sin confirmación del backend.
- No se guardarán secretos en variables `VITE_*`, porque terminan expuestos en el navegador.
- No se editará manualmente `pnpm-lock.yaml`.
- No se usarán cambios globales de dependencias para resolver un error local sin investigar primero la causa.
- No se mantendrán ejemplos duplicados con nombres de tipos incompatibles.
- Las prácticas serán pequeñas, relacionadas con Bomberman y ejecutables o verificables de forma aislada.
- Las respuestas de las prácticas permanecerán junto al ejercicio correspondiente.
- El índice se actualizará cuando se añada, quite o renombre una sección.
- Las futuras IA deberán comprobar el estado real de los archivos porque el usuario puede deshacer cambios.
- No se implementará navegación real entre vistas durante FE-01, FE-02, FEM y FE-03.
- No se añadirá un componente nuevo al design system fuera de los diez definidos sin una nueva decisión.
- No se mezclará la configuración de Tailwind con una configuración antigua incompatible con la versión instalada.
- La elección actual del motor 2D es Pixi.js.
- Zustand se instalará y utilizará para Estado compartido solo después de distinguirlo del Estado local de React.

## Decisiones De La Conversación

- El aprendizaje será en español y con explicaciones para principiantes.
- Se conservará la configuración actual; no se rehacerán Vite, TypeScript, ESLint, Docker ni Nginx.
- Primero se estudiará la teoría y después se implementará.
- No se instalarán bibliotecas nuevas antes de explicar su función.
- No se borrarán archivos sin confirmación.
- La primera prueba de una pantalla de arena fue deshecha; el frontend volvió a la demo original de Vite.
- La siguiente implementación deberá dividir `App.tsx` en componentes pequeños después de explicar Props, Estado y eventos.
- Cada acrónimo se explicará la primera vez que aparezca, indicando en el idioma original que significa cada letra.
- Las explicaciones podrán comparar TypeScript y React con C/C++ cuando ayude a entender el concepto.
- Las prácticas incluirán ejemplos relacionados con Bomberman y una respuesta inmediatamente después de cada pregunta o comprobación.
- La teoría se dividirá en bloques grandes para evitar acumular conceptos sin practicar.
- El documento es una ruta de aprendizaje, no solo una lista de tecnologías.
- La ruta debe explicar primero el navegador y la estructura de la aplicación, después React y TypeScript, y solo después la comunicación con el backend.
- React se utilizará para la interfaz y React DOM para montarla en el navegador.
- Vite se utilizará como servidor de desarrollo, proxy y herramienta de build; no se considerará un sustituto de React.
- TypeScript será el lenguaje del frontend.
- pnpm será el gestor de paquetes y el lockfile se conservará versionado cuando la wiki del proyecto lo incorpore.
- ESLint formará parte de las herramientas de calidad y se ejecutará mediante los scripts del proyecto.
- HTTP se utilizará para autenticación, perfiles, historial y consultas puntuales.
- WebSockets se utilizarán para lobby, chat en tiempo real y sincronización de la partida.
- El servidor será autoritativo para movimiento válido, colisiones, bombas, explosiones, puntuación y resultado.
- El frontend representará el Estado recibido y enviará intenciones o acciones, no resultados inventados.
- Se empezará con componentes simples y Props antes de introducir Estado compartido.
- La elección de Pixi.js queda tomada para M13; su instalación y uso se bloquean hasta el Bloque 3 y GAME-F-01.
- Cada dependencia nueva deberá justificar su problema, alternativa y coste de mantenimiento.
- Cada bloque de implementación deberá terminar con `typecheck`, `lint` y `build` cuando afecte al código.
- Las decisiones nuevas se añadirán a este documento antes de convertirse en dependencias o arquitectura.
- TailwindCSS, PostCSS y Autoprefixer se instalarán en el Bloque 1 para FE-01.
- Zustand se instalará en el Bloque 2 mediante AUTH-F-01 como gestor de Estado compartido, no como sustituto de `useState`.
- Pixi.js se instalará en el Bloque 3 mediante GAME-F-01 como biblioteca de renderizado 2D para la fase del tablero.
- El design system inicial tendrá exactamente diez componentes: `Button`, `Input`, `Card`, `Modal`, `Toast`, `Badge`, `Spinner`, `Avatar`, `Tabs` y `Table`.
- FE-03 tendrá `Navbar`, `Footer`, enlaces legales y contenedor responsive, pero no navegación real todavía.
- `MAIN_PLAN.md` es la fuente de verdad para dependencias, Bloques y criterios del tablero; este documento añade la ruta didáctica.
- Los componentes existentes se consideran suficientes como base; no se hará una expansión arbitraria del design system en esta fase.

## Instrucciones Para Futuras IA

Esta es la última sección del documento a propósito. Sirve como apéndice operativo para que otra IA pueda continuar el plan sin depender del historial completo de la conversación.

### Antes De Actuar

1. Leer el índice, el estado del documento, la ruta de aprendizaje y las decisiones.
2. Leer el bloque correspondiente a la fase actual antes de proponer una fase posterior.
3. Revisar los archivos actuales del frontend antes de editar, porque el usuario puede haber deshecho o modificado cambios.
4. Comprobar si una dependencia está realmente instalada en `frontend/package.json` antes de describirla como parte del stack.
5. Respetar la siguiente acción exacta indicada en `Estado Actual Del Documento` y en `Estado De Las Fases`.
6. No asumir que una decisión de `wiki/SET-UP.md` ya está implementada.
7. Si el usuario ha cambiado el orden o el alcance, actualizar primero este documento.

### Mientras Explica

- Explicar siempre en español.
- Explicar cada acrónimo la primera vez con su significado en inglés y español.
- No utilizar conceptos avanzados antes de su explicación.
- Seguir la ruta del documento y no saltar directamente a WebSockets, motores 2D o Estado global.
- Separar siempre objetivo, explicación, ejemplo, utilidad, limitaciones y práctica.
- Usar ejemplos relacionados con Bomberman siempre que sea posible.
- Usar comparaciones con C/C++ cuando ayuden, indicando que son aproximaciones.
- Explicar por qué una herramienta es útil para el proyecto y qué ocurriría sin ella o con una alternativa.
- Poner la respuesta inmediatamente después de cada pregunta o comprobación de una práctica.
- Evitar introducir nombres de archivos, bibliotecas o arquitecturas que todavía no correspondan a la fase actual.

### Mientras Edita

- Modificar solo los archivos solicitados por el usuario.
- No borrar archivos ni dependencias sin confirmación explícita.
- No instalar bibliotecas sin explicar antes su categoría, necesidad y alternativa.
- No modificar Docker, Nginx, Vite o TypeScript durante una práctica de React salvo que el ejercicio lo requiera.
- Actualizar el índice cuando se cree, elimine, renombre o mueva una sección.
- Mantener las secciones grandes como fases o temas y las subsecciones como objetivos, conceptos, ejemplos, prácticas o verificaciones.
- Mantener el orden físico del documento igual que el orden de la ruta de aprendizaje.
- Evitar duplicar explicaciones; ampliar la sección existente o enlazarla.
- Si una respuesta de práctica está separada de su ejercicio, moverla junto al ejercicio.
- Actualizar el Estado Actual Del Documento y las Decisiones cuando cambie el plan.
- Ejecutar una comprobación adecuada después de editar.

### Mientras Implementa

- Empezar por el cambio mínimo que permita practicar el concepto actual.
- No construir toda la arquitectura de Bomberman en una sola iteración.
- Mantener la autoridad de las reglas multijugador en el servidor.
- No guardar como Estado datos que se puedan calcular.
- No hacer que un componente visual conozca reglas de colisiones, persistencia o autenticación.
- Separar componentes, servicios, tipos y Estado cuando la responsabilidad lo justifique.
- Validar `typecheck`, `lint` y `build` después de cada bloque de código.
- No añadir una biblioteca si React o la plataforma ya resuelven el problema de forma suficiente.
- No presentar una implementación como completada sin una comprobación ejecutable.
