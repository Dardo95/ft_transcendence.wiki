# ft_transcendence: Bomberman

Plan de módulos y organización del proyecto.

## Resumen de puntuación

| Concepto                           | Puntuación |
| ---------------------------------- | ---------: |
| Puntos obligatorios                |         14 |
| Puntos bonus disponibles           |          8 |
| Puntos bonus efectivos como máximo |          5 |
| Puntuación final máxima            |         19 |
| Margen de seguridad de bonus       |          3 |

## Módulos obligatorios

| Módulo                                              | Tipo  | Puntos |
| --------------------------------------------------- | ----- | -----: |
| Juego web completo (Bomberman)                      | Mayor |      2 |
| Jugadores remotos                                   | Mayor |      2 |
| Multiplayer de 3 o más jugadores                    | Mayor |      2 |
| Interacción entre usuarios: chat, perfiles y amigos | Mayor |      2 |
| Frameworks frontend y backend                       | Mayor |      2 |
| Gestión estándar de usuarios                        | Mayor |      2 |
| Sistema de torneos                                  | Menor |      1 |
| Personalización del juego                           | Menor |      1 |
| **Subtotal**                                        |       | **14** |

## Módulos bonus

| Módulo                                            | Tipo  |    Puntos |
| ------------------------------------------------- | ----- | --------: |
| ORM (Prisma)                                      | Menor |         1 |
| Estadísticas e historial de partidas              | Menor |         1 |
| Gamificación: experiencia, logros y clasificación | Menor |         1 |
| Modo espectador                                   | Menor |         1 |
| OAuth 2.0: inicio de sesión con 42 o GitHub       | Menor |         1 |
| Autenticación de dos factores (2FA)               | Menor |         1 |
| Oponente controlado por IA                        | Mayor |         2 |
| **Disponibles / efectivos**                       |       | **8 / 5** |

## Stack técnico

| Área          | Tecnología           | Uso                                         |
| ------------- | -------------------- | ------------------------------------------- |
| Frontend      | React + Tailwind CSS | Interfaz del juego y lobby                  |
| Backend       | NestJS               | API REST y WebSockets                       |
| Tiempo real   | Socket.io            | Motor del juego online                      |
| Base de datos | PostgreSQL + Prisma  | ORM; módulo bonus de 1 punto                |
| Contenedores  | Docker Compose       | Levantar todos los servicios con un comando |
| Autenticación | JWT + bcrypt         | Autenticación, OAuth 42/GitHub y 2FA        |

## Roles del equipo

### Persona 1: Tech Lead y Backend/Infra

- Docker Compose.
- Arquitectura NestJS.
- API REST.
- WebSockets.
- Base de datos.
- Esquema Prisma.

### Persona 2: Product Owner y Game Engine

- Gestión del backlog y prioridades.
- Motor de Bomberman en canvas.
- Movimiento.
- Bombas.
- Explosiones.
- Colisiones.
- Power-ups.
- Torneos.

### Persona 3: Desarrollador Frontend/UX

- Interfaz completa.
- Lobby.
- Sala de espera.
- Perfiles.
- Clasificación.
- Chat e interacción entre usuarios.
- Diseño responsive.
- Privacy Policy.
- Terms of Service.

### Persona 4: Project Manager y Auth/Users

- GitHub Issues.
- Milestones.
- Reuniones.
- Autenticación: registro, login y JWT.
- Perfiles.
- Avatares.
- Amigos.
- Estadísticas.
- Historial de partidas.
- Gamificación.

## Fases de desarrollo

### 1. Infraestructura base

- Configurar Docker Compose con frontend, backend y PostgreSQL comunicándose.
- Crear una base común para que todo el equipo trabaje en local.
- Duración estimada: 2-3 días.

### 2. Autenticación y usuarios

- Implementar registro.
- Implementar login.
- Implementar JWT.
- Hashear contraseñas.
- Esta fase es una dependencia del resto del proyecto.
- Duración estimada: 1 semana.

### 3. Motor del juego

- Implementar Bomberman en canvas.
- Integrar Socket.io.
- Implementar movimiento, bombas, explosiones y colisiones.
- Es la fase con mayor riesgo técnico, por lo que debe abordarse pronto.
- Duración estimada: 2-3 semanas.

### 4. Lobby y sala de espera

- Crear partidas.
- Unirse a partidas.
- Mostrar la lista de jugadores.
- Utilizar Socket.io ya configurado.
- Duración estimada: 1 semana.

### 5. Módulos sociales

- Chat.
- Amigos.
- Perfiles.
- Avatares.
- OAuth.
- 2FA.
- Esta fase se apoya en la autenticación y WebSockets ya implementados.
- Duración estimada: 1 semana.

### 6. Módulos gaming y bonus

- Torneos.
- Personalización.
- Estadísticas.
- Gamificación.
- Modo espectador.
- Oponente controlado por IA.
- Duración estimada: 1-2 semanas.

### 7. Pulido final y README

- Ejecutar tests.
- Añadir Privacy Policy.
- Añadir Terms of Service.
- Completar el README con todos los apartados requeridos.
- La documentación y los apartados obligatorios son necesarios para evitar el rechazo del proyecto.
- Duración estimada: 1 semana.

## Puntuación final

| Componente                   | Puntos |
| ---------------------------- | -----: |
| Obligatorio                  |     14 |
| Bonus efectivo               |      5 |
| **Total máximo**             | **19** |
| Margen de seguridad de bonus |      3 |
