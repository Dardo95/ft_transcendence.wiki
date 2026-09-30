# Plan De Aprendizaje Del Frontend

## Objetivo

Aprender y construir el frontend de `ft_transcendence` paso a paso, empezando desde los conceptos básicos y manteniendo una arquitectura comprensible para principiantes.

La base actual es:

```text
React + TypeScript + Vite + pnpm
```

Conservaremos la configuración actual de Vite, TypeScript, ESLint, Docker y Nginx. Primero estudiaremos la teoría y después implementaremos cada parte con comprobaciones.

## Estado Actual

- `src/App.tsx`, `src/App.css`, `src/index.css` y `src/assets/` todavía pertenecen principalmente a la demo inicial de Vite.
- `src/main.tsx` es el punto de entrada de React.
- `vite.config.ts` tiene proxy para `/api` y `/socket.io` hacia el backend.
- Docker construye el frontend y Nginx sirve la aplicación compilada.
- El frontend actual todavía no tiene conexión real con autenticación, partidas ni WebSockets.
- El plan se mantendrá actualizado después de cada decisión o bloque de implementación.

## Cómo Se Mantiene Este Plan

Este archivo es la versión visible y persistente del plan. Se actualizará después de cada bloque de aprendizaje, decisión técnica o implementación.

El plan original de la sesión se guardó temporalmente en la memoria interna del asistente como `/memories/session/plan.md`. Esa ruta no forma parte del repositorio ni aparece normalmente en VS Code. Este archivo es la versión que debe consultar el equipo.

Crear y actualizar este documento no consume una cantidad significativa de tokens: solo se modifican las secciones que cambian y no es necesario regenerarlo entero en cada conversación.

## Inventario De Archivos

| Archivo o carpeta               | Para qué sirve                                         |                    ¿Por defecto? |                                   ¿Se puede borrar? |
| ------------------------------- | ------------------------------------------------------ | -------------------------------: | --------------------------------------------------: |
| `frontend/package.json`         | Nombre, scripts y dependencias del frontend.           |  Sí, generado/adaptado por Vite. |                  No, salvo reconstruir el proyecto. |
| `frontend/pnpm-lock.yaml`       | Guarda las versiones exactas instaladas.               |               Generado por pnpm. |                   No manualmente; debe conservarse. |
| `frontend/index.html`           | Documento HTML base y elemento `#root`.                |           Sí, plantilla de Vite. |                                No. Se puede editar. |
| `frontend/vite.config.ts`       | Configura Vite, React, puerto, proxy HTTP y WebSocket. |        Sí, adaptado al proyecto. |                            No mientras usemos Vite. |
| `frontend/tsconfig.json`        | Une las configuraciones de TypeScript.                 |                              Sí. |                                     No recomendado. |
| `frontend/tsconfig.app.json`    | TypeScript para `src`, JSX y DOM.                      |                    Sí, adaptado. |                          No; participa en el build. |
| `frontend/tsconfig.node.json`   | TypeScript para `vite.config.ts` y Node.js.            |                              Sí. |                No mientras exista `vite.config.ts`. |
| `frontend/eslint.config.js`     | Reglas de calidad, TypeScript y React Hooks.           |                    Sí, adaptado. |                                     No recomendado. |
| `frontend/src/main.tsx`         | Monta React dentro de `#root`.                         |                              Sí. |           No, salvo crear otra entrada equivalente. |
| `frontend/src/App.tsx`          | Componente raíz y demo actual.                         |                Sí, demo de Vite. |                   Sí, sustituyéndolo correctamente. |
| `frontend/src/index.css`        | Estilos globales actuales.                             |                Sí, demo de Vite. |                   Sí, si se elimina su importación. |
| `frontend/src/App.css`          | Estilos específicos de `App.tsx`.                      |                Sí, demo de Vite. |                      Sí, cuando deje de importarse. |
| `frontend/src/assets/hero.png`  | Imagen utilizada por la demo.                          |                              Sí. |                    Sí, después de quitar su import. |
| `frontend/src/assets/react.svg` | Logo de React de la demo.                              |                              Sí. |                    Sí, después de quitar su import. |
| `frontend/src/assets/vite.svg`  | Logo de Vite de la demo.                               |                              Sí. |                    Sí, después de quitar su import. |
| `frontend/public/favicon.svg`   | Favicon referenciado desde `index.html`.               |                    Sí, adaptado. |                Sí, después de quitar la referencia. |
| `frontend/public/icons.svg`     | Sprite de iconos usado por la demo.                    |                              Sí. |              Sí, después de quitar sus referencias. |
| `frontend/Dockerfile`           | Construye la SPA y la sirve con Nginx.                 | No exactamente; es del proyecto. |                          No mientras usemos Docker. |
| `frontend/nginx.conf`           | Sirve `dist` y permite rutas SPA.                      |             No; es del proyecto. |                           No mientras usemos Nginx. |
| `frontend/README.md`            | Documentación heredada de Vite.                        |                              Sí. |                   Sí, aunque conviene reemplazarlo. |
| `frontend/.gitignore`           | Archivos que Git debe ignorar.                         |                              Sí. |                                     No recomendado. |
| `frontend/.dockerignore`        | Archivos que Docker no debe copiar.                    |                        Adaptado. |                                     No recomendado. |
| `frontend/node_modules/`        | Dependencias instaladas localmente.                    |                        Generada. | Sí; se regenera con `pnpm install`. No se versiona. |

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

`wiki/SET-UP.md` también menciona TailwindCSS, Pixi.js o Phaser, y Zustand o React Context. Esas son decisiones o alternativas documentadas, pero todavía no son dependencias instaladas del frontend.

No se debe decir que una biblioteca forma parte del stack instalado hasta que aparezca en `package.json` y en `pnpm-lock.yaml`.

### Categorías

| Categoría                 | Ejemplos                      | Significado                                 |
| ------------------------- | ----------------------------- | ------------------------------------------- |
| Lenguaje                  | TypeScript                    | Sintaxis con la que escribimos el código.   |
| Entorno                   | Node.js                       | Ejecuta herramientas fuera del navegador.   |
| Gestor                    | pnpm                          | Instala y mantiene paquetes.                |
| Biblioteca principal      | React                         | Construye la interfaz mediante componentes. |
| Biblioteca auxiliar       | React DOM                     | Conecta React con el DOM del navegador.     |
| Herramienta de desarrollo | Vite                          | Sirve, transforma y compila el proyecto.    |
| Plugin                    | `@vitejs/plugin-react`        | Añade soporte de React a Vite.              |
| Plugin auxiliar           | `eslint-plugin-react-hooks`   | Añade reglas de Hooks a ESLint.             |
| Tipos                     | `@types/react`, `@types/node` | Ayudan a TypeScript durante el desarrollo.  |
| Calidad                   | ESLint                        | Detecta errores y malas prácticas.          |
| Gestión de estado         | Zustand o React Context       | Comparte datos entre componentes.           |
| Navegación                | `react-router-dom`            | Gestiona rutas de la aplicación.            |
| Motor 2D                  | Phaser o Pixi.js              | Renderiza el tablero y elementos del juego. |
| Tests                     | Vitest y Testing Library      | Comprueban lógica e interfaz.               |
| Infraestructura           | Docker y Nginx                | Construyen y sirven la aplicación.          |

Una biblioteca auxiliar no es necesariamente una biblioteca de React. Por ejemplo, `@vitejs/plugin-react` es un plugin de Vite y `eslint-plugin-react-hooks` es un plugin de ESLint.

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

No se instalarán hasta que exista una necesidad explicada.

| Biblioteca         | Categoría                       | Cuándo usarla                                                      |
| ------------------ | ------------------------------- | ------------------------------------------------------------------ |
| `socket.io-client` | Cliente WebSocket               | Cuando conectemos React con el gateway de NestJS.                  |
| `react-router-dom` | Biblioteca de navegación        | Cuando tengamos login, lobby, perfil y juego como rutas.           |
| Zustand            | Gestor de estado                | Cuando usuario, lobby, chat y partida necesiten estado compartido. |
| React Context      | Funcionalidad incluida en React | Para estado compartido sencillo, sin instalar otra biblioteca.     |
| Phaser             | Framework de juegos 2D          | Si queremos escenas, sprites, teclado y ciclo de juego integrado.  |
| Pixi.js            | Motor de renderizado 2D         | Si queremos controlar directamente el renderizado del tablero.     |
| Vitest             | Ejecutor de tests               | Para probar lógica y componentes.                                  |
| Testing Library    | Biblioteca auxiliar de tests    | Para probar la interfaz como un usuario.                           |
| i18next            | Biblioteca de traducciones      | Si implementamos el bonus de varios idiomas.                       |
| Zod                | Biblioteca de validación        | Para validar datos recibidos del backend en el cliente.            |
| Prettier           | Formateador                     | Si el equipo decide automatizar el formato.                        |

No se instalarán Phaser y Pixi.js sin decidir cuál será el motor principal. Tampoco se añadirán Zustand y React Context simultáneamente sin una razón concreta.

Las variables `VITE_*` se incorporan al código que llega al navegador. Por tanto, pueden contener URLs públicas, pero nunca contraseñas, tokens privados ni secretos.

## Orden De Aprendizaje

1. Navegador, frontend, Node.js, pnpm, Vite, React, TypeScript, DOM y SPA.
2. `index.html`, `#root` y la entrada de React.
3. `src/main.tsx` línea por línea.
4. Componentes, JSX, props, estado y eventos.
5. Diferencia entre `index.css` y `App.css`.
6. Assets en `src/assets` frente a archivos de `public`.
7. TypeScript y los dos `tsconfig`.
8. Scripts de pnpm: `dev`, `build`, `typecheck`, `lint` y `preview`.
9. Proxy `/api`, variables `VITE_*` y WebSocket `/socket.io`.
10. Arquitectura de componentes del juego.
11. Estado local, Context y gestor de estado.
12. Servicios HTTP y cliente WebSocket.
13. Sustituir la demo de Vite por una primera pantalla real.
14. Añadir autenticación, lobby, chat y partida.
15. Añadir el tablero y la comunicación en tiempo real.
16. Tests, build de producción y despliegue.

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

### JSX

JSX parece HTML, pero se escribe dentro de TypeScript y se transforma mediante Vite para que React pueda ejecutarlo.

```tsx
<h1>Transcendence</h1>
```

Las expresiones de TypeScript o JavaScript se escriben entre llaves:

```tsx
<strong>{score}</strong>
```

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

### Estado

El estado guarda información que puede cambiar dentro de un componente.

```tsx
const [count, setCount] = useState(0);
```

- `count`: valor actual.
- `setCount`: función para cambiarlo.
- `0`: valor inicial.

Cuando se ejecuta `setCount`, React vuelve a renderizar el componente para mostrar el nuevo valor.

### Props Frente A Estado

| Concepto             | Props                            | Estado                                      |
| -------------------- | -------------------------------- | ------------------------------------------- |
| Quién lo proporciona | Componente padre                 | El propio componente o un gestor compartido |
| Quién lo modifica    | El padre cambia el valor enviado | El componente usa una función setter        |
| Uso principal        | Pasar información                | Guardar cambios de la interfaz              |
| Ejemplo              | Nombre y avatar del jugador      | Puntuación y posición actual                |

Inicialmente se usará `useState` para el estado local. React Context o Zustand solo se añadirán cuando varios componentes necesiten compartir el mismo estado.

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

## Próximo Bloque: Props Y Componentes

Una prop es un dato que un componente padre entrega a un componente hijo.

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

La pantalla futura se dividirá progresivamente en componentes:

```text
App
├── Header
├── Sidebar
├── Arena
├── PlayerStats
└── Chat
```

El estado seguirá inicialmente dentro del componente que lo necesita. Solo pasará a Context o Zustand cuando varios componentes tengan que compartirlo.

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

## Decisiones De La Conversación

- El aprendizaje será en español y con explicaciones para principiantes.
- Se conservará la configuración actual; no se rehacerán Vite, TypeScript, ESLint, Docker ni Nginx.
- Primero se estudiará la teoría y después se implementará.
- No se instalarán bibliotecas nuevas antes de explicar su función.
- No se borrarán archivos sin confirmación.
- La primera prueba de una pantalla de arena fue deshecha; el frontend volvió a la demo original de Vite.
- La siguiente implementación deberá dividir `App.tsx` en componentes pequeños después de explicar Props, Estado y eventos.
