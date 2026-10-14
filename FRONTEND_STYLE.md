# KITCHEN MAYHEM

# Version 1: Markdown

Juego web tipo Bomberman con temática de cocina industrial. Los chefs compiten usando ollas a presión que sueltan vapor. El mapa tiene mesas de acero inoxidables (irrompibles) y cajas de provisiones (rompibles) que sueltan café espresso (velocidad), fuego (alcance de vapor) y ollas extra.

- **Idea de Estética:** Dark industrial bistro (negro, gris acero, marrón claro madera y acentos de fuego rojo/naranja/ámbar) con vapor sutil subiendo de fondo (blur + gris transparente)
  - Texto blanco
  - Fondo negro
  - Paneles gris acero, con borde más claro
  - Acentos rojo-anaranjado + ámbar

---

## 1. PANTALLA DE ENTRADA (ENTRYPOINT /login)

- **Control de acceso:** Sin sesión activa en `/api/auth/me`, la web bloquea el paso y redirige aquí.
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
  - Título central metálico "Kitchen Mayhem".
  - Selector de idioma en píldora `[ ES | EN | IT ]` a la derecha, al lado del avatar.
  - Avatar en círculo, que al pulsar abre un panel dropdown con link al Perfil o Cerrar sesión (que te lleva a `/login`).

- **Panel lateral deslizante (Left Drawer):**
  1. Kitchen Lobby (ir al inicio).
  2. Estadísticas (victorias, derrotas, ratio, XP y Leaderboard).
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
  - Práctica: 1 vs Bot para entrenar sin alterar estadísticas.
  - Multijugador: Partidas de 2 a 4 jugadores en tiempo real.
  - Espectador: Ver partidas activas en directo sin enviar comandos.
- **Botón "Empezar Servicio":** Lanza el emparejamiento (para el caso de Multiplayer, inicia un temporizador de 20 segundos esperando que se una entre 1 a 3 players) y entra a partida.
- **Dock social lateral derecho:** Lista de amigos (libre, en partida, desconectado) y chat básico integrado. Se pone abajo cuando la ventana es demasiado estrecha.

---

## 4. PARTIDA (GAME VIEW & HUD /game/:id)

- **Lienzo central:** Arena de juego renderizada en Pixi.js.
- **HUD superior flotante en React, superpuesto encima del Pixi canvas:**
  - **Tarjeta de jugador principal:**
    - Salud (contador de vidas).
    - Olla a presión (ollas disponibles para soltar).
    - Fuego (rango de vapor en casillas/tiles).
    - Café espresso (nivel de velocidad).
  - **Reloj central:** Cuenta atrás del servicio (ej. 02:45).
  - **Tarjetas de rivales:** Indicadores reducidos de salud de hasta 3 contrincantes.
- **Botón "Abandonar Servicio":** Arriba a la derecha con modal de confirmación.
- **Fin de partida (Ticket de comanda):**
  - Ventana con diseño de comanda de restaurante larga y desgarrada.
  - Desglose: bloques rotos, rivales eliminados, ollas detonadas, tiempo aguantado y resultado (Victoria/Derrota).
  - Botón: "Volver al Lobby".
- **Resiliencia de red:** Si un jugador refresca la página (F5) o sufre un microcorte. El módulo de juego en red exige gestionar desconexiones limpiamente (mostrar estado "Reconectando...", congelar el input sin crashear el canvas ni bloquear al resto de jugadores).
- **Gestión de memoria:** Pixi.js debe tener un ciclo de vida blindado en React (`app.destroy(true, { children: true })` en el retorno del `useEffect`). Si el jugador sale del juego al lobby y vuelve a entrar, no pueden acumularse instancias ni listeners huérfanos.

---

## 5. PERFIL DEL CHEF (/profile)

- **Cabecera del Chef (Identidad y Edición):**
  - Avatar principal en grande con borde metálico y estado en línea.
  - Botón "Cambiar foto" con subida de archivo (drag & drop con preview previa) y galería de avatares predefinidos (Chef Clásico, Sous-Chef, Maestro Sushi, etc.) con fallback automático por defecto.
  - Campo editable: Nick / Nombre de usuario (con validación en vivo de caracteres y unicidad).
  - Campo de solo lectura: Correo electrónico del chef asociado a la cuenta.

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
  - Accesible haciendo clic en el avatar o nick de cualquier usuario desde el Leaderboard (`/stats`), el historial de partidas o el chat del Lobby.
  - Si el usuario autenticado abre su propio enlace público (`/profile/:mi_nick`), la vista lo detecta y muestra un botón para "Editar mi perfil" (o redirige a `/profile`).
  - Si el usuario no existe en la base de datos, muestra una vista de error 404 ("Chef no encontrado en la cocina").

- **Privacidad:**
  - Vista de solo lectura.
  - No muestra información sensible (correo y contraseñas quedan completamente ocultos por backend).

- **Cabecera Pública:**
  - Avatar del usuario e indicador de estado de conexión en tiempo real (Disponible, En partida, Desconectado).
  - Nombre del cocinero, fecha de ingreso a la cocina y (opcional: nivel/rango de chef).

- **Estadísticas Públicas:**
  - Tarjetas de estadísticas: Total de victorias, derrotas, porcentaje de efectividad (W/L ratio) y ollas detonadas.
  - Historial reciente de partidas públicas hechas por este jugador.

- **Acciones sociales directas:**
  - Botón "Añadir a la Brigada": envía solicitud de amistad (cambia a "Solicitud enviada" o "Aceptar solicitud" según el estado en la base de datos).
  - Botón "Eliminar de la Brigada" (si ya sois amigos).
  - Botón "Invitar al Fuego": lanza invitación directa a partida si ambos están en el Lobby y disponibles.
  - Botón "Bloquear/Silenciar": oculta sus mensajes en el chat de cocina.

---

## 7. ESTADÍSTICAS GLOBALES Y LEADERBOARD (/stats)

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
  Viewport de Pixi.js, HUD flotante de stats de cocina. Ticket comanda de Game Over con las estadísticas del juego cuando el juego termina.

- **`/profile` - Perfil del Chef:**
  Estadísticas personales, cambio/subida de avatar (con imagen default), historial de partidas, lista de amigos y edición de datos del usuario.

- **`/profile/:username` - Perfil Público de otro Chef:**
  Vista de solo lectura con las mismas estadísticas y datos del perfil del usuario, pero sin la capacidad de edición.

- **`/stats` - Estadísticas y Leaderboard:**
  Top cocineros del servidor, ratio V/D, rachas, progresión global, tiempo jugado y estadísticas iniciales de prueba.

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

# Version 2: Text Format

```text
*KITCHEN MAYHEM / CAOS EN LA COCINA*

Juego web tipo Bomberman con tematica de cocina industrial. Los chefs compiten usando ollas a presion que sueltan vapor. El mapa tiene mesas de acero inoxidables (irrompibles) y cajas de provisiones (rompibles) que sueltan cafe espresso (velocidad), fuego (alcance de vapor) y ollas extra.

- Idea de Estetica: Dark industrial bistro (negro, gris acero, marron claro madera y acentos de fuego rojo/naranja/ambar) con vapor sutil subiendo de fondo (blur + gris transparente)
	- Texto blanco
	- Fondo negro
	- Paneles gris acero, con borde mas claro
	- Acentos rojo-anaranjado + ambar

---

_*1. PANTALLA DE ENTRADA (ENTRYPOINT /login)*_

- Control de acceso: Sin sesion activa en /api/auth/me, la web bloquea el paso y redirige aqui.
- Sin header: Pantalla limpia sin barra superior.
- Boton central: "Entrar a la Cocina / Enter the Kitchen" con aura pulsante (pulse ring naranja). Lanza el modal de autentificacion.
- Modal de autenticacion (Dialog):
	- Pestañas para alternar entre "Iniciar Sesion" y "Registro".
	- Campos de usuario y contraseña.
	- Boton inferior integrado para iniciar sesion con Google.
- Footer fijo: About Us | About the Game | About the Project | Terms of Service | Privacy Policy.

- Comprobar qué ocurre si inicias sesión con la misma cuenta en dos pestañas diferentes o si dos clientes interactúan a la vez (evitar race conditions en la UI y sincronizar estados)

---

_*2. LAYOUT GENERAL (USUARIO AUTENTICADO)*_
Aparece en todos las paginas como Home, Reglas, etc.

- Header:
	- Boton a la izquierda que abre el panel lateral (Drawer).
	- Titulo central metalico "Kitchen Mayhem".
	- Selector de idioma en pildora [ ES | EN | IT ] a la derecha, al lado del avatar.
	- Avatar en circulo, que al pulsar abre un panel dropdown con link al Perfil o Cerrar sesion (que te lleva a /login).

- Panel lateral deslizante (Left Drawer):
	1. Kitchen Lobby (ir al inicio).
	2. Estadisticas (victorias, derrotas, ratio, XP y Leaderboard).
	3. Acerca del Juego (mecanicas, tipos de bloques y catalogo de power-ups).
	4. Acerca del Proyecto (desglose de modulos tecnicos de 42 Madrid ft_transcendence).
	5. Acerca de Nosotros (tarjetas de los 4 devs: con foto, rol, GitHub y LinkedIn).

- Toasts flotantes: Avisos abajo a la derecha de amigos que se conectan/desconectan.
- Footer persistente: Mismos enlaces legales e informativos en todas las vistas (Se mueven 3 paginas al lateral izquierdo About Us, About the Game,About the Project). Se queda solo como Terms of Service | Privacy Policy

---

_*3. KITCHEN LOBBY (HOME /lobby)*_

- Montado 100% en React + Tailwind (sin inicializar Pixi.js aqui).
- Podio central:
	- Muestra al Chef en sprite/render 2D.
	- Boton "Personalizar cocina / Settings": opciones de partida (ollas iniciales, velocidad inicial, selector de mapa y valores por defecto).
	- Siluetas o tarjetas de amigos que esten en la sala de espera.
- Modos de juego:
	- Practica: 1 vs Bot para entrenar sin alterar estadisticas.
	- Multijugador: Partidas de 2 a 4 jugadores en tiempo real.
	- Espectador: Ver partidas activas en directo sin enviar comandos.
- Boton "Empezar Servicio": Lanza el emparejamiento (para el caso de Multiplayer, inicia un temporizador de 20 segundos esperando que se una entre 1 a 3 players) y entra a partida
- Dock social lateral derecho: Lista de amigos (libre, en partida, desconectado) y chat basico integrado. Se pone abajo cuando la ventana es demasiado estrecha.

---

_*4. PARTIDA (GAME VIEW & HUD /game/:id)*_

- Lienzo central: Arena de juego renderizada en Pixi.js.
- HUD superior flotante en React, supuerpuesto encima del Pixi canvas:
	- Tarjeta de jugador principal:
		- Salud (contador de vidas).
		- Olla a presion (ollas disponibles para soltar).
		- Fuego (rango de vapor en casillas/tiles).
		- Cafe espresso (nivel de velocidad).
	- Reloj central: Cuenta atras del servicio (ej. 02:45).
	- Tarjetas de rivales: Indicadores reducidos de salud de hasta 3 contrincantes.

- Boton "Abandonar Servicio": Arriba a la derecha con modal de confirmacion.
- Fin de partida (Ticket de comanda):
	- Ventana con diseño de comanda de restaurante larga y desgarrada.
	- Desglose: bloques rotos, rivales eliminados, ollas detonadas, tiempo aguantado y resultado (Victoria/Derrota).
	- Boton: "Volver al Lobby".

- Si un jugador refresca la página (F5) o sufre un microcorte. El módulo de juego en red exige gestionar desconexiones limpiamente (mostrar estado "Reconectando...", congelar el input sin crashear el canvas ni bloquear al resto de jugadores).
- Pixi.js debe tener un ciclo de vida blindado en React (app.destroy(true, { children: true }) en el retorno del useEffect). Si el jugador sale del juego al lobby y vuelve a entrar, no pueden acumularse instancias ni listeners huérfanos.

---

_*5. PERFIL DEL CHEF (/profile)*_

- Cabecera del Chef (Identidad y Edición):
	- Avatar principal en grande con borde metálico y estado en línea.
	- Botón "Cambiar foto" con subida de archivo (drag & drop con preview previa) y galería de avatares predefinidos (Chef Clásico, Sous-Chef, Maestro Sushi, etc.) con fallback automático por defecto.
	- Campo editable: Nick / Nombre de usuario (con validación en vivo de caracteres y unicidad).
	- Campo de solo lectura: Correo electrónico del chef asociado a la cuenta.

- Vitrina de Estadísticas Personales (Resumen de Servicio):
	- Partidas jugadas y ratio de victorias (W/L ratio con porcentaje).
	- Ollas detonadas.
	- Tiempo total acumulado entre fogones.

- Historial de Comandas (Match History):
	- Tabla o tarjetas de partidas recientes con paginación.
	- Cada fila muestra: Modo de juego, resultado (Victoria en verde esmeralda / Derrota en rojo quemado), rivales enfrentados, duración del servicio y fecha.
	- Enlace directo desde cada rival para consultar su perfil público.

- Gestión de Brigada (Amigos y Solicitudes):
	- Pestaña de Amigos: Lista con foto, estado en directo (disponible, en partida, desconectado) y botón rápido de eliminar.
	- Pestaña de Solicitudes: Notificaciones de peticiones de amistad pendientes (Aceptar / Rechazar).
	- Buscador integrado para encontrar a otros cocineros por nombre y enviar solicitud.

---

_*6. PERFIL PÚBLICO DE OTRO CHEF (/profile/:username)*_

- Puntos de acceso:
	- Accesible haciendo clic en el avatar o nick de cualquier usuario desde el Leaderboard (/stats), el historial de partidas o el chat del Lobby.
	- Si el usuario autenticado abre su propio enlace público (/profile/:mi_nick), la vista lo detecta y muestra un botón para "Editar mi perfil" (o redirige a /profile).
	- Si el usuario no existe en la base de datos, muestra una vista de error 404 ("Chef no encontrado en la cocina").

- Privacidad:
	- Vista de solo lectura
	- No muestra información sensible (correo y contraseñas quedan completamente ocultos por backend).

- Cabecera Pública:
	- Avatar del usuario e indicador de estado de conexión en tiempo real (Disponible, En partida, Desconectado)
	- Nombre del cocinero, fecha de ingreso a la cocina y (opcional: nivel/rango de chef)

- Estadisticas Públicas:
	- Tarjetas de estadísticas: Total de victorias, derrotas, porcentaje de efectividad (W/L ratio) y ollas detonadas.
	- Historial reciente de partidas públicas hechas por este jugador.

- Acciones sociales directas:
	- Botón "Añadir a la Brigada": envía solicitud de amistad (cambia a "Solicitud enviada" o "Aceptar solicitud" según el estado en la base de datos).
	- Botón "Eliminar de la Brigada" (si ya sois amigos).
	- Botón "Invitar al Fuego": lanza invitación directa a partida si ambos están en el Lobby y disponibles.
	- Botón "Bloquear/Silenciar": oculta sus mensajes en el chat de cocina.

---

_*7. ESTADÍSTICAS GLOBALES Y LEADERBOARD (/stats)*_

- Filtros de Clasificación:
	- Pestañas superiores para filtrar el ranking: "Top General (XP)" | "Más Victorias" | "Mejor Ratio W/L".
	- Selector temporal de muestra: "Temporada Actual" o "Histórico Total".

- Tabla del Cuadro de Honor (Leaderboard):
	- Columnas estructuradas: Puesto (#), Chef (avatar + username), Partidas Jugadas, Ratio V/D, Ollas Puestas.
	- Fila del propio usuario autenticado destacada en color ámbar/naranja con anclaje inferior si no está en las primeras posiciones.
	- Clic en cualquier usuario de la tabla redirige directamente a su perfil público `/profile/:username`.

- Métricas Globales del Restaurante (Global Counters):
	- Marcadores destacados en la parte superior:
		- Total de partidas completadas en el servidor.
		- Total de cajas de provisiones destruidas.
		- Total de ollas a presión detonadas en toda la comunidad.
		- Tiempo global de servicio acumulado.

- Semilla de Datos Inicial (Mock Seeding):
	- Precarga de cocineros de prueba con estadísticas iniciales realistas para que la clasificación y gráficos no aparezcan vacíos al levantar el proyecto limpio.
	- Los valores se recalculan e incrementan de forma reactiva al finalizar nuevas partidas multijugador.

---

_*8. PAGINAS INDEPENDIENTES DE LA WEB*_

- /login - Entrypoint / Puerta de Entrada:

Vista limpia sin navbar, boton central hero con aura, que al pulsar abre un modal de login/registro y acceso con Google.

- /lobby - Kitchen Lobby (Home):

Podio del Chef, boton de personalizar cocina (para cambiar mapa, settings iniciales), modos de juego, amigos y chat basico.

- /game/:id - Arena de Partida:

Viewport de Pixi.js, HUD flotante de stats de cocina. Ticket comanda de Game Over con las estadisticas del juego cuando el juego termina. .

- /profile - Perfil del Chef:

Estadisticas personales, cambio/subida de avatar (con imagen default), historial de partidas, lista de amigos y edicion de datos del usuario.

- /profile/:username - Perfil Publico de otro Chef:

Vista de solo lectura con las mismas estadisticas y datos del perfil del usuario, pero sin la capacidad de edición.

- /stats - Estadisticas y Leaderboard:
Top cocineros del servidor, ratio V/D, rachas, progresion global, tiempo jugado y estadisticas iniciales de prueba.

- /rules - Reglas del Juego (Manual de Cocina):
Guia didactica: como se juega, tipos de casillas/bloques (mesas de acero vs cajas de provisiones) y catalogo de power-ups (cafe, fuego, ollas).

- /about-us - Sobre Nosotros:
Tarjetas de ozamora-, brivera, raperez- y enogueir con roles (PO, PM, Tech Lead, Dev), avatares, GitHub y LinkedIn.

- /project - Sobre el Proyecto (42 Madrid):
Documentacion tecnica y checklist interactivo de modulos validados para ft_transcendence.

- /terms - Terms of Service:
Terminos de servicio requeridos por la normativa de evaluacion.

- /privacy - Privacy Policy:
Politica de privacidad y tratamiento de datos de sesion exigida por el subject.

```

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

```css
--color-fire-red: #9e0031;
--color-dark-raspberry: #8e0045;
--color-jet-black: #00122b;
--color-steel-gray: #ada8b6;
--color-antique-white: #ffeedb;

--color-slate-950: rgb(2 6 23);
--color-zinc-900: rgb(24 24 27);
--color-zinc-700: rgb(63 63 70);
--color-orange-500: rgb(249, 115, 22);
--color-ambar-500: rgb(245 158 11);

--color-white: rgb(255, 238, 219);
--color-black: rgb(10 10 20);
--color-grey: rgb(70 70 90);
--color-light-grey: rgb(170, 170, 190);
--color-red: rgb(160, 0, 50);
--color-orange: rgb(250 110 20);
--color-wood: rgb(180, 132, 84);
--color-coffee: rgb(83, 57, 39);
```
