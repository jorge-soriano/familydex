# Épica 5 — Tienda de Recompensas

---

## HU-22 · Crear recompensa
*Como admin, quiero crear recompensas en la tienda, para que mis hijos puedan canjearlas con monedas.*

**Campos:** nombre (obligatorio), descripción (opcional), coste en monedas (>0), imagen (opcional), disponibilidad (activa / inactiva)

- Solo un admin autenticado puede crear recompensas
- La recompensa queda visible para todos los hijos de la familia al crearse con estado `active`
- Un coste de 0 monedas no está permitido

---

## HU-23 · Editar recompensa
*Como admin, quiero editar una recompensa existente, para ajustar su nombre, descripción o coste.*

- Se pueden editar todos los campos
- El cambio de coste no afecta a solicitudes ya realizadas

---

## HU-24 · Desactivar/activar recompensa
*Como admin, quiero desactivar una recompensa temporalmente, para que no esté disponible sin eliminarla.*

- Una recompensa inactiva no aparece en la tienda del hijo
- Las solicitudes pendientes de una recompensa recién desactivada siguen siendo procesables

---

## HU-25 · Ver tienda (hijo)
*Como hijo, quiero ver las recompensas disponibles, para saber en qué puedo gastar mis monedas.*

- Solo ve recompensas con estado `active`
- Cada recompensa muestra nombre, descripción, coste y si puede permitírsela (comparando con su saldo)
- Las recompensas no alcanzables se muestran pero visualmente diferenciadas

---

## HU-26 · Solicitar recompensa
*Como hijo, quiero solicitar una recompensa, para que mi padre la apruebe.*

- Solo puede solicitar recompensas activas con saldo suficiente
- Al solicitar, las monedas quedan reservadas (no deducidas hasta aprobación)
- La solicitud queda en estado `pending`
- No puede tener más de una solicitud pendiente de la misma recompensa simultáneamente

---

## HU-27 · Aprobar solicitud de recompensa
*Como admin, quiero aprobar una solicitud de recompensa, para concedérsela al hijo.*

- Solo solicitudes en estado `pending` pueden aprobarse
- Al aprobar → se deducen las monedas reservadas del saldo del hijo
- La solicitud pasa a estado `approved`
- Se registra la transacción en el historial con tipo `rewardRedeemed`

---

## HU-28 · Rechazar solicitud de recompensa
*Como admin, quiero rechazar una solicitud de recompensa, para denegarla si no procede.*

**Campos adicionales:** motivo (opcional)

- Solo solicitudes en estado `pending` pueden rechazarse
- Al rechazar → las monedas reservadas se devuelven al saldo del hijo
- La solicitud pasa a estado `rejected` con el motivo visible para el hijo
