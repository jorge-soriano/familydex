# Épica 4 — Sistema Pokémon

---

## HU-17 · Selección de Pokémon inicial
*Como hijo, quiero elegir mi Pokémon inicial, para empezar con uno que me guste.*

- Se presenta al hijo la primera vez que accede a su espacio (onboarding)
- Se ofrecen entre 3-4 Pokémon iniciales definidos en el seed (ej: Bulbasaur, Charmander, Squirtle, Pikachu)
- Una vez elegido, queda registrado en `CaughtPokemon` con `is_active = true` y `pokemon_xp = 0`
- No se puede repetir el onboarding una vez completado

---

## HU-18 · Ver Pokémon activo
*Como hijo, quiero ver mi Pokémon activo con su estado actual, para sentir la progresión.*

- Muestra el sprite animado Gen 5 obtenido vía PokéAPI según el `pokedex_number`
- Muestra nombre, tipo(s), descripción de la Pokédex, nivel actual y XP acumulada
- Muestra barra de progreso hacia el siguiente nivel de evolución
- Si es la forma final de su cadena, muestra "Forma final"

---

## HU-19 · Evolución de Pokémon
*Como sistema, el Pokémon debe evolucionar automáticamente al alcanzar el nivel configurado.*

- El nivel del Pokémon se calcula en runtime: `nivel = floor(pokemon_xp ^ (1/3))`
- Cada vez que se suma XP al Pokémon activo, se recalcula su nivel
- Si el nivel alcanza `evolves_at_level`, `PokemonService` ejecuta la evolución:
  - Marca el `CaughtPokemon` actual como `is_active = false`
  - Crea nuevo `CaughtPokemon` con el Pokémon de `evolves_to_pokedex_number`, heredando la `pokemon_xp` acumulada y con `is_active = true`
- Si `evolution_trigger` tiene valor, se muestra narrativa específica (ej: "¡Has encontrado una Piedra Trueno!")
- Si `evolution_trigger` es null, la evolución es silenciosa salvo la notificación visual estándar
- La evolución es irreversible

---

## HU-20 · Capturar nuevo Pokémon
*Como hijo, quiero capturar un nuevo Pokémon cuando acumule suficiente XP, para ampliar mi colección.*

- El hijo tiene derecho a capturar `floor(xp_total / 5000)` Pokémon en total
- Si tiene Pokémon pendientes de capturar (derechos > Pokémon en colección), se muestra indicador en cabecera
- Al acceder a la captura, ve todos los Pokémon con `unlock_xp <= xp_total` que aún no tenga
- Elige uno y queda registrado en `CaughtPokemon` con `pokemon_xp = 0` e `is_active = false`
- La captura no cambia el Pokémon activo automáticamente

---

## HU-21 · Cambiar Pokémon activo
*Como hijo, quiero cambiar qué Pokémon tengo activo, para elegir cuál me acompaña.*

- Solo puede activar Pokémon que ya tenga en su colección (`CaughtPokemon`)
- Solo un Pokémon puede estar activo a la vez
- El cambio es inmediato y reversible
- La XP de cada Pokémon se conserva independientemente de cuál esté activo
