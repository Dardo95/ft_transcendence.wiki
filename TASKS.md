# Tareas de la revisión del juego

> *Sincronizado: 2026-12-04 con `main` @ `8f0846d` y PRs abiertos (`#162`, `#177` — contados como ✅).*
>
> Notas para entender la lista:
> - "Sistema de comisiones" lo hemos leído como **sistema de colisiones**.
> - La **demo** es el juego que sale en la página de Reglas. Hoy tiene sus propias reglas copiadas y funciona distinto al juego real.

---

## 🖥️ Backend

### 1. Pasar constantes a `shared` (primero esta, el resto depende de ella)
- [ ] **Antes de empezar:** confirmar con el compañero que le parece bien.
- [ ] Juntar en `shared` todos los tiempos de espera, para poder cambiarlos rápido desde un solo sitio:
  - cuenta atrás del lobby (15 s)
  - cuenta atrás al empezar la partida (3 s)
  - margen de reconexión en partida (30 s)
  - cooldown del chat (500 ms)
  - cuánto duran las notificaciones del lobby (5 s)
  - cuánto duran los toasts
- [ ] Mover `PLAYER_HALF_SIZE` a su propio archivo en `shared` (es obligatorio). *(🟡 En progreso: `brivera` en `#151` ya hace que la demo importe `PLAYER_HALF_SIZE` 0.3 de `shared/src/overtime.ts`; falta moverlo a su archivo propio y limpiar `COLLISION_EPSILON`.)*
- [ ] Llevar a `shared` otros valores que están repetidos en front y back:
  - longitud máxima de un mensaje de chat (500)
  - número de jugadores (2–4)
  - límites y valores por defecto de los ajustes del lobby
  - longitud máxima de la contraseña (128)
  - email (254)
  - tamaño máximo del avatar
- [ ] Bug: el DTO del perfil permite usernames de hasta 64 caracteres, pero la regla es 20 (`USER-B-18`).
- [ ] Bug: la cookie de sesión dura 24 h aunque el JWT esté configurado a 7 días (`AUTH-B-18`).

### 2. Speed como nivel (1, 2, 3…)
- [x] ✅ El backend manda la velocidad como un nivel entero: empieza en 1 y suma 1 por cada powerup. El valor real que hay detrás da igual. — `ozamora-` `(PR #177, issue #170)`
- [x] ✅ Hacer lo mismo con todos los stats, para que se cuenten "de 1 en 1". — `ozamora-` `(PR #177, issues #170, #171)`

### 3. Mapas
- [x] ✅ Aceptar mapas de **cualquier tamaño**, con límite máximo `MAP_LIMITS` (`3..45` × `3..29`). Si un mapa no cumple el límite, el servidor lo rechaza al arrancar con un error claro. — `ozamora-` `(PR #177, issue #172)`
- [x] ✅ Guardar ese límite en `shared` para que el frontend lo pueda usar. — `ozamora-` `(PR #177, issue #172)`
- [x] ✅ Crear 3 mapas de ejemplo de tamaños distintos para que se note el zoom: pequeño (`13×11`), mediano (`17×13`) y grande (`21×15`). — `ozamora-` `(PR #177, issue #174)`
- [x] ✅ Que el lector de mapas acepte símbolos diferenciados para borde/muro (`#` `WALL`) y obstáculos interiores (`X` `INDESTRUCTIBLE`), y que el borde quede como en la demo. — `ozamora-` `(PR #177, issue #173)`
- [x] ✅ Corregir el nombre del map3: ahora son Classic Arena (`13×11`), Maze Arena (`17×13`) y Four Sections Arena (`21×15`). — `ozamora-` `(PR #177, issue #174)`

### 4. Lógica común para que la demo funcione igual que el juego
- [ ] Mover a `shared` el movimiento, las colisiones y las explosiones (con cadenas) para que la demo use exactamente el mismo código (`GAME-B-25`).

### 5. `.env` propio (cada uno en su máquina, no va en ningún PR)
- [ ] Que no quede ningún `changeme`: contraseña de la base de datos y credenciales de Google *(las claves sin uso de 42, GitHub y 2FA ya se eliminaron de `.env.example` por `ozamora-` en `(PR #162)`)*.
- [ ] Corregir las callback URLs: deben empezar por `https://localhost:8443/...`.

### 6. Makefile
- [x] ✅ Arreglar el **relink**: si no ha cambiado nada, `make` no vuelve a compilar ni reconstruir (`Nothing to be done for 'all'`). — `enogueir`, `ozamora-` `(PR #162, issue #161)`

---

## 🎨 Frontend

### 1. Demo igual que el juego (esperar a la tarea 4 del backend)
- [ ] La demo usa la misma física y las mismas colisiones que el juego (`GAME-F-19`, 🟡 parcial: hitbox `0.3`, mecha y niveles de velocidad alineados en `#151` y `(PR #177)`).
- [x] ✅ Bug: en la demo el powerup de speed no hace nada. — `brivera` (PR `#151`) y alineado a niveles por `ozamora-` `(PR #177)`
- [x] ✅ La demo usa un mapa compartido con el mismo parser y símbolos que el backend (`demoMap` en `shared/src/demo-map.ts`, fuera `testMap`). — `ozamora-` `(PR #177, issue #176)`

### 2. Aspecto
- [x] ✅ Hacer el player más kawaii: cabezón, ojos grandes, mofletes y cuerpo más cuadrado. — `brivera` (PR `#151`; rama activa sin PR `feat/f-game-assets`, issue `#156`, añade sprites direccionales y explosiones).
- [x] ✅ Cambiar el borde del mapa para que quede como en la demo (`TileType` unificado con `TerrainType`, `WALL` vs `INDESTRUCTIBLE`). — `ozamora-` `(PR #177, issue #175)`

### 3. HUD
- [x] ✅ Animación de **3, 2, 1, GO!** al empezar la partida y después arranca el juego (partida real, espectador y demo). — `ozamora-` `(PR #177, issue #169)`
- [x] ✅ Mostrar el speed como 1, 2, 3… (sin decimales). — `ozamora-` `(PR #177, issue #171)`
- [x] ✅ En pantalla completa, poner todos los jugadores en **una sola columna a la derecha**. — `ozamora-` (PR `#150`, issue `#148`)
- [x] ✅ Al pulsar "Abandonar partida", preguntar "¿Seguro? Sí / No". — `brivera` (PR `#151`, issue `#133`)
- [x] ✅ Ver las estadísticas de los otros jugadores: **se deja como está** *(decisión acordada)*.

### 4. Zoom y espectador
- [x] ✅ Botón para quitar el zoom y ver el mapa entero (`Zoom in / Zoom out`). — `ozamora-` (PR `#150`, issue `#149`)
- [x] ✅ Bug: el espectador no ve la barra de arriba (sin "Salir", sin pantalla completa). — `ozamora-` (PR `#150`, issue `#147`)

### 5. Mapas
- [x] ✅ Que el canvas y la cámara funcionen con mapas de cualquier tamaño (foco centrado, reencuadre dinámico y fix tras fullscreen). — `ozamora-` `(PR #177, issue #176)`
- [ ] Sacar una captura de cada mapa y ponerla en el selector del lobby (`LOBBY-F-05`, 🟡 `brivera`, issue `#156` / rama `feat/f-game-assets` sin PR; los nombres y tamaños ya están actualizados en `(PR #177)`).

### 6. Consola
- [ ] Revisar los errores y warnings en lobby, juego y reglas: carga de imágenes, avatar y sockets (`QA-04`, `brivera`).

---

## ⏸️ En espera
- [ ] **Corrección de movimiento** (que tu jugador responda al instante sin esperar al servidor, `GAME-F-27`). Se hace cuando llegue el asset.

---

## ❓ Por decidir
- [x] ✅ Tamaño máximo de los mapas: `45×29` (`MAP_LIMITS` en `@transcendence/shared`) — `ozamora-` `(PR #177, issue #172)`.

---

## Orden recomendado
1. Backend 1 (constantes en `shared`)
2. Backend 4 → Frontend 1 (demo igual que el juego)
3. Backend 2 → Frontend 3 (speed como nivel)
4. Backend 3 → Frontend 2 y 5 (mapas, borde y fotos)
5. Lo demás, en paralelo (Makefile, animación 3-2-1, zoom, HUD, consola)
