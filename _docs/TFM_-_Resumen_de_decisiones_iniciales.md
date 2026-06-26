# TFM — App de gamificación familiar

## Contexto
Proyecto fin de máster de desarrollo con IA, usando metodología SDD y testing automático.

---

## Descripción general
Webapp para gestionar tareas y responsabilidades de hijos mediante gamificación con temática Pokémon. Estética inspirada en la **Gen 5 (Black & White)**: sprites animados oficiales vía PokéAPI, UI con tipografía bold y colores sólidos.

---

## Stack tecnológico
| Capa | Tecnología |
|---|---|
| Backend | Node.js + Express + TypeScript |
| Frontend | React + TypeScript |
| Base de datos | PostgreSQL |
| ORM | Sequelize |
| Auth | JWT (jsonwebtoken) + bcrypt |
| Testing backend | Jest + Supertest |
| Testing frontend | Vitest + React Testing Library |
| Sprites y datos Pokémon | PokéAPI (sprites animados Gen 5) |

---

## Usuarios y roles
- **Admin (padre/madre):** 2 usuarios. Gestionan tareas, aprueban/rechazan, administran tienda y recompensas.
- **Hijo:** 2 usuarios (~5 y ~8 años). Ven sus tareas, las completan, gestionan su colección Pokémon.
- Cada hijo tiene su espacio completamente independiente (sin ranking ni comparativas entre hermanos).

---

## Tipos de tareas
- Tareas del hogar
- Deberes / estudio
- Comportamiento
- Responsabilidades fijas (ducha, ordenar cuarto...)

Las tareas pueden ser **puntuales** o **recurrentes** (diarias/semanales).

Flujo: el hijo marca la tarea como completada → el padre aprueba o rechaza.

---

## Economía dual
### 🪙 Monedas
- Se ganan al completar tareas (cantidad configurable por tarea).
- Se gastan en la **tienda de recompensas reales**.
- Pueden perderse por mal comportamiento (el padre aplica la penalización).
- **Nunca se usan para desbloquear contenido del juego.**

### ⭐ XP (Experiencia)
- Se gana al completar tareas (cantidad configurable por tarea).
- **Solo sube, nunca baja** (no se penaliza con XP).
- Se acumula en el perfil del hijo Y en el Pokémon activo en ese momento.
- Cada 5000 XP el hijo puede capturar un nuevo Pokémon.
- La XP del Pokémon determina su nivel (`nivel = floor(pokemon_xp ^ (1/3))`) y sus evoluciones.

---

## Sistema Pokémon (gamificación)
- Al iniciar, cada hijo elige su Pokémon inicial entre 3-4 opciones (definidas en seed).
- El Pokémon activo acumula XP con cada tarea aprobada. Su nivel se calcula con progresión cúbica.
- Al alcanzar el nivel de evolución configurado, el Pokémon evoluciona automáticamente con narrativa según el tipo (piedra, amistad, nivel...).
- Cada 5000 XP del jugador se desbloquea el derecho a capturar un nuevo Pokémon.
- Los Pokémon disponibles dependen de la XP acumulada del jugador (`unlock_xp`).
- Sprites: animados Gen 5 desde `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/{id}.gif`

---

## Tienda de recompensas
- Los padres crean recompensas con un coste en monedas (ej: 30 min pantalla, salida al parque...).
- El hijo solicita una recompensa.
- El padre aprueba o deniega.

---

## Alcance MVP (TFM)
✅ Gestión de tareas (CRUD, recurrentes, aprobación)
✅ Economía dual (monedas + XP)
✅ Tienda de recompensas reales
✅ Sistema Pokémon (colección, evolución, captura)
✅ Auth con roles (Admin / Hijo)
✅ Panel de padre con vista global
✅ Historial de transacciones

---

## Fuera del MVP (mejoras futuras)
- Notificaciones push
- App móvil nativa
- Logros / badges
- Ranking entre hermanos

---

## Próximos pasos
1. ~~Definir historias de usuario~~ ✅
2. ~~Modelado de datos~~ ✅
3. ~~Diseño de arquitectura~~ ✅
4. Planificación de sprints
