# Version 1: Markdown Format

# Kitchen Mayhem / Caos en la Cocina — Documento de Diseño y Vistas

Web con un juego multijugador estilo Bomberman con tematica de cocina caotica profesional. Los avatares son chefs y la bomba es una olla a presion que libera vapor a alta presion. El mapa esta compuesto por obstaculos irrompibles (mesas de acero inoxidable) y cajas de provisiones rompibles que contienen potenciadores: cafe espresso (velocidad), fuego (alcance de vapor en tiles) y ollas extra.

Toda la aplicacion utiliza una estetica de **cocina industrial de bistro moderno**: fondos oscuros (`slate-950`), paneles gris acero (`zinc-900`), bordes metalicos cepillados (`zinc-700`) y acentos de luz calida de fogon en naranja fuego (`orange-500`) y ambar (`amber-500`). En el fondo de los menus sube un degradado sutil con efecto de vapor (`blur-md opacity-20`) para dar ambiente.


---

## 1. Pantalla de Entrada (Entrypoint)

- **Control de acceso:** Para acceder al juego hay que registrarse o iniciar sesion obligatoriamente. Si la llamada a `/api/auth/me` no confirma que la sesion esta activa o si ha expirado, la app bloquea el paso y te mantiene/redirige aqui automaticamente.

- **Diseño sin distracciones:** No tiene Header principal ni elementos superfluos de navegacion.
- **Accion principal:** En el centro destaca el logo de "KITCHEN MAYHEM" con gorro de chef y un boton central con efecto de aura pulsante (_pulse ring_ naranja) con el texto _"Entrar a la Cocina / Enter the Kitchen"_.
- **Modal de autenticacion (Dialog):** Al pulsar el boton central se abre un modal accesible con dos pestañas (_"Iniciar Sesion"_ y _"Registrarse"_), campos limpios para usuario y contraseña, y justo debajo un separador con un boton estilizado para continuar con cuenta de Google.

- **Footer:** Una barra inferior discreta y fija con enlaces obligatorios: _About Us | About the Game | About the Project | Terms of Service | Privacy Policy_.

---

## 2. Layout General (tras iniciar sesion)

- **Header superior:**
- **Izquierda:** Boton deslizante/hamburguesa que abre un panel lateral (_Sheet / Drawer_) desde la izquierda.
- **Centro:** Titulo/logo de **Kitchen Mayhem** con acabado metalico.
- **Derecha:** Selector de idioma en formato pildora (`[ ES | EN | IT ]`) con resaltado activo, y el Avatar del usuario con un punto verde de conexion (_online_) que al pulsarlo navega a su Perfil.

- **Panel lateral deslizante (Left Drawer / Sheet):**

1. **Kitchen Lobby:** Acceso directo a la pantalla principal de salas.

2. **Reglas del Juego:** Reglas de la arena, distincion de bloques y catalogo visual de power-ups (cafe, fuego, ollas).

3. **Estadisticas:** Registro de victorias/derrotas, ratio, XP y tabla de clasificacion global (Leaderboard).

4. **Sobre Nosotros:** Tarjetas de los 4 desarrolladores con sus fotos/avatares, nombres, roles (PO, PM, Tech Lead, Developer) y enlaces a GitHub y LinkedIn (`ozamora-`, `brivera`, `raperez-`, `enogueir`).

5. **Sobre el Proyecto:** Desglose transparente de los modulos tecnicos que valida la aplicacion para el proyecto _ft_transcendence_ de 42 Madrid (WebSockets, Auth JWT en cookies seguras, Docker, Prisma ORM, i18n, etc.).

- **Notificaciones globales:** Sistema flotante de _Toasts_ en la esquina inferior derecha que notifica en tiempo real eventos sociales (amigos que se conectan/desconectan o invitaciones a partida).

- **Footer persistente:** Mantiene el acceso a las paginas legales e informativas en toda la navegacion (_About Us | About the Game | About the Project | Terms of Service | Privacy Policy_).

---

## 3. Home / Kitchen Lobby

- **Entorno 100% React + Tailwind:** No monta el canvas grafico de Pixi.js aqui para mantener la navegacion ligera y reactiva.

- **Escaparate central (Podium Stage):**
- Render/sprite 2D del Chef sobre una mesa de trabajo central.
- Boton para _"Personalizar cocina"_: panel de ajustes para customizar la partida (numero de ollas iniciales, velocidad inicial, seleccion de diferentes mapas y boton para restaurar opciones por defecto).

- Siluetas o tarjetas en los laterales con los amigos que se encuentran en la misma sala de espera.

- **Selector de modos de juego:** Tres tarjetas interactivas:

1. **Practica:** Partida 1 vs 1 contra Bot para calentar sin alterar el ranking oficial.

2. **Multijugador:** Partidas en tiempo real de 2 a 4 jugadores con busqueda y asignacion de rivales.

3. **Espectador:** Modo para observar partidas activas en tiempo real sin mandar comandos de movimiento.

- **Boton Play:** Boton grande y brillante de _"Empezar Servicio"_ que inicia el emparejamiento segun el modo marcado y carga la arena.

- **Lateral social (Dock derecho):** Panel integrado con la lista de amigos (marcando estado: libre, en partida o desconectado) y un chat basico (enviar y recibir mensajes entre usuarios).

---

## 4. Pantalla de Partida (Game View & HUD)

- **Zona de juego:** Lienzo central donde se renderiza la arena con aceleracion grafica mediante Pixi.js.

- **HUD superior flotante:** Barra semitransparente con acabado de metal cepillado superpuesta sobre el lienzo:

- **Tarjeta de tu jugador principal:**
- **Salud:** Contador numerico/grafico de vidas restantes.
- **Olla a presion:** Contador de ollas simultaneas disponibles para colocar.

- **Fuego:** Nivel de alcance de la explosion de vapor (en casillas/tiles).

- **Cafe espresso:** Nivel de velocidad de movimiento del cocinero.

- **Reloj de servicio:** Cuenta atras visible de la partida (ej. `02:45`).
- **Tarjetas de rivales:** Hasta 3 tarjetas secundarias mas pequeñas con el estado de salud y eliminacion de los otros chefs.

- **Boton de abandono:** Boton en la esquina superior derecha para _"Abandonar Servicio"_ con modal de confirmacion (_"¿Seguro que quieres retirarte? Se contara como derrota"_).
- **Pantalla de Game Over (Ticket de comanda):** Al terminar la partida, aparece sobre el juego una tarjeta vertical simulando un ticket de restaurante largo y desgarrado que desglosa:
- Bloques rotos (cajas de provisiones destruidas).
- Rivales eliminados.
- Ollas detonadas.
- Tiempo aguantado en el turno.
- Resultado final destacado (Victoria / Derrota).
- Boton inferior de accion: _"Volver al Lobby"_.

---

## 5. Desglose de Paginas Necesarias por Separado

- **/login — Entrypoint / Puerta de Entrada**
- Landing sin cabecera general con el titulo principal.
- Boton central con aura pulsante (_pulse ring_).
- Modal accesible con pestañas de Iniciar Sesion y Registro.

- Boton de autenticacion federada con Google.
- Enlace permanente al footer legal.

- **/lobby — Kitchen Lobby (Home)**
- Escaparate central del Chef con boton de _"Personalizar cocina"_ (parametros de ollas, velocidad y mapas).

- Tarjetas de seleccion de modo (Practica, Multijugador, Espectador).

- Boton principal de emparejamiento _"Empezar Servicio"_.
- Barra social lateral con lista de amigos, estados en tiempo real y chat basico.

- **/game/:id — Arena de Partida**
- Viewport exclusivo de Pixi.js optimizado y sin fugas de memoria.

- HUD superior semitransparente con tarjeta del jugador (vida, ollas, fuego, cafe), temporizador y estado de rivales.
- Modal de confirmacion para abandonar la partida en curso.
- Modal de Game Over estilizado como ticket de comanda con estadisticas finales y boton de vuelta al lobby.

- **/profile — Perfil del Chef**
- Resumen de estadisticas del usuario (victorias, derrotas, porcentaje, tiempo jugado).

- Formulario de edicion de informacion personal (nombre de usuario).

- Sistema de subida de avatar personalizado con soporte de imagen default en caso de no subir archivo.

- Historial reciente de partidas disputadas.

- Gestion de la lista de amigos propios (eliminar o ver estado).

- **/stats — Estadisticas y Leaderboard**
- Tabla de clasificacion global (Top cocineros del servidor) ordenada por victorias o XP acumulada.

- Estadisticas globales de la comunidad: total de ollas detonadas, tiempo total de servicio y partidas jugadas.

- Datos por defecto para demostracion que permiten validar visualmente que los numeros cambian tras disputar partidas.

- Indicador de posicion del propio usuario resaltado en la lista.

- **/rules — Reglas del Juego (Manual de Cocina)**
- Explicacion de las mecanicas basicas de desplazamiento y colocacion de ollas a presion.

- Guia visual de tipos de casillas: suelo libre, mesas de acero inoxidable (irrompibles) y cajas de provisiones (rompibles).

- Catalogo de power-ups con sus efectos detallados: cafe espresso (+velocidad), fuego (+rango de vapor) y ollas extra (+limite simultaneo).

- **/about-us — Sobre Nosotros (El Equipo)**
- 4 tarjetas dedicadas a los integrantes del equipo: `ozamora-`, `brivera`, `raperez-` y `enogueir`.

- Asignacion de roles formales del proyecto: Product Owner, Project Manager, Technical Lead y Developer.

- Foto o avatar de cada desarrollador junto con botones directos a sus perfiles de GitHub y LinkedIn.

- **/project — Sobre el Proyecto (42 Madrid)**
- Explicacion del marco tecnico de _ft_transcendence_.

- Justificacion de la arquitectura escogida (SPA React + Vite, backend NestJS autoritativo, PostgreSQL con Prisma y proxy Nginx).

- Lista de verificacion transparente con los modulos obligatorios (14 puntos) y modulos bonus (5 puntos) implementados.

- **/terms — Terms of Service**
- Terminos de servicio redactados especificamente para la plataforma de juego.

- Cobertura de normas de uso del chat, comportamiento en partidas multijugador y condiciones del servicio exigidas por la rubrica de evaluacion.

- **/privacy — Privacy Policy**
- Politica de privacidad completa con informacion clara sobre el almacenamiento de contraseñas hasheadas (Argon2id), cookies de sesion HTTP-only y uso de datos locales.

- Requisito estricto del _Subject_ para evitar la descalificacion durante la correccion de pares.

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

--color-slate-950:rgb(2 6 23);
--color-zinc-900: rgb(24 24 27);
--color-zinc-700:rgb(63 63 70);
--color-orange-500:rgb(249, 115, 22);
--color-ambar-500:rgb(245 158 11);

--color-white: rgb(255, 238, 219);
--color-black:rgb(10 10 20);
--color-grey:rgb(70 70 90);
--color-light-grey: rgb(170, 170, 190);
--color-red: rgb(160, 0, 50);
--color-orange:rgb(250 110 20);
--color-wood: rgb(180, 132, 84);
--color-coffee: rgb(83, 57, 39);

```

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

_*1. PANTALLA DE ENTRADA (ENTRYPOINT)*_

- Control de acceso: Sin sesion activa en /api/auth/me, la web bloquea el paso y redirige aqui.
- Sin header: Pantalla limpia sin barra superior.
- Boton central: "Entrar a la Cocina / Enter the Kitchen" con aura pulsante (pulse ring naranja). Lanza el modal de autentificacion.
- Modal de autenticacion (Dialog):
	- Pestañas para alternar entre "Iniciar Sesion" y "Registro".
	- Campos de usuario y contraseña.
	- Boton inferior integrado para iniciar sesion con Google.
- Footer fijo: About Us | About the Game | About the Project | Terms of Service | Privacy Policy.

---

_*2. LAYOUT GENERAL (USUARIO AUTENTICADO)*_
Aparece en todos las paginas como Home, Reglas, etc.

- Header:
	- Boton a la izquierda que abre el panel lateral (Drawer).
	- Titulo central metalico "Kitchen Mayhem".
	- Selector de idioma en pildora [ ES | EN | IT ].
	- Avatar con punto verde online que navega al Perfil.

- Panel lateral deslizante (Left Drawer):
	1. Kitchen Lobby (ir al inicio).
	2. Reglas del Juego (mecanicas, tipos de bloques y catalogo de power-ups).
	3. Estadisticas (victorias, derrotas, ratio, XP y Leaderboard).
	4. Sobre Nosotros (tarjetas de los 4 devs: con foto, rol, GitHub y LinkedIn).
	5. Sobre el Proyecto (desglose de modulos tecnicos de 42 Madrid ft_transcendence).

- Toasts flotantes: Avisos abajo a la derecha de amigos que se conectan/desconectan.
- Footer persistente: Mismos enlaces legales e informativos en todas las vistas (Se mueven 3 paginas al lateral izquierdo About Us | About the Game | About the Project). Se queda solo como Terms of Service | Privacy Policy

---

_*3. KITCHEN LOBBY (HOME)*_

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
- Dock social lateral derecho: Lista de amigos (libre, en partida, desconectado) y chat basico integrado.

---

_*4. PARTIDA (GAME VIEW & HUD)*_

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

---

_*5. PAGINAS INDEPENDIENTES DE LA WEB*_

- /login - Entrypoint / Puerta de Entrada:

Vista limpia sin navbar, boton central hero con aura, modal de login/registro y acceso con Google.

- /lobby - Kitchen Lobby (Home):

Podio del Chef, boton de personalizar cocina, modos de juego, amigos y chat basico.

- /game/:id - Arena de Partida:

Viewport de Pixi.js, HUD flotante de stats de cocina y ticket comanda de Game Over.

- /profile - Perfil del Chef:

Estadisticas personales, cambio/subida de avatar (con imagen default), historial de partidas, lista de amigos y edicion de datos del usuario.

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