# ✅ Checklist rápida de QA (sobre `make` / Nginx)

> **Importante:** ejecutar todas las pruebas sobre el stack real de producción (`make` → `https://localhost:8443`), **no solo `make dev`**, para validar Nginx, TLS/WSS, CSP y rate limiting.
>
> Al terminar, marcar las casillas y anotar fecha + evidencia/bugs detectados en la issue o PR correspondiente.

---

## 🔧 Bloque A — `enogueir` (Infra, Seguridad, Higiene y Navegadores)

**IDs cubiertos:** `INF-05`, `QA-07`, `INF-06`, `INF-09`, `QA-04` *(auth/perfil/públicas)*, `QA-14` *(bonus navegadores extra)*.

### 1. HTTPS, cabeceras de seguridad y rate limit (`INF-05` + `QA-07`)
- [ ] **Healthcheck HTTPS:**
  ```bash
  curl -skI https://localhost:8443/api/health
  ```
  *Esperado:* `200 OK` y cabeceras `X-Content-Type-Options: nosniff`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy` y `Content-Security-Policy`.
- [ ] **WebSockets sobre WSS:** abrir `https://localhost:8443` → DevTools → *Network → WS* → verificar conexiones `wss://` en `/chat` y `/game` (sin errores de certificado ni mixed content).
- [ ] **Cookies de sesión seguras:** iniciar sesión → DevTools → *Application → Cookies* → verificar `HttpOnly`, `SameSite=Lax` y `Secure`.
- [ ] **Rate limit `429` en JSON:** lanzar ~10–15 peticiones seguidas a login/register:
  ```bash
  for i in $(seq 1 15); do
    curl -sk -o /dev/null -w "%{http_code}\n" -X POST https://localhost:8443/api/auth/login \
      -H "Content-Type: application/json" -d '{"email":"x@x.com","password":"wrong"}'
  done
  ```
  *Esperado:* devuelve `429` al superar el límite y el cuerpo es JSON válido (sin stack trace ni HTML de Nginx).
- [ ] **Validación de entradas (XSS / SQLi / vacíos):**
  - Registrar/loguear con campos vacíos o email inválido → `400` controlado.
  - Enviar `<script>alert(1)</script>` en chat global y como username/búsqueda → se renderiza como texto plano o se rechaza con `400` (nunca ejecuta JS).
  - Probar `' OR 1=1 --` en búsqueda de usuarios (`/api/users?q=...`) → respuesta normal sin error 500.
- [ ] **Cero secretos en el repo:**
  ```bash
  git grep -iE "(AIza|GOCSPX-|BEGIN PRIVATE KEY|JWT_SECRET=[a-f0-9]{16})" || echo "OK: sin secretos"
  ```

### 2. Higiene del repo y Makefile (`INF-06` + `INF-09`)
- [ ] **Un solo nombre de BD (`postgres`):**
  ```bash
  git grep -n "ft_postgres\|postgres" docker-compose.yml backend/
  ```
  *Esperado:* servicio y host consistentes (`postgres`).
- [ ] **`git status` limpio tras `make`:** ejecutar `make` y luego `git status --short` → salida vacía (`.env`, `certs/`, `node_modules/`, `dist/`, `.make/` ignorados).
- [ ] **Sin relink innecesario:** ejecutar `make` una segunda vez seguida → responde `Nothing to be done for 'all'` sin reconstruir imágenes.

### 3. Consola limpia y navegadores extra (`QA-04` + `QA-14`)
- [ ] **Consola Chrome limpia (0 errores/warnings):** recorrer `/login`, `/profile`, `/profile/<amigo>`, `/rules`, `/about-us`, `/project`, `/terms`, `/privacy` y `/ruta-inexistente` (404) con DevTools abierto → 0 errores CSP, 0 `404` inesperados de assets, 0 warnings críticos.
- [ ] **Compatibilidad extra (`QA-14`, opcional +1 pt Minor):** repetir login + lobby + Rules (demo PixiJS) + una partida de práctica en **Firefox** y/o **Edge**, anotando navegador, versión y si hubo algún ajuste visual o de WebSocket.

---

## 🎮 Bloque B — `raperez-` (Realtime, Lobby, Reconexión, Espectador y Rendimiento)

**IDs cubiertos:** `LOBBY-B-07`, `RT-08`, `RT-F-02`, `QA-06`, `QA-11`, `QA-08`, `GAME-F-09`, `QA-04` *(lobby/juego/espectador)*.

### 1. Lobby, invitaciones, F5 y reconexión de red (`LOBBY-B-07` + `RT-08` + `RT-F-02`)
*(Abrir 2 cuentas amigas en `https://localhost:8443`: ventana normal + incógnito.)*
- [ ] **Invitación y unión en 1 clic:** Usuario A invita a Usuario B (desde *Lista de amigos* o hueco vacío de *Tu Grupo*) → a B le llega en *Notificaciones* (y toast si estaba fuera del Lobby) → al aceptar, ambos aparecen en el mismo grupo y la config del host se sincroniza en vivo.
- [ ] **F5 en Lobby:** recargar con F5 siendo host o invitado → el grupo se recupera intacto dentro del margen de gracia (y si un jugador cierra pestaña definitivamente, libera su slot para el resto).
- [ ] **Desconexión y reconexión con backoff:** en DevTools → *Network → Offline* durante 5 s y volver a *Online* → el indicador del banner cambia a *Desconectado* y vuelve solo a *Conectado* sin tener que recargar.
- [ ] **Presencia en vivo:** comprobar que conectar/desconectar y entrar en partida actualiza al instante en Lobby, `/profile` y `/profile/<amigo>`.

### 2. Reconexión en mitad de partida (`QA-06`)
- [ ] Iniciar una partida privada/pública entre A y B.
- [ ] Con la partida en marcha, cortar red en la pestaña de A (DevTools *Offline* 5–10 s y volver a *Online*, o ejecutar `make restart-backend`).
- [ ] *Esperado:* aparece el overlay traducido de *Reconectando...* y, al volver antes de 30 s, recupera el tablero completo (cajas rotas, bombas, posiciones, timer) y vuelve a controlar su personaje.

### 3. Modo espectador (`QA-11`)
- [ ] Con A y B en una partida activa, entrar con una cuenta C (amiga de A) → pulsar el icono de ojo (*Espectar*) desde Lobby o `/profile`.
- [ ] *Esperado:* carga el tablero completo en tema cian, pill *En directo*, `GameTopBar` sin nombre de mapa, marcador actualizado, botones de Zoom y Fullscreen operativos, el teclado NO mueve a nadie, y al pulsar *Salir* vuelve limpio al Lobby sin afectar la partida.

### 4. Rendimiento y consola en juego (`QA-08` + `GAME-F-09` + `QA-04`)
- [ ] Abrir una partida con 4 personajes (p. ej. 4 pestañas o Práctica `1 vs 3 bots activos`) añadiendo `?debug=1` a la URL de la partida.
- [ ] Jugar hasta muerte súbita (`overtime`) / pantalla final y anotar FPS medios/mínimos (objetivo: ~60 FPS estables).
- [ ] Comprobar consola de Chrome durante Lobby, Partida, Espectador y Demo de `/rules` → 0 errores de PixiJS, assets o sockets.

---

## 🏫 Bloque C — Sesión presencial en 42 *(los 4, ≥2 PCs)*

- [ ] **`INF-16` + `QA-13`:** `git clone` limpio en carpeta vacía → `.env` propio sin `changeme` → `make` (2.º `make` → `Nothing to be done`) → login Google en `https://localhost:8443` en PC servidor → acceso por IP desde otro PC sin romper la app.
- [ ] **`QA-05`:** partida completa de 3–4 jugadores en ≥2 PCs (chat global, invitación, power-ups, overtime y victoria sin desync).
- [ ] **`QA-10`:** repaso final de `[[EVAL]]` con capturas/logs y `make -j4 allcheck` en verde.
