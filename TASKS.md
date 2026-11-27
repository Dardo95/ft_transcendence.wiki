# Tareas de la revisión del juego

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
- [ ] Mover `PLAYER_HALF_SIZE` a su propio archivo en `shared` (es obligatorio). La demo usa 0.4 y el juego 0.3.
- [ ] Llevar a `shared` otros valores que están repetidos en front y back:
  - longitud máxima de un mensaje de chat (500)
  - número de jugadores (2–4)
  - límites y valores por defecto de los ajustes del lobby
  - longitud máxima de la contraseña (128)
  - email (254)
  - tamaño máximo del avatar
- [ ] Bug: el DTO del perfil permite usernames de hasta 64 caracteres, pero la regla es 20.
- [ ] Bug: la cookie de sesión dura 24 h aunque el JWT esté configurado a 7 días.

### 2. Speed como nivel (1, 2, 3…)
- [ ] El backend manda la velocidad como un nivel entero: empieza en 1 y suma 1 por cada powerup. El valor real que hay detrás da igual.
- [ ] Hacer lo mismo con todos los stats, para que se cuenten "de 1 en 1".

### 3. Mapas
- [ ] Aceptar mapas de **cualquier tamaño**, con un límite máximo que está **por decidir** (ancho × alto). Si un mapa no cumple el límite, el servidor lo rechaza al arrancar con un error claro.
- [ ] Guardar ese límite en `shared` para que el frontend lo pueda usar.
- [ ] Crear 3 mapas de ejemplo de tamaños distintos para que se note el zoom: pequeño, mediano y grande. Ahora mismo los 3 miden 13×11.
- [ ] Que el lector de mapas acepte un símbolo nuevo para el borde, y que el borde quede como en la demo.
- [ ] Corregir el nombre del map3: dice "maze" y en realidad es una arena vacía.

### 4. Lógica común para que la demo funcione igual que el juego
- [ ] Mover a `shared` el movimiento, las colisiones y las explosiones (con cadenas) para que la demo use exactamente el mismo código.

### 5. `.env` propio (cada uno en su máquina, no va en ningún PR)
- [ ] Que no quede ningún `changeme`: contraseña de la base de datos, claves de 42 y claves de GitHub.
- [ ] Corregir las callback URLs: deben empezar por `https://localhost:8443/...`.

### 6. Makefile
- [ ] Arreglar el **relink**: si no ha cambiado nada, `make` no debe volver a compilar ni reconstruir. Ejecutar `make` dos veces seguidas y comprobar que la segunda no hace nada.

---

## 🎨 Frontend

### 1. Demo igual que el juego (esperar a la tarea 4 del backend)
- [ ] La demo usa la misma física y las mismas colisiones que el juego.
- [ ] Bug: en la demo el powerup de speed no hace nada.
- [ ] La demo usa un mapa real en vez del mapa de prueba.

### 2. Aspecto
- [ ] Hacer el player más kawaii: cabezón, ojos grandes, mofletes y cuerpo más cuadrado. Son 4 PNG de 64×64.
- [ ] Cambiar el borde del mapa para que quede como en la demo (usa el símbolo nuevo del backend).

### 3. HUD
- [ ] Animación de **3, 2, 1** al empezar la partida y después arranca el juego. El backend ya espera 3 s; el frontend solo tiene que mostrarlo.
- [ ] Mostrar el speed como 1, 2, 3… (sin decimales).
- [ ] En pantalla completa, poner todos los jugadores en **una sola columna a la derecha**.
- [ ] Al pulsar "Abandonar partida", preguntar "¿Seguro? Sí / No".
- [ ] Ver las estadísticas de los otros jugadores: **se deja como está**.

### 4. Zoom y espectador
- [ ] Botón para quitar el zoom y ver el mapa entero.
- [ ] Bug: el espectador no ve la barra de arriba (sin "Salir", sin pantalla completa).

### 5. Mapas
- [ ] Que el canvas y la cámara funcionen con mapas de cualquier tamaño. Ahora el canvas tiene un tamaño fijo, sacado del mapa de prueba.
- [ ] Sacar una captura de cada mapa y ponerla en el selector del lobby. Ahora los 3 muestran la misma imagen.

### 6. Consola
- [ ] Revisar los errores y warnings en lobby, juego y reglas: carga de imágenes, avatar y sockets.

---

## ⏸️ En espera
- [ ] **Corrección de movimiento** (que tu jugador responda al instante sin esperar al servidor). Se hace cuando llegue el asset.

---

## ❓ Por decidir
- [ ] Tamaño máximo de los mapas.

---

## Orden recomendado
1. Backend 1 (constantes en `shared`)
2. Backend 4 → Frontend 1 (demo igual que el juego)
3. Backend 2 → Frontend 3 (speed como nivel)
4. Backend 3 → Frontend 2 y 5 (mapas, borde y fotos)
5. Lo demás, en paralelo (Makefile, animación 3-2-1, zoom, HUD, consola)
