# Session Handoff — FamilyDex

Estado del proyecto al cierre de sesión. Actualizar al final de cada sesión de trabajo.

**Última actualización:** 2026-06-04

---

## URLs de producción

| Servicio | URL |
|---|---|
| Frontend | https://familydex.vercel.app |
| Backend API | https://familydex-api.vercel.app |
| Base de datos | Supabase (PostgreSQL, pooler `aws-0-eu-west-1`) |

---

## Estado general

La aplicación está **desplegada en producción y demostrable**. Las 6 épicas (33 HU) están implementadas. La sesión previa se centró en UI/UX y evolución manual. La sesión actual desplegó la app en Vercel + Supabase.

---

## Trabajo completado en esta sesión

### Despliegue en producción (sesión 2026-06-04)
- **Supabase**: BD PostgreSQL configurada. Migraciones ejecutadas con `--env production` (SSL). Seeders corregidos para ejecución standalone (`dotenv/config` + `require.main === module`).
- **Vercel backend** (`familydex-api`): entry point `api/index.ts` con imports explícitos de `pg`, `pg-hstore` y `../src/models` (necesarios por bundling ncc).
- **Vercel frontend** (`familydex-frontend`): `vercel.json` con rewrite SPA (`/(.*) → /index.html`).
- **`VITE_API_URL`** debe incluir `/api`: `https://familydex-api.vercel.app/api`.

---

### UI/UX — TaskForm
- `Hijos (uno o varios)`: etiqueta en `<p>` con span inline, igual que `DirectRecordsForm` (fix: `styles.label` tenía `flex-direction:column` que apilaba el texto)
- Botones reordenados: **izquierda** = Eliminar | **derecha** = Cancelar + Guardar
- `Deshabilitar` → switch visual verde/gris como campo "Estado" (no botón; se aplica al guardar)

### UI — Actividad
- Pestaña "Registros" eliminada de `AdminMissionsPage` (Tareas)
- `DirectRecordsForm` integrado en `AdminActivityPage` como modal con botón "+ Nuevo registro" al nivel de los filtros (patrón consistente con TaskPanel)

### Bugs corregidos — Sistema Pokémon
1. **Slots de captura incorrectos**: `CaughtPokemon.count` contaba evoluciones como capturas. Fix: filtrar por `evolutionOrder IS NULL OR evolutionOrder = 1` con `as: 'pokemon'` (alias obligatorio de Sequelize). Afectaba a `pokemon.service.ts` Y `activity.service.ts` (getBalance → pendingCaptures).
2. **`evolvesFrom` inexistente**: se usó un campo que no existe en el modelo Pokemon. El campo correcto es `evolutionOrder`.
3. **Alias de asociación omitido**: `CaughtPokemon.count({ include: [{ model: Pokemon }] })` lanza `EagerLoadingError` sin `as: 'pokemon'`.

### Feature — Evolución manual (HU-19 modificada)
- `addXpToActive` ya no auto-evoluciona. Solo actualiza XP.
- `getActivePokemon` devuelve `readyToEvolve: boolean`.
- Nuevo endpoint `POST /api/pokemon/active/evolve`.
- **Frontend**: banner amber en `PokemonPage` + chip morado en `BalanceBar` (siempre visible al acceder).
- `EvolutionModal`: animación CSS 4 fases (idle → flashing → revealing → done). Flash sobre el Pokémon original, fade-in del evolucionado.
- **Bug crítico corregido**: `active.pokemon` re-evaluaba en cada render. React Query invalida caché durante `mutateAsync()`, causando que `p.name` pasara a ser el Pokémon ya evolucionado. Fix: `const [originalPokemon] = useState(active.pokemon)` congela el dato al montar.

### Demo seeder
- Lucas: Charmander activo con `pokemonXp: 11000` (antes tenía Charmeleon ya evolucionado con 5832 XP). Ahora `readyToEvolve: true` desde el primer login.

### Otros
- Favicon Pokéball SVG + título "FamilyDex" en `index.html`
- Tests unitarios añadidos: `addXpToActive` no auto-evoluciona, `evolveActive` lanza 404/400, `pendingCaptures` ignora evoluciones, `CaughtPokemon.count` se llama con `as: 'pokemon'`
- Test de integración de regresión: evolución no consume slot de captura

---

## Archivos modificados en esta sesión

### Backend (`familydex-api`)
| Archivo | Cambio |
|---|---|
| `src/services/pokemon.service.ts` | `addXpToActive` sin auto-evolución; `getActivePokemon` + `readyToEvolve`; nuevo `evolveActive()`; slots de captura filtran evoluciones |
| `src/services/activity.service.ts` | `getBalance` filtra evoluciones al contar; `addCoinsAndXp` simplificado |
| `src/controllers/pokemon.controller.ts` | Nuevo handler `evolveActive` |
| `src/routes/pokemon.routes.ts` | Nueva ruta `POST /active/evolve` |
| `src/seeders/demo.seeder.ts` | Lucas: Charmander activo pokemonXp=11000 (sin Charmeleon) |
| `tests/unit/pokemon.service.test.ts` | Tests addXpToActive, evolveActive |
| `tests/unit/activity.service.test.ts` | Tests pendingCaptures con evoluciones |
| `tests/integration/pokemon.test.ts` | Test regresión slots de captura |

### Frontend (`familydex-frontend`)
| Archivo | Cambio |
|---|---|
| `src/features/tasks/components/TaskForm.tsx` | Switch Estado, label Hijos, orden botones |
| `src/features/activity/components/AdminActivityPage.tsx` | Botón + modal "Nuevo registro" |
| `src/features/activity/components/DirectRecordsForm.tsx` | Prop `onClose` |
| `src/features/admin/components/AdminMissionsPage.tsx` | Elimina pestaña Registros |
| `src/features/activity/components/BalanceBar.tsx` | Chip evolución pendiente |
| `src/features/pokemon/api.ts` | `readyToEvolve` en ActivePokemonResult; `evolveActive()` |
| `src/features/pokemon/hooks/usePokemon.ts` | `useEvolveActive()` |
| `src/features/pokemon/evolution.css` | Keyframes `evo-flash`, `evo-fade-in` |
| `src/features/pokemon/components/EvolutionModal.tsx` | NUEVO — modal con animación |
| `src/features/pokemon/components/PokemonPage.tsx` | Banner evolución; monta EvolutionModal |
| `public/favicon.svg` | NUEVO — Pokéball SVG |
| `index.html` | Título "FamilyDex", favicon.svg |

---

## Decisiones tomadas en esta sesión

| Decisión | Motivo |
|---|---|
| Evolución manual (no automática) | Más engagement; el niño decide el momento |
| `readyToEvolve` como campo computed (sin migración) | No necesita nueva columna en BD |
| Congelar `active.pokemon` en `useState` al montar EvolutionModal | Evita race condition con React Query cache invalidation |
| Solo formas base cuentan como slot de captura | Las evoluciones no deben "penalizar" contando doble |
| Demo: Lucas tiene Charmander listo para evolucionar | Permite demostrar la feature desde el primer login |
| Eliminar pestaña Registros de Tareas | Registros va con Actividad (más coherente semánticamente) |

---

## Bugs conocidos / pendientes

- Los tests de integración requieren la BD `familydex_test` activa (Docker corriendo). En entornos sin BD, fallan con `password authentication failed`.
- La animación CSS usa `transition` en inline styles — funciona en Chrome/Safari pero puede tener lag en Firefox con GIFs grandes.

---

## Tareas pendientes recomendadas

### Alta prioridad
- [ ] **Tests de integración para evolución manual**: `POST /api/pokemon/active/evolve` con éxito, con Pokémon no listo (400), sin Pokémon activo (404)
- [ ] **Notificación al padre** cuando un hijo evoluciona un Pokémon (panel admin, similar a bandeja de tareas)

### Media prioridad
- [ ] **Página de detalle de hijo** en panel admin (HU-32): ver sus Pokémon, historial, tareas
- [ ] **Vista móvil**: probar en viewport < 375px; algunos layouts pueden romperse
- [ ] **Límite de recompensas por hijo**: actualmente un hijo puede solicitar múltiples veces la misma recompensa

### Baja prioridad / nice to have
- [ ] **Sonido de evolución**: Web Audio API con tono ascendente durante el flash
- [ ] **Animación de captura**: efecto Pokéball al capturar un Pokémon
- [ ] **Tooltip en BalanceBar**: expandir el chip de evolución para mostrar nivel actual vs nivel requerido
- [x] ~~**Supabase deploy**: conectar la BD de producción~~ ✓ hecho

---

## Comandos útiles

```bash
# Levantar entorno completo
cd familydex-api && docker-compose up -d
cd familydex-api && npm run dev        # API en :3001
cd familydex-frontend && npm run dev   # Frontend en :5174

# Re-sembrar demo (borra datos de usuario, mantiene catálogo Pokémon)
cd familydex-api && npx ts-node src/seeders/demo.seeder.ts

# Tests unitarios
cd familydex-api && npm test -- --testPathPattern="unit" --no-coverage

# Tests de integración (requiere Docker)
cd familydex-api && npm test -- --testPathPattern="integration" --no-coverage

# Type-check ambos proyectos
cd familydex-api && npx tsc --noEmit
cd familydex-frontend && npx tsc --noEmit

# Crear nueva migración
cd familydex-api && npx sequelize-cli migration:generate --name nombre-descriptivo

# Ver logs de la BD
cd familydex-api && docker-compose logs postgres
```

---

## Credenciales de demo

| Usuario | Contraseña | Rol | Notas |
|---|---|---|---|
| padre@demo.com | Demo1234 | Admin | Botón de autologin en /login |
| lucas | lucas123 | Child | 11000 XP, Charmander listo para evolucionar, 2 capturas pendientes |
| sofia | sofia123 | Child | 3200 XP, Pikachu nivel 14 |

---

## Puertos

| Servicio | Puerto |
|---|---|
| PostgreSQL (Docker) | **5434** |
| API backend | **3001** |
| Frontend Vite | **5174** |
