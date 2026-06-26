# Épica 2 — Gestión de Tareas

---

## HU-05 · Crear tarea
*Como admin, quiero crear tareas asignadas a un hijo, para definir sus responsabilidades.*

**Campos:** título (obligatorio), descripción (opcional), tipo (hogar / deberes / comportamiento / responsabilidad fija), monedas (≥0), XP (≥0), frecuencia (puntual / diaria / semanal), día(s) de la semana si es semanal, hijo asignado

- Solo un admin autenticado puede crear tareas
- Las tareas recurrentes generan instancias automáticamente según su frecuencia (via node-cron)
- Una tarea puntual tiene fecha límite opcional
- La tarea queda en estado `pending` al crearse

---

## HU-06 · Editar tarea
*Como admin, quiero editar una tarea existente, para corregir o ajustar sus parámetros.*

- Se pueden editar todos los campos excepto el hijo asignado
- Si la tarea es recurrente, el admin elige si el cambio aplica solo a la instancia actual o a todas las futuras
- No se pueden editar tareas en estado `approved` o `rejected`

---

## HU-07 · Eliminar tarea
*Como admin, quiero eliminar una tarea, para retirarla si ya no es relevante.*

- Si la tarea es recurrente, el admin elige si elimina solo la instancia actual o la serie completa
- Las tareas ya aprobadas no se eliminan, se archivan
- El historial de transacciones no se ve afectado

---

## HU-08 · Ver lista de tareas (hijo)
*Como hijo, quiero ver mis tareas pendientes, para saber qué tengo que hacer.*

- Solo ve sus propias tareas
- Las tareas se muestran agrupadas por estado: Pendientes / En revisión / Completadas / Rechazadas
- Cada tarea muestra título, tipo, monedas y XP que otorga
- Las tareas recurrentes muestran su frecuencia

---

## HU-09 · Marcar tarea como completada (hijo)
*Como hijo, quiero marcar una tarea como completada, para que mi padre la revise.*

- Solo puede completar tareas en estado `pending` asignadas a él
- La tarea pasa a estado `inReview`
- El admin recibe indicación visual de tareas pendientes de revisión

---

## HU-10 · Aprobar tarea
*Como admin, quiero aprobar una tarea completada, para recompensar al hijo.*

- Solo tareas en estado `inReview` pueden aprobarse
- Al aprobar → se suman las monedas y XP configurados al perfil del hijo; la XP también se suma al Pokémon activo del hijo en ese momento
- La tarea pasa a estado `approved`
- Se registra la transacción en el historial

---

## HU-11 · Rechazar tarea
*Como admin, quiero rechazar una tarea completada, para indicar que no se ha hecho correctamente.*

**Campos adicionales:** motivo del rechazo (opcional)

- Solo tareas en estado `inReview` pueden rechazarse
- La tarea vuelve a estado `pending` con el motivo visible para el hijo
- No se otorgan monedas ni XP
- Si era recurrente, la instancia queda rechazada sin afectar a las siguientes

---

## HU-12 · Ver panel de tareas (admin)
*Como admin, quiero ver todas las tareas de mis hijos, para tener una visión global.*

- Vista filtrable por hijo, estado y tipo
- Indicador destacado de tareas en estado `inReview`
- Acceso rápido a aprobar/rechazar desde el panel
