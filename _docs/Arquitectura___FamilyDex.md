# Arquitectura — FamilyDex

## Patrón general
Arquitectura en capas simple: routes → controllers → services → models (Sequelize).

---

## Estructura del proyecto backend

```
familyquest-api/
  src/
    config/
      database.ts       ← configuración Sequelize + conexión PostgreSQL
      jwt.ts            ← configuración JWT
    models/
      index.ts          ← inicialización Sequelize y asociaciones
      user.model.ts
      childProfile.model.ts
      task.model.ts
      taskSeries.model.ts
      transaction.model.ts
      reward.model.ts
      rewardRequest.model.ts
      pokemon.model.ts
      caughtPokemon.model.ts
    services/
      auth.service.ts
      task.service.ts
      economy.service.ts
      pokemon.service.ts
      reward.service.ts
    controllers/
      auth.controller.ts
      task.controller.ts
      economy.controller.ts
      pokemon.controller.ts
      reward.controller.ts
    routes/
      auth.routes.ts
      task.routes.ts
      economy.routes.ts
      pokemon.routes.ts
      reward.routes.ts
      index.ts          ← agrega todas las rutas bajo /api
    middlewares/
      auth.middleware.ts          ← verifica JWT y extrae claims
      familyIsolation.middleware.ts  ← verifica que el recurso pertenece al familyId del JWT
      errorHandler.middleware.ts  ← manejo global de errores
    seeders/
      pokemon.seeder.ts           ← catálogo de Pokémon con cadenas de evolución
    app.ts              ← configuración Express, middlewares, rutas
    server.ts           ← arranque del servidor
  tests/
    unit/               ← tests de servicios con mocks de modelos
    integration/        ← tests de endpoints con Supertest + BD de test
  .env
  package.json
  tsconfig.json
```

---

## Capas y responsabilidades

**Routes** — define los endpoints y aplica middlewares de autenticación/autorización. No contiene lógica.

**Controllers** — recibe la request, valida los datos de entrada, llama al servicio correspondiente y devuelve la response HTTP. No contiene lógica de negocio.

**Services** — contiene toda la lógica de negocio. Llama a los modelos Sequelize directamente. Es lo que se testea en tests unitarios.

**Models** — definición de tablas Sequelize con tipos TypeScript, validaciones y asociaciones.

---

## Flujo de una petición

```
HTTP Request
  → auth.middleware       (verifica JWT)
  → familyIsolation.middleware  (verifica familyId)
  → Controller            (valida input, delega)
  → Service               (lógica de negocio)
  → Sequelize Model       (acceso a datos)
  → PostgreSQL
  ← JSON response
```

---

## Modelos — detalle

**User**
- id, familyId, username, email, passwordHash, role (admin/child), isActive, createdAt

**ChildProfile**
- id, userId, coins, xp, displayName, avatarColor

**Task**
- id, assignedTo, seriesId, title, description, type, coinsReward, xpReward, status, dueDate, createdAt

**TaskSeries**
- id, familyId, frequency, daysOfWeek, isActive

**Transaction**
- id, childId, taskId, rewardRequestId, type, coinsDelta, xpDelta, description, createdAt

**Reward**
- id, familyId, name, description, coinCost, isActive, createdAt

**RewardRequest**
- id, childId, rewardId, status, rejectionReason, coinsReserved, createdAt

**Pokemon**
- id, pokedexNumber, name, type1, type2, pokedexDescription, evolutionChainId, evolutionOrder, evolvesToPokedexNumber, evolvesAtLevel, evolutionTrigger, unlockXp

**CaughtPokemon**
- id, childId, pokemonId, isActive, pokemonXp, caughtAt

---

## Services — detalle

**authService**
- `registerAdmin(data)` → crea User con role=admin + Family; devuelve JWT
- `createChild(data, adminId)` → crea User con role=child vinculado al familyId del admin
- `login(data)` → valida credenciales con bcrypt; devuelve JWT con claims userId, role, familyId

**taskService**
- `createTask(data)` → crea Task (y TaskSeries si es recurrente)
- `editTask(id, data, applyToSeries)` → edita instancia o serie completa
- `deleteTask(id, deleteSeries)`
- `completeTask(id, childId)` → Task pasa a InReview
- `approveTask(id)` → llama a `economyService.addCoinsAndXp()`; Task pasa a Approved
- `rejectTask(id, reason)` → Task vuelve a Pending

**economyService**
- `addCoinsAndXp(childId, coins, xp, description)` → actualiza ChildProfile + registra Transaction; llama a `pokemonService.addXpToActive(childId, xp)`
- `applyPenalty(childId, amount, reason)` → descuenta monedas (mínimo 0); XP nunca se toca
- `getBalance(childId)` → coins, xp, maxPokemon (floor(xp/5000)), caughtCount, pendingCaptures
- `getHistory(childId, filters)` → lista paginada de Transactions

**pokemonService**
- `chooseInitial(childId, pokemonId)` → crea CaughtPokemon activo; solo en onboarding
- `setActive(childId, pokemonId)`
- `addXpToActive(childId, xp)` → suma xp al CaughtPokemon activo; recalcula nivel (`floor(pokemonXp^(1/3))`); si nivel >= evolvesAtLevel llama a `evolve()`
- `evolve(childId, caughtPokemonId)` → crea nuevo CaughtPokemon con el Pokémon evolucionado heredando pokemonXp; devuelve notificación con narrativa según evolutionTrigger
- `getAvailableToCapture(childId)` → Pokémon con unlockXp <= xp del hijo que el hijo no tenga
- `capture(childId, pokemonId)` → verifica capturas pendientes; crea CaughtPokemon con pokemonXp=0, isActive=false
- `getCollection(childId)` → lista completa de CaughtPokemon con datos del Pokémon

**rewardService**
- `createReward(data)` / `editReward(id, data)` / `setActive(id, active)`
- `requestReward(childId, rewardId)` → verifica saldo, reserva monedas, crea RewardRequest en Pending
- `approveRequest(id)` → deduce monedas reservadas, registra Transaction
- `rejectRequest(id, reason)` → devuelve monedas reservadas

---

## Endpoints

**Auth** (`/api/auth`)
- `POST /register` · `POST /children` · `POST /login` · `POST /logout`

**Tasks** (`/api/tasks`)
- `GET /` · `POST /` · `PUT /:id` · `DELETE /:id`
- `POST /:id/complete` · `POST /:id/approve` · `POST /:id/reject`

**Economy** (`/api/economy`)
- `GET /balance` · `GET /transactions` · `POST /penalty`

**Pokemon** (`/api/pokemon`)
- `POST /choose-initial` · `GET /` · `GET /available` · `POST /capture` · `PUT /active`

**Rewards** (`/api/rewards`)
- `GET /` · `POST /` · `PUT /:id` · `PATCH /:id/status`
- `POST /requests` · `GET /requests` · `POST /requests/:id/approve` · `POST /requests/:id/reject`

---

## Middlewares

**auth.middleware** — verifica el JWT en el header Authorization; extrae y adjunta claims (userId, role, familyId) a `req.user`. Devuelve 401 si el token es inválido o inexistente.

**familyIsolation.middleware** — antes de ejecutar cualquier acción, verifica que el recurso solicitado pertenece al familyId del JWT. Devuelve 403 si no coincide.

**errorHandler.middleware** — captura todos los errores no controlados y devuelve respuestas JSON estandarizadas con código HTTP apropiado.

---

## Frontend React + TypeScript

### Estructura feature-based

```
src/
  features/
    auth/
      components/    ← LoginPage
      hooks/         ← useAuth
      api.ts
    tasks/
      components/    ← TaskList, TaskCard, TaskForm
      hooks/         ← useTasks, useTaskActions
      api.ts
    economy/
      components/    ← BalanceBar, HistoryList
      hooks/         ← useBalance, useHistory
      api.ts
    pokemon/
      components/    ← PokemonDisplay, PokemonCollection, CaptureScreen
      hooks/         ← usePokemon, usePokemonActions
      api.ts
    rewards/
      components/    ← RewardShop, RequestList
      hooks/         ← useRewards
      api.ts
    admin/
      components/    ← Dashboard, ChildDetail, TaskPanel
      hooks/         ← useAdminDashboard
      api.ts
  shared/
    components/      ← Button, Modal, Badge…
    hooks/           ← useAdminGuard, useChildGuard
    api/
      apiClient.ts   ← instancia axios con interceptor JWT
    types/
  App.tsx
  router.tsx
```

### Estado
| Tipo | Herramienta | Qué gestiona |
|---|---|---|
| Server state | React Query | Cache, loading, error, refetch |
| Global client | Zustand (auth store) | JWT, userId, role, familyId |
| Local | useState / useReducer | Formularios, toggles, UI efímera |

### Rutas
- `/login` — pública
- `/admin/*` — ProtectedRoute verifica `role === admin`
- `/child/*` — ProtectedRoute verifica `role === child`

---

## Testing

**Tests unitarios (Jest)**
- Se testean los servicios mockeando los modelos Sequelize
- Casos clave: flujo de tareas, penalización sin saldo negativo, cálculo de nivel Pokémon, evolución, capturas pendientes, reserva y devolución de monedas

**Tests de integración (Jest + Supertest)**
- Se levantan los endpoints reales contra una BD PostgreSQL de test
- Verifican el flujo HTTP completo: auth, creación de recursos, respuestas de error

---

## Decisiones registradas

| Decisión | Alternativa descartada | Motivo |
|---|---|---|
| Node.js + Express | ASP.NET Core | Mayor familiaridad, ecosistema JS unificado con frontend |
| Sequelize | Prisma / TypeORM | Ya conocido por el desarrollador |
| Capas simple (routes/controllers/services/models) | Clean Architecture | Sin boilerplate innecesario para 33 HU acotadas |
| React Query para server state | Redux Toolkit Query | Menos boilerplate, suficiente para este scope |
| JWT sin blacklist (MVP) | Refresh tokens / blacklist | Simplificación consciente documentada en HU-04 |
| RecurringTaskGenerator como cron interno (node-cron) | Servicio externo | Sin dependencias externas, suficiente para MVP |
| familyIsolation como middleware | Validación en cada controller | Un único punto de control, más seguro y mantenible |
| Sprites vía PokéAPI GitHub (Gen 5 animated) | Assets propios / fansites | Fuente estable, uso previsto, pixel art de calidad |
| XP compartida jugador + Pokémon activo | Contadores independientes | Progresión unificada, sin tercera economía |
| Nivel Pokémon con fórmula cúbica (xp^1/3) | Tabla de configuración | Sin seed extra; fiel a mecánica Pokémon original |
| Captura cada 5000 XP | Tabla de reglas separada | Simple, predecible para el niño |
| unlockXp en tabla Pokemon | Tabla de reglas separada | Autocontenido en el seed, menos joins |
