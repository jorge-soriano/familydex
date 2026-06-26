# Épica 3 — Economía (Monedas y XP)

---

## HU-13 · Aplicar penalización de monedas
*Como admin, quiero penalizar a un hijo quitándole monedas, para reflejar mal comportamiento.*

**Campos:** cantidad (>0), motivo (obligatorio)

- Solo un admin puede aplicar penalizaciones
- Si la penalización supera el saldo actual → el saldo queda en 0, nunca negativo
- Se registra la transacción en el historial con tipo `Penalización` y el motivo
- La XP nunca se ve afectada por penalizaciones

---

## HU-14 · Consultar saldo y XP (hijo)
*Como hijo, quiero ver mis monedas y XP actuales, para saber cuánto tengo acumulado.*

- Muestra saldo actual de monedas y XP total acumulada
- Muestra cuántos Pokémon puede tener (`floor(xp / 5000)`) y cuántos tiene ya
- Si tiene derecho a capturar un Pokémon pendiente, muestra indicador destacado
- Visible desde cualquier pantalla del espacio hijo (ej: cabecera)

---

## HU-15 · Consultar historial de transacciones (hijo)
*Como hijo, quiero ver mi historial de monedas y XP, para entender cómo he ganado o perdido.*

- Lista cronológica con: fecha, tipo (tarea aprobada / penalización / recompensa canjeada), descripción y cantidad
- Filtrable por tipo
- Solo ve su propio historial

---

## HU-16 · Consultar historial de transacciones (admin)
*Como admin, quiero ver el historial de transacciones de mis hijos, para tener control total de la economía.*

- Vista filtrable por hijo, tipo y rango de fechas
- Incluye todas las transacciones: tareas, penalizaciones y recompensas
