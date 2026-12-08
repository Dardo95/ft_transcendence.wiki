# FT_BOMBERMAN


Juego web tipo Bomberman con temática de cocina industrial. Los chefs compiten usando ollas a presión que sueltan vapor. El mapa tiene mesas de acero inoxidables (irrompibles) y cajas de provisiones (rompibles) que sueltan café espresso (velocidad), fuego (alcance de vapor) y ollas extra.

- **Idea de Estética:** Custom Dark Theme (negro, gris acero, marrón claro madera y acentos de fuego rojo/naranja/ámbar) con vapor sutil subiendo de fondo (blur + gris transparente)
  - Texto blanco
  - Fondo negro
  - Paneles gris acero, con borde más claro
  - Acentos rojo-anaranjado + ámbar

---

## 1. PANTALLA DE ENTRADA (ENTRYPOINT /login)

- **Control de acceso:** Sin sesión activa en `/api/auth/session`, la web bloquea el paso y redirige aquí.
- **Sin header:** Pantalla limpia sin barra superior.
- **Botón central:** "Entrar a la Cocina / Enter the Kitchen" con aura pulsante (pulse ring naranja). Lanza el modal de autenticación.
- **Modal de autenticación (Dialog):**
  - Pestañas para alternar entre "Iniciar Sesión" y "Registro".
  - Campos de usuario y contraseña.
  - Botón inferior integrado para iniciar sesión con Google.
- **Footer fijo:** About Us | About the Game | About the Project | Terms of Service | Privacy Policy.
- **Concurrencia:** Comprobar qué ocurre si inicias sesión con la misma cuenta en dos pestañas diferentes o si dos clientes interactúan a la vez (evitar race conditions en la UI y sincronizar estados).

---

## 2. LAYOUT GENERAL (USUARIO AUTENTICADO)
Aparece en todas las páginas como Home, Reglas, etc.

- **Header:**
  - Botón a la izquierda que abre el panel lateral (Drawer).
  - Título central metálico "ft_bomberman".
  - Selector de idioma en píldora `[ ES | EN | IT ]` a la derecha, al lado del avatar.
  - Avatar en círculo, que al pulsar abre un panel dropdown con link al Perfil o Cerrar sesión (que te lleva a `/login`).

- **Panel lateral deslizante (Left Drawer):**
  1. Kitchen Lobby (ir al inicio).
  2. ~~Estadísticas (victorias, derrotas, ratio, XP y Leaderboard).~~ _Oculto (`FE-11`): las estadísticas no se reclaman y la página es estática._
  3. Acerca del Juego (mecánicas, tipos de bloques y catálogo de power-ups).
  4. Acerca del Proyecto (desglose de módulos técnicos de 42 Madrid ft_transcendence).
  5. Acerca de Nosotros (tarjetas de los 4 devs: con foto, rol, GitHub y LinkedIn).

- **Toasts flotantes:** Avisos abajo a la derecha de amigos que se conectan/desconectan.
- **Footer persistente:** Mismos enlaces legales e informativos en todas las vistas (Se mueven 3 páginas al lateral izquierdo About Us, About the Game, About the Project). Se queda solo como Terms of Service | Privacy Policy.

---

## 3. KITCHEN LOBBY (HOME /lobby)

- Montado 100% en React + Tailwind (sin inicializar Pixi.js aquí).
- **Podio central:**
  - Muestra al Chef en sprite/render 2D.
  - Botón "Personalizar cocina / Settings": opciones de partida (ollas iniciales, velocidad inicial, selector de mapa y valores por defecto).
  - Siluetas o tarjetas de amigos que estén en la sala de espera.
- **Modos de juego:**
  - Práctica: contra un **muñeco de entrenamiento** estático (no se mueve ni pone bombas) para probar controles a solas.
  - Multijugador: Partidas de 2 a 4 jugadores en tiempo real.
  - Espectador: Ver partidas activas en directo sin enviar comandos.
- **Botón "Empezar Servicio":** Lanza el emparejamiento (para el caso de Multiplayer, en cuanto hay al menos 2 jugadores en la cola inicia una cuenta atrás de 15 segundos; entran hasta 4) y entra a partida.
- **Dock social lateral derecho:** Lista de amigos (libre, en partida, desconectado; botón "espectar" si están en partida) y el **chat global** (solo en el lobby, no en la partida). Se pone abajo cuando la ventana es demasiado estrecha.
- **Partida en curso:** si ya tienes una partida activa, `GameConfig` se desactiva y aparece "Ir a partida en curso" (`GAME-F-16`, pendiente).

---

## 4. PARTIDA (GAME VIEW & HUD /game/:id)

- **Lienzo central:** Arena de juego renderizada en Pixi.js.
- **HUD superior flotante en React, superpuesto encima del Pixi canvas:**
  - **Tarjeta de jugador principal:**
    - Estado vivo / eliminado (no hay vidas: un golpe de explosión elimina al jugador).
    - Olla a presión (ollas disponibles para soltar).
    - Fuego (rango de vapor en casillas/tiles).
    - Café espresso (nivel de velocidad).
  - **Reloj central:** Cuenta atrás de la partida (90 s, ej. 01:15). Al llegar a 0 empieza la **muerte súbita**: aviso en el HUD, reloj `+MM:SS` y muros que se cierran en espiral hacia el centro (`GAME-B-09`, `GAME-F-07`, `GAME-F-15`, hechos). Al empezar, animación 3, 2, 1 (`GAME-F-23`, pendiente).
  - **Tarjetas de rivales:** Indicadores reducidos de hasta 3 contrincantes (vivo / eliminado).
- **Botón "Abandonar Servicio":** Arriba a la derecha. El backend ya lo trata como derrota (`GAME-B-18`, hecho). Falta la confirmación "¿Abandonar partida? Sí / No", que sale también al cerrar sesión en mitad de una partida (`GAME-F-17`, pendiente).
- **Fin de partida (Ticket de comanda):**
  - Ventana con diseño de comanda de restaurante larga y desgarrada.
  - Resultado: **Victoria / Derrota / Empate** (hecho, `endScreen.ts`). _El desglose de bloques rotos, rivales eliminados y ollas detonadas no se hace: el motor no lleva esas cuentas._
  - Botón: "Volver al Lobby".
- **Espectador:** mismo canvas sin controles, con overlay de "espectador".
- **Resiliencia de red:** Si un jugador refresca la página (F5) o sufre un microcorte. El módulo de juego en red exige gestionar desconexiones limpiamente (mostrar estado "Reconectando...", congelar el input sin crashear el canvas ni bloquear al resto de jugadores).
- **Gestión de memoria:** Pixi.js debe tener un ciclo de vida blindado en React (`app.destroy(true, { children: true })` en el retorno del `useEffect`). Si el jugador sale del juego al lobby y vuelve a entrar, no pueden acumularse instancias ni listeners huérfanos.

---

## 5. PERFIL DEL CHEF (/profile)

- **Cabecera del Chef (Identidad y Edición):**
  - Avatar principal en grande con borde metálico y estado en línea.
  - Botón "Cambiar foto" con subida de archivo (drag & drop con preview previa) y galería de avatares predefinidos (Chef Clásico, Sous-Chef, Maestro Sushi, etc.) con fallback automático por defecto.
  - Campo editable: Nick / Nombre de usuario (con validación en vivo de caracteres y unicidad).
  - Campo editable: Correo electrónico del chef; cambiarlo pide la contraseña actual (en cuentas solo de Google no se puede cambiar).

> ⚠️ _Hecho en `main`: identidad, avatar con recorte, edición inline de username, email y contraseña, barra de nivel (`LevelProgress`), amigos, solicitudes y **bloqueados**. Las estadísticas y el historial de abajo **no se hacen** (las partidas no se guardan; stats no se reclama)._

- **Vitrina de Estadísticas Personales (Resumen de Servicio):**
  - Partidas jugadas y ratio de victorias (W/L ratio con porcentaje).
  - Ollas detonadas.
  - Tiempo total acumulado entre fogones.

- **Historial de Comandas (Match History):**
  - Tabla o tarjetas de partidas recientes con paginación.
  - Cada fila muestra: Modo de juego, resultado (Victoria en verde esmeralda / Derrota en rojo quemado), rivales enfrentados, duración del servicio y fecha.
  - Enlace directo desde cada rival para consultar su perfil público.

- **Gestión de Brigada (Amigos y Solicitudes):**
  - Pestaña de Amigos: Lista con foto, estado en directo (disponible, en partida, desconectado) y botón rápido de eliminar.
  - Pestaña de Solicitudes: Notificaciones de peticiones de amistad pendientes (Aceptar / Rechazar).
  - Buscador integrado para encontrar a otros cocineros por nombre y enviar solicitud.

---

## 6. PERFIL PÚBLICO DE OTRO CHEF (/profile/:username)

- **Puntos de acceso:**
  - Accesible haciendo clic en el avatar o nick de cualquier usuario desde el chat del Lobby, la lista de amigos o el buscador.
  - Si el usuario autenticado abre su propio enlace público (`/profile/:mi_nick`), la vista lo detecta y muestra un botón para "Editar mi perfil" (o redirige a `/profile`).
  - Si el usuario no existe en la base de datos, muestra una vista de error 404 ("Chef no encontrado en la cocina").

- **Privacidad:**
  - Vista de solo lectura.
  - No muestra información sensible (correo y contraseñas quedan completamente ocultos por backend).

- **Cabecera Pública:**
  - Avatar del usuario e indicador de estado de conexión en tiempo real (Disponible, En partida, Desconectado).
  - Nombre del cocinero, fecha de ingreso a la cocina y (opcional: nivel/rango de chef).

- ~~**Estadísticas Públicas:**~~ _No se hace (stats no se reclama). Se muestra el nivel con `LevelProgress`._

- **Acciones sociales directas:**
  - Botón "Añadir a la Brigada": envía solicitud de amistad (cambia a "Solicitud enviada" o "Aceptar solicitud" según el estado en la base de datos).
  - Botón "Eliminar de la Brigada" (si ya sois amigos).
  - Botón "Invitar al Fuego": lanza invitación directa a partida si ambos están en el Lobby y disponibles.
  - Botón "Bloquear" (con confirmación): rompe la amistad y muestra una vista restringida de su perfil. _No oculta sus mensajes en el chat global, que es público (decisión del equipo)._

---

## 7. ESTADÍSTICAS GLOBALES Y LEADERBOARD (/stats)

> ❌ **No se hace (decisión del 2026-11-20).** Stats deja de ser un bonus porque las partidas no se guardan en la base de datos. La ruta `/stats` sigue existiendo, pero el enlace se oculta (`FE-11`). Esta sección se conserva solo como diseño por si sobra tiempo (extra `STAT-F-01..03`).

- **Filtros de Clasificación:**
  - Pestañas superiores para filtrar el ranking: "Top General (XP)" | "Más Victorias" | "Mejor Ratio W/L".
  - Selector temporal de muestra: "Temporada Actual" o "Histórico Total".

- **Tabla del Cuadro de Honor (Leaderboard):**
  - Columnas estructuradas: Puesto (#), Chef (avatar + username), Partidas Jugadas, Ratio V/D, Ollas Puestas.
  - Fila del propio usuario autenticado destacada en color ámbar/naranja con anclaje inferior si no está en las primeras posiciones.
  - Clic en cualquier usuario de la tabla redirige directamente a su perfil público `/profile/:username`.

- **Métricas Globales del Restaurante (Global Counters):**
  - Marcadores destacados en la parte superior:
    - Total de partidas completadas en el servidor.
    - Total de cajas de provisiones destruidas.
    - Total de ollas a presión detonadas en toda la comunidad.
    - Tiempo global de servicio acumulado.

- **Semilla de Datos Inicial (Mock Seeding):**
  - Precarga de cocineros de prueba con estadísticas iniciales realistas para que la clasificación y gráficos no aparezcan vacíos al levantar el proyecto limpio.
  - Los valores se recalculan e incrementan de forma reactiva al finalizar nuevas partidas multijugador.

---

## 8. PÁGINAS INDEPENDIENTES DE LA WEB

- **`/login` - Entrypoint / Puerta de Entrada:**
  Vista limpia sin navbar, botón central hero con aura, que al pulsar abre un modal de login/registro y acceso con Google.

- **`/lobby` - Kitchen Lobby (Home):**
  Podio del Chef, botón de personalizar cocina (para cambiar mapa, settings iniciales), modos de juego, amigos y chat básico.

- **`/game/:id` - Arena de Partida:**
  Viewport de Pixi.js y HUD de la partida. Pantalla final de victoria, derrota o empate. Sin partida válida muestra "partida no encontrada".

- **`/profile` - Perfil del Chef:**
  Cambio/subida de avatar (con imagen default), nivel, lista de amigos, solicitudes, bloqueados y edición de datos del usuario.

- **`/profile/:username` - Perfil Público de otro Chef:**
  Vista de solo lectura con avatar, nivel y acciones sociales, sin capacidad de edición.

- **`/stats` - Estadísticas y Leaderboard:**
  ❌ Enlace oculto (`FE-11`); ver sección 7.

- **`/rules` - Reglas del Juego (Manual de Cocina):**
  Guía didáctica: cómo se juega, tipos de casillas/bloques (mesas de acero vs cajas de provisiones) y catálogo de power-ups (café, fuego, ollas).

- **`/about-us` - Sobre Nosotros:**
  Tarjetas de ozamora-, brivera, raperez- y enogueir con roles (PO, PM, Tech Lead, Dev), avatares, GitHub y LinkedIn.

- **`/project` - Sobre el Proyecto (42 Madrid):**
  Documentación técnica y checklist interactivo de módulos validados para ft_transcendence.

- **`/terms` - Terms of Service:**
  Términos de servicio requeridos por la normativa de evaluación.

- **`/privacy` - Privacy Policy:**
  Política de privacidad y tratamiento de datos de sesión exigida por el subject.

```text
┌─────────────────────────────────────────────────────────────┐
│ REACT (Capa Superior - DOM HTML / Tailwind)                 │
│ • HUD flotante (Vidas, Ollas, Fuego, Café)                  │
│ • Reloj de partida y tarjetas de los 3 rivales              │
│ • Modales (Confirmar salida de partida, Game Over ticket)   │
│ • Notificaciones Toast de conexión de amigos                │
├─────────────────────────────────────────────────────────────┤
│ PIXI.JS (Capa Gráfica Inferior - WebGL / Canvas)            │
│ • Fondo del suelo (baldosas de cocina)                      │
│ • Mesas de acero (obstáculos fijos) y Cajas (rompibles)     │
│ • Ollas a presión con animación de vapor y cuenta atrás     │
│ • Llamas/chorros de vapor en cruz (processExplosionRay)     │
│ • Power-ups tirados en el suelo (café, fuego, ollas)        │
│ • Sprites de los 4 chefs moviéndose a 60 FPS                │
└─────────────────────────────────────────────────────────────┘
```

Tokens reales actuales del tema (`frontend/src/index.css`, estilo shadcn sobre Tailwind; solo hay tema oscuro):

```css
--background: rgba(9, 9, 11, 1);          /* Zinc 950: fondo general */
--foreground: rgba(250, 250, 250, 1);     /* texto principal */
--card: rgba(24, 24, 27, 1);              /* Zinc 900: tarjetas, modales, popovers */
--primary: rgba(249, 115, 22, 1);         /* Orange 500: Juego, acción principal, Demo, Política y marca */
--secondary: rgba(56, 189, 248, 1);       /* Sky 400 (Cian eléctrico): Social, Comunidad, Espectador, Términos y Crear cuenta */
--tertiary: rgba(39, 39, 42, 1);          /* Zinc 800: superficies neutras, píldoras base, botones neutros y mensajes Sistema */
--accent: rgba(245, 158, 11, 1);          /* Amber 500: brillo cálido (Bonus / Subject) */
--destructive: rgba(220, 38, 38, 1);      /* Red 600: errores, derrota */
--success: rgba(5, 150, 105, 1);          /* Emerald 600: éxito, victoria */
--border: rgba(39, 39, 42, 1);            /* Zinc 800 */
--input: rgba(63, 63, 70, 1);             /* Zinc 700 */
--radius: 0.625rem;

--font-heading: 'Gabarito', sans-serif;   /* títulos */
--font-sans: 'Lekton', monospace;         /* texto */
```

### Sistema de color global Naranja + Cian (`FE-15` ✅)

La identidad bicromática ~50/50 (naranja / cian, con superficies neutras en `--tertiary`) se aplica de forma coherente en toda la aplicación:

- **Tokens (`index.css`, `layoutStyles.ts` y `shadcn/ui`):**
  - `--primary`: **Naranja llama** (`rgba(249, 115, 22, 1)`) → Juego, partida activa, demo, Política de privacidad, Log in y marca.
  - `--secondary`: **Cian eléctrico** (`rgba(56, 189, 248, 1)`) → Social, comunidad, Perfil social, Espectador, Términos de uso, Crear cuenta y `LanguageSwitcher`.
  - `--tertiary`: **Gris acero / Zinc 800** (`rgba(39, 39, 42, 1)`) → Superficies neutras, píldoras base, botones neutros (`Cancelar`, `Rechazar`, `Reintentar`) y burbujas de `Sistema` en el chat.
  - `--ring`: **Blanco / Zinc 50** (`rgba(250, 250, 250, 1)`) → Anillo de foco de teclado (`focus-visible`) unificado en toda la app (botones, enlaces, cabeceras colapsables, huecos de Tu Grupo, swatches de personaje, sliders y viewport de Chat Global); los campos de texto (`Input`/`Textarea`) conservan foco temático (**naranja** en Login/Perfil y **cian** en Registro/Chat/Añadir amigo).
- **Mapa de color aplicado por vista:**
  - **Chrome global**: `LanguageSwitcher`, anillo del avatar en `Header` y hover del scrollbar en **cian**; iconos del `SideDrawer` y separadores `✦` de ambos footers alternando **naranja / cian**.
  - **Lobby (`/lobby`)**: columna Juego en **naranja** (huecos vacíos `+ Invitar amigo` e icono de envío en **cian**); columna Social (`NotificationBoard`, `FriendList`, `AddFriend`, `GlobalChat`) en **cian** (chat: otros en naranja, propios en cian, Sistema en `tertiary` neutro, todos los nombres de emisor en neutro claro); `TopBanner` con blur bitono (expandido) y blurs opuestos naranja/cian (minimizado).
  - **Partida y Demo vs Espectador**: juego activo y demo de `Rules` 100% **naranja** (demo sin mapa en `GameTopBar`); modo **Espectador** 100% **cian** (cabecera, pill *En directo*, borde/sombra del viewport, `GameTopBar` y `SpectatorScoreboard`).
  - **Landing (`/login`)**: *Log in* y CTAs principales en **naranja**; pestaña *Crear cuenta*, focus de sus inputs, enlace *Registrarse* y botón de envío en **cian**.
  - **Perfil (`/profile` y `/profile/:username`)**: Avatar/Cámara, Guardar y XP/Nivel en **naranja**; badges `Editable Data`, `Authentication`, `Player Profile`, `Add Friend`, `Friend List` y `Blocked-users List` en **cian**.
  - **Toasts globales (`useGlobalNotifications`)**: borde y botón de acción en **cian**.
  - **Rules (`/rules`)**: Movimiento (`WASD`/Flechas) en **cian**, Bomba (`SPACE`) en **naranja**, mecánicas y modos alternando **cian / naranja**.
  - **Legal (`/terms` y `/privacy`)**: **Términos** 100% **cian** y **Política de privacidad** 100% **naranja**.
  - **About Us (`/about-us`)**: badge de equipo en **cian**, Frontend/Diseño (Oliver y Brenda) en **naranja**, Backend/DevOps (Raúl y Eduardo) en **cian**, enlaces sociales en `tertiary` con hover **cian** y layout compacto sin scroll en 1080p (`FE-16` ✅).
  - **Project (`/project`) y 404**: *Mandatory* en **naranja**, *Bonus / From SUBJECT* en **ámbar**, *Extra Features / Custom* (`8 Features` y hover de `Repository`) en **cian**; 404 con todos los accesos rápidos (`About the Game`, `About the Project`, `About Us`) en **cian**.
