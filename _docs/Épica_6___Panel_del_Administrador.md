# Épica 6 — Panel del Administrador

---

## HU-29 · Dashboard principal
*Como admin, quiero ver un resumen del estado de la familia al entrar, para tener una visión rápida de todo.*

- Muestra por cada hijo: nombre, saldo de monedas, XP total, Pokémon activo y número de tareas pendientes de revisión
- Indicador destacado del total de tareas en estado `inReview`
- Indicador de solicitudes de recompensa pendientes de aprobar
- Acceso directo a las secciones principales desde el dashboard

---

## HU-30 · Gestión de hijos
*Como admin, quiero ver y gestionar los perfiles de mis hijos desde un único lugar.*

- Lista de hijos con: nombre, username, saldo, XP y Pokémon activo
- Acceso al detalle de cada hijo (historial, tareas, solicitudes, colección Pokémon)
- Posibilidad de editar displayName y password de un hijo
- Posibilidad de desactivar temporalmente la cuenta de un hijo sin eliminarla

---

## HU-31 · Vista detalle de hijo
*Como admin, quiero ver toda la información de un hijo concreto, para gestionar su actividad en detalle.*

- Muestra saldo actual, XP total, Pokémon activo con su nivel y colección completa
- Lista de tareas filtrables por estado
- Historial de transacciones
- Solicitudes de recompensa activas e históricas

---

## HU-32 · Notificaciones de acción pendiente
*Como admin, quiero saber cuándo hay acciones que requieren mi intervención, para no perderme nada.*

- Indicador visual en la navegación cuando hay tareas en estado `inReview`
- Indicador visual cuando hay solicitudes de recompensa en estado `pending`
- Los indicadores se actualizan al recargar en MVP (tiempo real fuera del MVP)

---

## HU-33 · Ver colección Pokémon de un hijo
*Como admin, quiero ver la colección Pokémon de un hijo, para conocer su progreso en el juego.*

- Muestra todos los Pokémon atrapados por el hijo con su nivel actual y si está activo
- Muestra cuántos Pokémon puede tener en total y cuántas capturas tiene pendientes
- Solo lectura; el admin no puede modificar la colección
