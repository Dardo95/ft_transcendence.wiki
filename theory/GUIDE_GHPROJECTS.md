# 📌 Guía Rápida: GitHub Projects para el Equipo

Esta guía contiene lo mínimo necesario para que el equipo se organice sin perder tiempo. Nada de configuraciones complejas: solo mover tarjetas y cerrar tareas con código.

---

## 1. El Tablero: Solo 4 Columnas

Para no complicarnos, usaremos únicamente 4 columnas en la vista **Board**:

- **Todo:** Tareas listas para ser tomadas.
- **In Progress:** Lo que estás picando **ahora mismo** (_Regla: máximo 1 tarea por persona a la vez_).
- **In Review:** Ya terminaste y abriste una Pull Request (PR) para que otro compañero la revise.
- **Done:** Aprobada, fusionada en `main` y funcionando.

---

## 2. El Flujo de Trabajo (Paso a Paso)

Cada vez que vayas a hacer algo en el proyecto:

1. **Elige una tarea** de la columna **Todo**.
2. **Ponte como Assignee** (asignado) y arrástrala a **In Progress**.
3. **Crea una rama con el número de tarea:**

```bash
git checkout main
git pull
git checkout -b feat/12-login-jwt
```

4. **Programa solo lo que pide la tarea.**
5. **Abre la Pull Request:** En la descripción de la PR escribe:

```text
Closes #12
```

(Cambia `12` por el número de tu Issue).

6. **Mueve la tarjeta a In Review:** Pide a un compañero que revise tu código.
7. **Merge:** Cuando tu compañero dé el visto bueno (Approve), se fusiona a `main` y GitHub moverá tu tarjeta a **Done** automáticamente.

---

## 3. Cómo crear un Issue útil en 1 minuto

No escribas párrafos largos. Un buen issue solo necesita:

- **Título claro:** `[Backend] Crear endpoint /api/auth/login` o `[Frontend] Montar componente GameViewport`.

- **Checklist breve:**
- [ ] Validar email y contraseña.

- [ ] Generar cookie con JWT.

- [ ] Probar en local que devuelve 200.

---

## 4. Las 3 Reglas de Oro

1. **Nunca programes sin tener tu tarjeta en _In Progress_:** Así evitamos que dos personas hagan lo mismo sin saberlo.

2. **1 Tarea = 1 Rama = 1 PR:** Nunca hagas `git push` directo a la rama `main`.

3. **Revisión obligatoria:** Todo cambio pasa por una PR aprobada por al menos otro integrante.
