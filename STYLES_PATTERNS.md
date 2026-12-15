# 🎨 Patrones de Estilos y Layout (`layoutStyles.ts` + `index.css`)

Guía técnica y de estudio sobre las decisiones de CSS y Tailwind CSS v4 utilizadas en el frontend de `ft_bomberman`. Explica **por qué funciona cada patrón**, qué problema visual o de layout resuelve y dónde se aplica en el código real.

- **Archivos fuente:**
  - `frontend/src/index.css` — Variables CSS (RGBA), puente `@theme inline`, gradientes multicapa, resets base, `@utility` y `@keyframes`.
  - `frontend/src/components/layout/layoutStyles.ts` — Primitivas base reutilizables y objeto único `UI` agrupado por dominio.
- **Relacionado:** [[FRONTEND_STYLE]] (diseño de páginas y estética), [[GUIDE_FRONTEND]] (arquitectura React/Zustand/Pixi).

---

## 📑 Índice

1. [Arquitectura de tokens y tema (`index.css` + `layoutStyles.ts`)](#1-arquitectura-de-tokens-y-tema-indexcss--layoutstylests)
2. [Centrado y posicionamiento (esquinas, overlays, modales e inputs)](#2-centrado-y-posicionamiento-esquinas-overlays-modales-e-inputs)
3. [Layout avanzado, scroll y anti-desbordamiento](#3-layout-avanzado-scroll-y-anti-desbordamiento)
4. [Efectos visuales, gradientes y microinteracciones](#4-efectos-visuales-gradientes-y-microinteracciones)
5. [Estados interactivos, responsive y accesibilidad](#5-estados-interactivos-responsive-y-accesibilidad)
6. [Cheatsheet completa: "Quiero lograr X → Qué patrón usar"](#6-cheatsheet-completa-quiero-lograr-x--qué-patrón-usar)

---

## 1. Arquitectura de tokens y tema (`index.css` + `layoutStyles.ts`)

En lugar de repartir cadenas largas de clases Tailwind repetidas por decenas de archivos `.tsx`, todo el sistema visual sigue una arquitectura de **tres capas**:

```text
┌──────────────────────────────────────────────────────────────────────┐
│  CAPA 1: frontend/src/index.css  (:root, .dark)                      │
│  Valores crudos en RGBA, gradientes, sombras y radios                │
│  ej: --primary: rgba(249, 115, 22, 1);                               │
└─────────────────────────────────┬────────────────────────────────────┘
                                  │  @theme inline { --color-primary: var(--primary); }
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│  CAPA 2: Tailwind CSS v4 (clases semánticas generadas al vuelo)      │
│  bg-primary, text-primary, border-primary/30, ring-primary/50        │
└─────────────────────────────────┬────────────────────────────────────┘
                                  │  import { UI } from '.../layoutStyles'
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│  CAPA 3: frontend/src/components/layout/layoutStyles.ts              │
│  - Primitivas base privadas (CARD_BASE, INNER_BOX, FOCUS_RING...)    │
│  - Objeto `UI` exportado `as const` por dominio (shell, chrome, ...) │
└──────────────────────────────────────────────────────────────────────┘
```

### 1.1. ¿Por qué `@theme inline` en Tailwind v4?

En Tailwind v4 desaparece el antiguo `tailwind.config.js` para tokens de color y se sustituye por `@theme` directamente en CSS (`frontend/src/index.css`):

```css
@theme inline {
  --font-heading: 'Gabarito', sans-serif;
  --font-sans: 'Chivo Mono', monospace;
  --color-primary: var(--primary);
  --color-secondary: var(--secondary);
  --radius-xl: calc(var(--radius) * 1.4);
}
```

- **¿Por qué `inline`?** Sin `inline`, Tailwind crea una variable intermedia propia que resuelve el valor en tiempo de compilación. Con `@theme inline`, la utilidad generada apunta **directamente a `var(--primary)`** en tiempo de ejecución. Eso permite cambiar cualquier variable en `:root` o `.dark` y que todas las clases (`bg-primary`, `text-primary/80`, `border-primary/30`) reaccionen automáticamente.
- **¿Por qué opacidad con `/30` funciona con RGBA?** Tailwind v4 usa internamente `color-mix(in oklab, var(--color-primary) 30%, transparent)` cuando escribes `bg-primary/30`. Por eso basta definir `--primary: rgba(249, 115, 22, 1)` una sola vez y obtienes todas las opacidades gratis.
- **Radios proporcionales:** Todos los `--radius-*` se calculan a partir de un único `--radius: 0.625rem` con `calc(...)`. Cambiar ese único valor reescala la redondez de toda la aplicación.

### 1.2. Primitivas base vs. objeto `UI` (`layoutStyles.ts`)

En `frontend/src/components/layout/layoutStyles.ts` se aplica una regla de composición estricta:

1. **Si una combinación se reutiliza en varios tokens**, vive arriba como constante privada (`const CARD_BASE`, `const INNER_BOX`, `const FOCUS_RING`, `const KEYCAP_BASE`, `const NOTIF_ITEM_BASE`).
2. **Si es específica de un sitio**, vive directamente dentro del objeto `UI = { ... } as const`.
3. **Semántica de colores:**
   - `primary` (naranja fuego) → acciones principales, jugador local, partida normal.
   - `secondary` (cian eléctrico) → social, amigos, invitaciones, modo espectador, idioma activo.
   - `tertiary` / `muted` (acero zinc) → superficies neutras y texto secundario.
   - `destructive` / `success` / `warning` → estados semánticos.

> **Por qué defender esto en evaluación:** Un único `import { UI }` por componente evita "drift" visual (dos tarjetas con distinto borde o blur), garantiza consistencia al cambiar de tema y mantiene los `.tsx` limpios de 15 clases inline repetidas.

---

## 2. Centrado y posicionamiento (esquinas, overlays, modales e inputs)

Esta es la zona donde más trucos CSS se concentran en `layoutStyles.ts`. La regla de oro en CSS es: **un elemento `absolute` se posiciona respecto al ancestro más cercano con `position` distinto de `static` (normalmente `relative`)**.

### 2.1. Logo centrado de verdad en el Header sin bloquear los botones laterales

**Problema:** En un `<header>` con `flex justify-between`, si pones `[Menú]` a la izquierda, `[Logo]` en el centro y `[Idioma + Avatar]` a la derecha, el logo **no queda centrado en la pantalla** porque el bloque derecho es mucho más ancho que el izquierdo.

```text
Con flex justify-between normal (mal centrado):
┌──────────────────────────────────────────────────────────┐
│ [☰]            [   LOGO   ]           [ ES ▾ ] [Avatar]  │
│  ▲                  ▲                                    │
│ 40px          desplazado a la izquierda                 180px
└──────────────────────────────────────────────────────────┘

Con absolute inset-0 + pointer-events-none/auto (centrado real):
┌──────────────────────────────────────────────────────────┐
│ [☰]                 [   LOGO   ]      [ ES ▾ ] [Avatar]  │
│ ◄─────────────────────── 50% ──────────────────────────► │
│  (capa absolute inset-0 transparente a clics,            │
│   salvo el botón del logo con pointer-events-auto)       │
└──────────────────────────────────────────────────────────┘
```

**Patrón en `layoutStyles.ts`** (usado en `Header.tsx`):

```ts
headerLogoWrap:
  'flex min-w-0 flex-1 items-center justify-center sm:pointer-events-none sm:absolute sm:inset-0 sm:flex-none',
headerLogoButton:
  'inline-flex max-w-full cursor-pointer items-center rounded-md ... sm:pointer-events-auto',
```

- **En móvil (`< sm`)**: el logo fluye normal con `flex-1 justify-center` para no solaparse jamás con los botones laterales en pantallas estrechas.
- **Desde `sm:` en adelante**: pasa a `sm:absolute sm:inset-0` (ocupa el 100% del header por encima) y centra el logo exactamente en el medio geométrico.
- **El truco clave:** `sm:pointer-events-none` en el contenedor hace que los clics "atraviesen" la capa invisible y lleguen al botón del menú y al avatar; `sm:pointer-events-auto` en el botón del logo reactiva el clic solo sobre el propio logo.

El mismo patrón aparece en el header flotante de la landing (`HeaderPublic.tsx`):

```ts
headerPublicFloating:
  'pointer-events-none absolute top-0 right-0 left-0 z-20 flex w-full items-center justify-end bg-transparent px-4 py-3 [&>*]:pointer-events-auto',
```

Aquí `[&>*]:pointer-events-auto` usa un **selector arbitrario de hijos directos** para que cualquier control dentro de la barra vuelva a ser clicable sin tener que añadir la clase en cada hijo.

### 2.2. Botón en esquina inferior derecha (centrado en móvil, esquina en escritorio)

**Problema:** En una tarjeta de cabecera centrada (`ProjectPage.tsx`), queremos un botón de acción secundario que en pantallas anchas repose en la esquina inferior derecha sin descentrar el título, pero que en móvil no se monte encima del texto.

```text
Móvil (< sm):                       Escritorio (>= sm):
┌─────────────────────────┐         ┌───────────────────────────────────┐
│        [ BADGE ]        │         │             [ BADGE ]             │
│     Título centrado     │         │          Título centrado          │
│     Subtítulo largo     │         │          Subtítulo largo          │
│      [ Acción ↗ ]       │         │                       [ Acción ↗ ]│
└─────────────────────────┘         └───────────────────────────────────┘
 (flujo normal, self-center)         (padre relative + hijo sm:absolute
                                      sm:right-4 sm:bottom-4)
```

**Patrón en `layoutStyles.ts`** (usado en `ProjectPage.tsx`):

```ts
// Padre: HEADER_CARD_BASE lleva `relative`
const HEADER_CARD_BASE = `relative ${CARD_BASE} [background:var(--header-card-bg)] text-center shadow-xl`;

// Hijo:
headerCornerAction:
  'mt-3 gap-2 self-center sm:absolute sm:right-4 sm:bottom-4 sm:mt-0 ...',
```

- En móvil: flujo normal con `mt-3 self-center`.
- En `sm:`: sale del flujo con `sm:absolute sm:right-4 sm:bottom-4 sm:mt-0`, anclado a la esquina inferior derecha del padre `relative`.

### 2.3. Controles anclados a esquinas fijas (arriba-derecha / abajo-derecha)

El mismo principio `padre relative` + `hijo absolute` se repite para todos los anclajes a esquina:

| Caso | Padre | Hijo | Dónde se usa |
| --- | --- | --- | --- |
| Botón cerrar `X` en drawer | `DRAWER_PANEL` (`relative`) | `drawerCloseBtn: 'absolute top-3 right-3 ...'` | `SideDrawer.tsx` |
| Controles flotantes del banner | `lobbyBanner.cardBase` (`relative`) | `topRightControls: 'absolute top-3.5 right-5 z-30 ... sm:top-4 sm:right-7'` | `LobbyTopBanner.tsx` |
| Check de modo/mapa activo | `lobbyMode.option` (`relative`) | `activeBadge: 'absolute top-2 right-2 flex size-4 ...'` | `GameModeSelector.tsx`, `MapSelector.tsx` |
| Botón cámara sobre avatar | `avatar.uploadFrame` (`relative`) | `uploadButton: 'absolute right-0 bottom-0 ...'` | `AvatarUpload.tsx` |
| Badge de debug en canvas | `game.viewportFrame` (`relative`) | `debugBadge: 'absolute right-2 bottom-2 z-10 ...'` | `GameViewport.tsx` |

> **Nota en `LobbyTopBanner.tsx`:** Como `topRightControls` es `absolute top-3.5 right-5`, en el cuerpo abierto se añade `pt-9` (móvil) o `lg:pt-9` en `rightCol`, y en el título compacto `pr-44 lg:pr-0` (`headingCompactWrap`) para **reservar espacio** y evitar que el texto choque con los controles flotantes.

### 2.4. Centrado real de 3 zonas con `grid-cols-[1fr_auto_1fr]`

**Problema:** En el banner colapsado del lobby (`LobbyTopBanner.tsx`) hay un título a la izquierda, unos botones de preset que deben ir **exactamente en el centro** y los controles flotantes a la derecha. Con `flex justify-between`, si la izquierda es más ancha que la derecha, el centro se desplaza.

```text
grid-cols-[1fr_auto_1fr]:
┌────────────────────┬────────────────────┬────────────────────┐
│        1fr         │        auto        │        1fr         │
│ [Hola, Chef...]    │  [Clásico|Rápido]  │     (espacio)      │
│ justify-self-start │ justify-self-center│  (topRightControls)│
└────────────────────┴────────────────────┴────────────────────┘
```

**Patrón en `layoutStyles.ts`** (usado en `LobbyTopBanner.tsx`):

```ts
collapsedBody:
  'relative z-10 grid grid-cols-1 items-center gap-y-2.5 lg:grid-cols-[1fr_auto_1fr] lg:gap-x-3',
headingCompactWrap:
  'flex h-7 min-w-0 items-center justify-self-start pr-44 lg:pr-0',
collapsedPresets: 'justify-self-center',
```

- Al dar `1fr` a la primera y tercera columna y `auto` a la del medio, ambas columnas laterales miden **exactamente lo mismo**, forzando que la columna central quede clavada en el centro horizontal sin usar `position: absolute`.

### 2.5. Centrado absoluto de modales e iconos dentro de inputs (`top-1/2` + `-translate-y-1/2`)

Cuando no puedes usar `flex items-center justify-center` en el padre (por ejemplo, un `<Dialog>` portaleado al `<body>` o un icono dentro de un `<input>`), se usa la transformación del **propio tamaño del elemento**:

- **Modal centrado en el viewport** (`alert-dialog.tsx`):
  ```ts
  dialogContent:
    'fixed top-1/2 left-1/2 z-50 grid w-[calc(100%-2rem)] max-w-sm -translate-x-1/2 -translate-y-1/2 ...',
  ```
  - `top-1/2 left-1/2` coloca la **esquina superior izquierda** del modal en el centro de la pantalla.
  - `-translate-x-1/2 -translate-y-1/2` desplaza el modal hacia atrás la mitad de su propio ancho y alto, dejándolo centrado sin importar cuánto mida su contenido.
  - `w-[calc(100%-2rem)] max-w-sm` garantiza al menos `1rem` de margen lateral en pantallas pequeñas y un tope de `384px` en escritorio.

- **Icono centrado verticalmente dentro de un `<input>`** (`LoginForm.tsx`, `RegisterForm.tsx`, `PasswordInput.tsx`):
  ```ts
  inputIcon:
    'text-muted-foreground pointer-events-none absolute top-1/2 left-3 h-4 w-4 -translate-y-1/2',
  inputWithIcon: 'h-10 pl-9',
  inputWithIcons: 'h-10 pr-10 pl-9',
  ```
  - `pointer-events-none` permite que hacer clic encima del icono siga enfocando el `<input>`.
  - `pl-9` (y `pr-10` cuando hay botón de mostrar contraseña a la derecha) deja espacio para que el texto escrito no pise el icono.

### 2.6. Overlays y backdrops (`fixed inset-0` vs `absolute inset-0`)

- **`fixed inset-0`** (`OVERLAY_BACKDROP`, `bootScreen`, `viewportFullscreenLayout`): cubre toda la ventana del navegador aunque haya scroll (`inset-0` equivale a `top: 0; right: 0; bottom: 0; left: 0`).
- **`absolute inset-0`** (`game.overlayBackdrop`, `game.countdownOverlay`, `landing.backdrop`, `lobbyBanner.backdrop`): cubre **solo** el contenedor padre `relative` (por ejemplo, el canvas del juego sin tapar el header ni la sidebar).
- **Jerarquía de `z-index` consistente:**
  - `z-0`: fondos/backdrops (`landing.backdrop`, `charGlow`).
  - `z-10`: contenido principal sobre backdrop, alertas en partida, countdown, footer y drawer panel.
  - `z-20`: header público flotante y overlays de estado en partida (`game.overlayBackdrop`).
  - `z-30`: controles flotantes del banner (`topRightControls`).
  - `z-40`: header sticky privado (`chrome.header`).
  - `z-50`: modales (`dialogOverlay`, `dialogContent`) y modo pantalla completa (`viewportFullscreenLayout`).

---

## 3. Layout avanzado, scroll y anti-desbordamiento

### 3.1. El patrón `min-w-0` + `truncate` (el error más clásico de Flexbox/Grid)

**Por qué hace falta:** Por especificación CSS, los hijos de un contenedor `flex` o `grid` tienen por defecto `min-width: auto`. Eso significa que **no se encogen por debajo del tamaño de su contenido** (una palabra larga o un nombre de usuario sin espacios rompe el layout y crea scroll horizontal, ignorando `truncate`).

**Solución aplicada en todo `layoutStyles.ts`:**

```ts
// En contenedores flex/grid que envuelven texto truncable:
memberInfo: 'min-w-0 flex-1',
memberName: 'text-foreground block truncate text-sm font-semibold',

// También en columnas de Grid:
shell.stack: 'grid min-w-0 content-start gap-3',
shell.lobbyGrid: 'grid items-start gap-3 lg:grid-cols-[minmax(0,1.2fr)_minmax(310px,0.8fr)] lg:items-stretch',
```

- `min-w-0` sobrescribe `min-width: auto` y autoriza al hijo a encogerse hasta 0 si hace falta.
- `minmax(0, 1.2fr)` en Grid hace exactamente lo mismo para una pista de columna (un simple `1.2fr` en CSS equivale a `minmax(auto, 1.2fr)`, que también puede desbordarse).
- `truncate` aplica `overflow: hidden; text-overflow: ellipsis; white-space: nowrap;`.
- En elementos que **no** deben encogerse nunca (iconos, avatares, botones de acción junto a un nombre largo) se usa el opuesto: **`shrink-0`**.

### 3.2. Igualar la altura de una columna lateral con scroll interno (`lg:relative` + `lg:absolute lg:inset-0`)

**Problema muy difícil en CSS:** En `LobbyWorkspace.tsx` (columna izquierda con configuración + columna derecha con amigos y notificaciones) y en `GameSidebar.tsx` (canvas a la izquierda + sidebar a la derecha), queremos que **la columna izquierda marque la altura total** y la columna derecha **nunca estire la fila** aunque haya 50 amigos; en su lugar, debe quedar exactamente igual de alta y hacer scroll interno.

```text
Sin el truco: la lista de amigos estira toda la fila del Grid hacia abajo.

Con el truco (en lg:):
┌───────────────────────────┬───────────────────────────┐
│ Columna izquierda (flujo) │ Columna derecha           │
│ Define la altura H        │ (lg:relative +            │
│                           │  lg:items-stretch)        │
│   [ LobbyStatus ]         │ ┌─ lg:absolute lg:inset-0 ┐
│   [ GameMode    ]         │ │ [ Notificaciones ]      │
│   [ Settings    ]         │ │ [ Amigos (flex-1 +      │
│                           │ │   min-h-0 +             │
│                           │ │   overflow-y-auto) ] ↕  │
│                           │ └─────────────────────────┘
└───────────────────────────┴───────────────────────────┘
  (En móvil < lg: vuelve a flujo normal con max-h-48)
```

**Patrón en `layoutStyles.ts`** (usado en `LobbyWorkspace.tsx` y `GameSidebar.tsx`):

```ts
// En LobbyWorkspace.tsx:
lobbySocialColumn: 'relative flex min-w-0 flex-col gap-3 lg:min-h-[540px]',
lobbySocialInner: 'flex min-w-0 flex-col gap-3 lg:absolute lg:inset-0',
friendsScrollShort: 'max-h-48 lg:min-h-0 lg:flex-1 lg:max-h-none',

// En GameSidebar.tsx:
viewportSidebar: `${GAME_VIEWPORT_COMPACT_SIDEBAR} lg:relative lg:w-72 lg:self-stretch`,
sidebarResponsiveGrid: `${GAME_SIDEBAR_GRID} lg:absolute lg:inset-0 lg:flex lg:flex-col lg:gap-3 lg:overflow-y-auto`,
```

- **Por qué funciona:** Un hijo con `lg:absolute lg:inset-0` **sale del cálculo de altura intrínseca** del Grid/Flex padre, así que la columna izquierda decide el 100% de la altura. Al mismo tiempo, `inset-0` lo estira exactamente a la altura que el padre (`lg:items-stretch` / `lg:self-stretch`) haya adquirido.
- **El complemento vertical:** Igual que `min-w-0` para ancho, para que un hijo `flex-1` dentro de una columna haga `overflow-y-auto` en lugar de salirse por abajo necesita **`min-h-0`** (`boardViewport: 'min-h-0 flex-1 overflow-y-auto pr-1'`, `friendsScrollShort`).

### 3.3. Sticky Footer sin `position: fixed` (`APP_FRAME` + `MAIN_FRAME`)

```ts
const APP_FRAME =
  'flex min-h-screen flex-col justify-between overflow-x-clip bg-app-tiles font-sans text-foreground';
const MAIN_FRAME =
  'flex w-full grow flex-col items-center px-4 py-3 md:px-8 md:py-5';
```

- `min-h-screen flex-col justify-between` garantiza que el layout ocupe al menos el 100% de la pantalla.
- `<main>` tiene `grow` (`flex-grow: 1`), así que en páginas con poco contenido empuja al `<footer>` hasta el borde inferior; en páginas largas, el footer baja con el contenido sin taparlo.
- **¿Por qué `overflow-x-clip` en lugar de `overflow-x-hidden`?** `overflow: hidden` en un ancestro **rompe `position: sticky`** (el `<header class="sticky top-0">` dejaría de quedarse pegado al hacer scroll). `overflow-x-clip` recorta desbordamientos horizontales **sin** crear un nuevo contenedor de scroll, manteniendo `sticky` intacto.

### 3.4. Estabilidad de scroll y fix de Radix UI (`index.css`)

En `frontend/src/index.css`:

```css
html {
  overflow-x: hidden;
  scrollbar-gutter: stable;
  scrollbar-width: thin;
  scrollbar-color: var(--border) var(--background);
}

body {
  /* Prevents Radix UI scroll-lock from shifting the page horizontally */
  padding-right: 0 !important;
  margin-right: 0 !important;
}
```

- **`scrollbar-gutter: stable`**: reserva permanentemente el carril del scrollbar aunque una página corta no necesite scroll. Al navegar entre páginas cortas y largas, el contenido centrado **nunca salta** unos píxeles a izquierda/derecha.
- **`padding-right: 0 !important` en `body`**: cuando abres un `<DropdownMenu>` o `<AlertDialog>` de Radix UI, su librería de scroll-lock inyecta un `padding-right` inline en `<body>` para compensar el scrollbar desaparecido. Como ya tenemos `scrollbar-gutter: stable`, ese padding extra provocaba un doble desplazamiento horizontal; forzarlo a `0` elimina el salto.

---

## 4. Efectos visuales, gradientes y microinteracciones

### 4.1. Gradientes multicapa + `color-mix()` (`index.css`)

En lugar de usar imágenes pesadas para fondos de cabeceras y barras de juego, `index.css` apila varios `radial-gradient` sobre un `linear-gradient` base en una sola variable CSS:

```css
--header-card-bg:
  radial-gradient(ellipse 38% 75% at 10% 18%, var(--banner-glow-orange), transparent 70%),
  radial-gradient(ellipse 38% 75% at 90% 18%, var(--banner-glow-cyan), transparent 70%),
  radial-gradient(
    ellipse 32% 65% at 86% 90%,
    color-mix(in srgb, var(--banner-glow-orange) 65%, transparent),
    transparent 72%
  ),
  radial-gradient(
    ellipse 32% 65% at 14% 90%,
    color-mix(in srgb, var(--banner-glow-cyan) 65%, transparent),
    transparent 72%
  ),
  linear-gradient(115deg, var(--banner-sheen-start), var(--banner-sheen-end));
```

- **Orden de pintado en CSS:** La primera capa de la lista se pinta **encima** y la última al fondo. Aquí los 4 brillos radiales (naranja y cian en esquinas opuestas) flotan sobre el degradado metálico `115deg`.
- **`color-mix(in srgb, var(--banner-glow-orange) 65%, transparent)`**: permite derivar variantes más suaves de una variable ya existente sin definir decenas de variables nuevas con distintas opacidades.
- **Cómo se consume en Tailwind:** `[background:var(--header-card-bg)]` (propiedad arbitraria porque `bg-[...]` con variables puede generar ambigüedad entre `background-color` y `background-image`).

### 4.2. Utilidad personalizada `@utility bg-app-tiles` (`index.css`)

```css
@utility bg-app-tiles {
  background-color: var(--background);
  background-image:
    linear-gradient(var(--app-tile-overlay), var(--app-tile-overlay)),
    url('./assets/sprites/tile_floor_dirty.png');
  background-repeat: repeat;
  background-size: var(--app-tile-size);
}
```

- En Tailwind v4, `@utility` registra una clase de primera clase que soporta variantes (`hover:`, `sm:`, etc.).
- **Truco del tinte oscuro sin editar la imagen:** Apilar `linear-gradient(var(--app-tile-overlay), var(--app-tile-overlay))` (un gradiente de un solo color semitransparente `rgba(9, 9, 14, 0.85)`) **encima** de `url(...)` oscurece el sprite de suelo de cocina en CSS puro.

### 4.3. Efecto botón 3D tipo tecla mecánica (`KEYCAP_BASE`)

```ts
const KEYCAP_BASE =
  'inline-flex select-none items-center justify-center rounded-lg border border-b-4 font-mono text-xs font-bold tracking-wider shadow-sm transition-transform active:translate-y-0.5 active:border-b-2';
```

- En reposo: `border-b-4` dibuja un bisel inferior grueso (usando colores dedicados como `border-primary-keycap-edge`).
- Al pulsar (`active:`): el borde baja de `4px` a `2px` (`active:border-b-2`) y el botón desciende `2px` (`active:translate-y-0.5`), simulando físicamente hundir una tecla sin mover el layout de alrededor.
- Cuando está deshabilitado (`matchmaking.button`), se neutraliza el efecto con `disabled:active:translate-y-0 disabled:active:border-b-4`.

### 4.4. Pestañas con indicador inferior mediante pseudo-elemento `after:`

En `LandingPage.tsx`:

```ts
tab: 'relative flex-1 cursor-pointer pb-3 text-xs font-bold transition-all sm:text-sm',
tabActive:
  'text-primary after:bg-primary after:absolute after:bottom-0 after:left-0 after:h-0.5 after:w-full',
```

- **¿Por qué `after:` en vez de `border-b-2`?** Cambiar el grosor del borde al activar/desactivar una pestaña desplaza el texto `2px` hacia arriba/abajo. Con `after:absolute after:bottom-0 after:left-0 after:h-0.5 after:w-full` (sobre un botón `relative`), la línea se pinta sin alterar ni un píxel la altura del botón.

### 4.5. Keyframes CSS sincronizados con el motor del juego (`lobby-char-hop`)

En `index.css` existen dos `@keyframes` acoplados:
- `lobby-char-hop`: doble salto suave (`translateY(0) → -8px → 0 → -3px → 0`).
- `lobby-char-shadow-pulse`: sombra ovalada en el suelo que se encoge y atenúa **en los mismos porcentajes exactos** (`14%` y `36%`) que el salto del sprite.

En `layoutStyles.ts` (`lobbyStatus.charSprite` y `charFloorShadow`) se aplican con sintaxis arbitraria protegida por preferencia del usuario:

```ts
charSprite:
  'relative z-10 size-16 object-contain [filter:var(--lobby-char-shadow)] motion-safe:animate-[lobby-char-hop_2.2s_ease-in-out_infinite]',
```

- Además, `frontend/src/features/game/animation/motion.spec.ts` comprueba automáticamente que los porcentajes de `index.css` coincidan con `motion.ts` para que la animación del lobby y la del juego no diverjan nunca.

---

## 5. Estados interactivos, responsive y accesibilidad

### 5.1. Comunicación padre-hijo sin JS extra (`group`, `group-data-*`, `[&_svg]`)

Tailwind permite que el estado de un elemento padre cambie los estilos de un hijo sin lógica JavaScript adicional:

- **Selector `group` nombrado (`LanguageSwitcher.tsx`):**
  ```ts
  langTrigger: '... data-[state=open]:border-secondary data-[state=open]:bg-secondary ...',
  langIcon: `text-secondary group-data-[state=open]/button:text-secondary-foreground ${ICON_SM}`,
  ```
  Radix UI añade `data-state="open"` al botón disparador (`group/button`). Cuando se abre el menú, el icono interior lee `group-data-[state=open]/button:` y cambia de cian a texto oscuro para mantener el contraste sobre el fondo cian.
- **Selector de descendientes arbitrario (`[&_svg]`):**
  En `headerCornerAction` y `btn.social`: `hover:[&_svg]:text-secondary [&_svg]:transition-colors` colorea cualquier icono SVG interior al pasar el ratón por el botón.
- **Estados ARIA nativos (`GameTopBar.tsx`):**
  En `hud.button.active`: `aria-pressed:border-primary aria-pressed:bg-primary aria-pressed:text-primary-foreground`. Usar `aria-pressed` como fuente de verdad estilística garantiza que accesibilidad (lectores de pantalla) y aspecto visual nunca se desincronicen.

### 5.2. Tablas responsive que se transforman en tarjetas/píldoras en móvil

**Problema:** Una tabla con 4 columnas no cabe en un teléfono de `375px` sin obligar a un scroll horizontal incómodo.

**Patrón en `layoutStyles.ts`** (usado en `ProjectPage.tsx`):

```ts
colPrimary: 'w-full px-3 py-3.5 sm:px-4 sm:py-4',
colSecondary: 'hidden ... md:table-cell md:w-36 lg:w-44 ...',
colCompact: 'hidden w-px ... whitespace-nowrap md:table-cell ...',
mobileMetaRow: 'mt-2 flex flex-wrap items-center gap-1.5 md:hidden',
```

- **En móvil (`< md`)**: las columnas secundarias desaparecen (`hidden`) y su información se renderiza como píldoras compactas debajo del título dentro de la columna principal (`md:hidden`).
- **Desde `md:`**: las píldoras desaparecen y las celdas vuelven como columnas reales (`md:table-cell`).
- **Truco `w-px whitespace-nowrap` (`colCompact`):** Fuerza a una columna de tabla a ocupar **el mínimo ancho exacto** de su contenido (números, badges) para que `colPrimary` (`w-full`) absorba todo el espacio restante.

### 5.3. Accesibilidad y detalles modernos

- **Foco solo para teclado (`:focus-visible`):** En `index.css` se define una regla global con `:where(...)` (especificidad `0`, para que cualquier componente pueda sobrescribirla fácilmente con `FOCUS_RING` sin pelear con `!important`):
  ```css
  :where(a, button, summary, [tabindex]):focus-visible {
    outline: 2px solid color-mix(in srgb, var(--ring) 60%, transparent);
    outline-offset: 2px;
  }
  ```
- **Respeto a `prefers-reduced-motion`:** Todas las animaciones continuas (spinners, countdown, salto de personaje) llevan el prefijo `motion-safe:`.
- **Textarea autoajustable sin JS:** En `UI.ui.textarea` se usa `field-sizing-content` (`field-sizing: content`), la propiedad CSS moderna que hace crecer el `<textarea>` automáticamente según las líneas escritas.
- **Tamaño de fuente `text-base md:text-sm` en inputs:** En `UI.ui.input` y `UI.ui.textarea`, usar `text-base` (`16px`) en móvil evita el zoom automático molesto de iOS Safari al enfocar un campo, bajando a `14px` en escritorio.

---

## 6. Cheatsheet completa: "Quiero lograr X → Qué patrón usar"

Referencia rápida para reutilizar los patrones exactos del proyecto sin reinventarlos.

### 6.1. Centrado y posicionamiento

| Quiero lograr... | Clases Tailwind / CSS | Token real en `layoutStyles.ts` / `index.css` |
| --- | --- | --- |
| Centrar una página entera (vertical y horizontal) | `flex min-h-screen w-full items-center justify-center` | `UI.shell.centeredPage` |
| Centrar un bloque de ancho máximo | `mx-auto w-full max-w-5xl` (o `max-w-sm`) | `UI.shell.container`, `UI.form.container` |
| Centrar un logo en el header sin que lo desplace el bloque derecho | Padre `relative`; wrapper `sm:pointer-events-none sm:absolute sm:inset-0`; botón `sm:pointer-events-auto` | `UI.chrome.headerLogoWrap`, `UI.chrome.headerLogoButton` |
| Centrar exactamente el elemento del medio en una barra de 3 zonas | `grid grid-cols-[1fr_auto_1fr] items-center` + `justify-self-center` | `UI.lobbyBanner.collapsedBody`, `UI.lobbyBanner.collapsedPresets` |
| Poner un botón en la esquina inferior derecha en escritorio y centrado en móvil | Padre `relative`; hijo `mt-3 self-center sm:absolute sm:right-4 sm:bottom-4 sm:mt-0` | `UI.card.headerCornerAction` |
| Anclar un botón `X` o badge en la esquina superior derecha | Padre `relative`; hijo `absolute top-3 right-3` (o `top-2 right-2`) | `UI.chrome.drawerCloseBtn`, `UI.lobbyMode.activeBadge`, `UI.lobbyBanner.topRightControls` |
| Anclar un botón/badge en la esquina inferior derecha | Padre `relative`; hijo `absolute right-0 bottom-0` (o `right-2 bottom-2`) | `UI.avatar.uploadButton`, `UI.game.debugBadge` |
| Centrar un modal en el viewport sin depender del padre | `fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[calc(100%-2rem)] max-w-sm` | `UI.ui.dialogContent` |
| Poner un icono dentro de un `<input>` a la izquierda | Padre `relative`; icono `pointer-events-none absolute top-1/2 left-3 -translate-y-1/2`; input `pl-9` | `UI.form.inputIcon`, `UI.form.inputWithIcon` |
| Crear un overlay que cubra toda la pantalla | `fixed inset-0 z-50 bg-overlay backdrop-blur-sm` | `UI.overlay.backdrop`, `UI.ui.dialogOverlay` |
| Crear un overlay que cubra solo un contenedor (ej. canvas) | Padre `relative`; hijo `absolute inset-0 z-20 flex flex-col items-center justify-center` | `UI.game.overlayBackdrop`, `UI.game.countdownOverlay` |
| Header flotante transparente que no bloquee clics debajo | `pointer-events-none absolute top-0 right-0 left-0 z-20 [&>*]:pointer-events-auto` | `UI.chrome.headerPublicFloating` |
| Header pegado arriba al hacer scroll | `sticky top-0 z-40` (y ancestros con `overflow-x-clip`, nunca `overflow-x-hidden`) | `UI.chrome.header` + `APP_FRAME` |
| Línea divisoria con texto en el centro (`--- O ---`) | Contenedor `flex items-center`; líneas `grow border-t`; texto `mx-3 shrink` | `UI.form.divider`, `UI.form.dividerLine`, `UI.form.dividerLabel` |

### 6.2. Layout, grids y scroll

| Quiero lograr... | Clases Tailwind / CSS | Token real en `layoutStyles.ts` / `index.css` |
| --- | --- | --- |
| Footer siempre abajo sin ser `fixed` | Contenedor `flex min-h-screen flex-col justify-between`; `<main>` con `grow` | `UI.chrome.appFrame`, `UI.chrome.appMain` |
| Truncar texto largo dentro de flex/grid sin romper el layout | Contenedor `min-w-0 flex-1` (o `minmax(0, 1fr)`); texto `block truncate` | `UI.lobbyStatus.memberInfo`, `UI.lobbyStatus.memberName` |
| Evitar que un icono/avatar/botón se aplaste en un flex | `shrink-0` | `AVATAR_BASE`, `UI.row.friendActions`, `ICON_BOX_BASE` |
| Dos columnas donde la izquierda marca la altura y la derecha hace scroll interno | Columna derecha `lg:relative`; contenedor interno `lg:absolute lg:inset-0`; zona scroll `min-h-0 flex-1 overflow-y-auto` | `UI.shell.lobbySocialColumn`, `UI.shell.lobbySocialInner`, `UI.list.friendsScrollShort` |
| Empujar un bloque al fondo de una columna flex | `mt-auto` | `UI.game.sidebarControlsBlock` |
| Repartir N botones en partes exactamente iguales sin saber cuántos son | `grid auto-cols-fr grid-flow-col gap-1` | `UI.lobbySettings.segmentedGroup` |
| Ocupar todo el ancho del grid con un solo elemento | `col-span-full` | `UI.shell.detailGridFull` |
| Pantalla completa que respete barras dinámicas de móvil | `fixed inset-0 z-50 h-dvh w-screen` | `UI.game.viewportFullscreenLayout` |
| Mantener relación de aspecto 3:2 para imágenes de mapa | Padre `relative aspect-[3/2] overflow-hidden`; imagen `absolute inset-0 h-full w-full object-cover` | `UI.lobbyMap.artFrame`, `UI.lobbyMap.artImage` |
| Evitar saltos horizontales al cambiar de página o abrir modales Radix | `html { scrollbar-gutter: stable; }` + `body { padding-right: 0 !important; }` | `frontend/src/index.css` (`@layer base`) |

### 6.3. Tablas, listas y responsive

| Quiero lograr... | Clases Tailwind / CSS | Token real en `layoutStyles.ts` / `index.css` |
| --- | --- | --- |
| Columna de tabla que se encoja al mínimo exacto de su contenido | `w-px whitespace-nowrap` | `UI.table.colCompact`, `UI.table.colCompactRight` |
| Ocultar columnas de tabla en móvil y mostrarlas como píldoras | Celdas `hidden md:table-cell`; fila móvil `flex flex-wrap gap-1.5 md:hidden` | `UI.table.colSecondary`, `UI.table.mobileMetaRow` |
| Cabecera apilada en móvil y en fila separada en escritorio | `flex flex-col gap-1 sm:flex-row sm:items-center sm:justify-between` | `UI.row.header` |
| Lista con separadores entre elementos (sin borde en el primero/último) | `divide-y divide-border/60` | `UI.table.dividerList`, `UI.row.dividerList` |
| Romper textos largos sin espacios (URLs, emails, IDs) | `break-all` (o `break-words` para texto normal) | `UI.badge.metaPillMono`, `UI.text.value`, `UI.ui.bubble` |
| Evitar zoom automático en inputs en iOS Safari | `text-base md:text-sm` | `UI.ui.input`, `UI.ui.textarea` |

### 6.4. Efectos visuales, estados y accesibilidad

| Quiero lograr... | Clases Tailwind / CSS | Token real en `layoutStyles.ts` / `index.css` |
| --- | --- | --- |
| Tarjeta translúcida con desenfoque (glassmorphism) | `rounded-2xl border border-border bg-card/90 shadow-lg backdrop-blur-sm` | `UI.card.base` (`CARD_BASE`) |
| Fondo con gradiente multicapa definido en CSS | `[background:var(--header-card-bg)]` | `UI.card.header`, `UI.hud.surface.topbar` |
| Fondo de patrón repetido oscurecido sin editar la imagen | `@utility bg-app-tiles` (capas `linear-gradient(...)` + `url(...)`) | `bg-app-tiles` en `index.css` |
| Botón 3D que se hunde al pulsar | `border-b-4 transition-transform active:translate-y-0.5 active:border-b-2` | `UI.keycap.base`, `UI.matchmaking.button` |
| Pestaña activa con subrayado sin desplazar el texto | Padre `relative`; activo `after:absolute after:bottom-0 after:left-0 after:h-0.5 after:w-full after:bg-primary` | `UI.btn.tab`, `UI.btn.tabActive` |
| Cambiar el color de un icono hijo al abrir un dropdown Radix | Padre `group/button`; hijo `group-data-[state=open]/button:text-secondary-foreground` | `UI.chrome.langTrigger`, `UI.chrome.langIcon` |
| Cambiar el color de cualquier `<svg>` interno al hacer hover | `hover:[&_svg]:text-secondary [&_svg]:transition-colors` | `UI.card.headerCornerAction`, `UI.btn.social` |
| Estilizar un botón toggle según su estado ARIA | `aria-pressed:border-primary aria-pressed:bg-primary aria-pressed:text-primary-foreground` | `UI.hud.button.active`, `UI.hud.button.activeSecondary` |
| Tarjeta de notificación con franja de color a la izquierda | `border border-border/80 border-l-[3px] border-l-primary` | `UI.card.incoming`, `UI.lobbyNotifications.itemSecondary` |
| Punto de estado con halo brillante del mismo color | `shadow-[var(--status-dot-glow)]` (`0 0 10px currentColor`) + `bg-success text-success` | `UI.lobbyBanner.statusDot`, `UI.lobbyBanner.statusOnline` |
| Anillo de foco accesible solo para teclado | `focus-visible:ring-2 focus-visible:ring-ring/50 focus-visible:outline-none` | `FOCUS_RING` y `:where(...):focus-visible` en `index.css` |
| Animación que respeta `prefers-reduced-motion` | `motion-safe:animate-spin` / `motion-safe:animate-[...]` | `UI.game.overlaySpinner`, `UI.lobbyStatus.charSprite` |
| Textarea que crece automáticamente con el texto | `field-sizing-content` | `UI.ui.textarea` |
| Barra de progreso segmentada (victorias / empates / derrotas) | Contenedor `flex h-2 w-full overflow-hidden rounded-full`; tramos `h-full transition-all duration-300` | `UI.stats.breakdownTrack`, `UI.stats.breakdownWin` |

---

_Referencia generada a partir de `frontend/src/components/layout/layoutStyles.ts` y `frontend/src/index.css`._
