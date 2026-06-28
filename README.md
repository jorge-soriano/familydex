# FamilyDex

> Gamificación familiar con temática Pokémon. Los hijos completan tareas del hogar para ganar monedas y XP, capturar Pokémon y canjear recompensas reales.

**Demo en producción → [familydex.vercel.app](https://familydex.vercel.app)**

---

## Descripción general

FamilyDex convierte las responsabilidades del hogar en una aventura Pokémon.

Los **padres** crean tareas y recompensas reales (30 min de pantalla, una salida al parque…). Los **hijos** completan tareas para ganar:

- 🪙 **Monedas** — se gastan en la tienda de recompensas reales. Pueden perderse por mal comportamiento, pero nunca se vuelven negativas.
- ⭐ **XP** — solo sube. Hace crecer al Pokémon compañero, desbloquea nuevas capturas (cada 5000 XP) y determina cuándo puede evolucionar.

La **evolución es manual**: cuando el Pokémon alcanza el nivel necesario, el niño recibe una notificación y decide cuándo evolucionar, convirtiendo el momento en un pequeño evento de celebración.

Cada hijo tiene su espacio completamente independiente: sin rankings ni comparativas entre hermanos.

---

## URLs

| Servicio | URL |
|---|---|
| **Demo (frontend)** | https://familydex.vercel.app |
| **API** | https://familydex-api.vercel.app |
| **Repositorio (este)** | https://github.com/jorge-soriano/familydex |
| **Repositorio frontend** | https://github.com/jorge-soriano/familydex-frontend |
| **Repositorio API** | https://github.com/jorge-soriano/familydex-api |
| **Slides** | https://docs.google.com/presentation/d/1SKDx9p-e200yMzga2fgRTtdLBQLQrhmRlkzdlVgTQ8g/present |
| **Vídeo** | https://drive.google.com/file/d/16PWplUsG4pnmcVgZNN1InrsAR_pwR_XY/view |

---

## Credenciales de prueba

| Usuario | Contraseña | Rol | Notas |
|---|---|---|---|
| `padre@demo.com` | `Demo1234` | Admin | Vista completa del panel de padre |
| `lucas` | `lucas123` | Child | 11 000 XP · Charmander listo para evolucionar · 2 capturas pendientes |
| `sofia` | `sofia123` | Child | 3 200 XP · Pokémon inicial por elegir |

---

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Backend | Node.js 18 + Express + TypeScript |
| ORM | Sequelize v6 |
| Base de datos | PostgreSQL 16 (Docker local · Supabase en producción) |
| Auth | JWT manual + bcryptjs |
| Frontend | React 18 + TypeScript + Vite |
| Server state | TanStack React Query |
| Global state | Zustand |
| Testing backend | Jest + Supertest |
| Testing frontend | Vitest + React Testing Library |
| Sprites Pokémon | PokéAPI — sprites Gen 5 animados (GitHub PokeAPI/sprites) |
| Deploy | Vercel (frontend + API serverless) + Supabase (PostgreSQL) |

---

## Estructura del proyecto

```
familydex/
  familydex-api/          ← Backend Node.js + Express + TypeScript
  familydex-frontend/     ← Frontend React + TypeScript + Vite
  _docs/                  ← Documentación del proyecto
```

### Backend (`familydex-api/src/`)

```
config/
  database.ts             ← Sequelize + PostgreSQL
  jwt.ts                  ← Configuración JWT
models/                   ← Definición de tablas + asociaciones con alias
  index.ts
  user.model.ts · childProfile.model.ts · task.model.ts
  taskSeries.model.ts · transaction.model.ts · reward.model.ts
  rewardRequest.model.ts · pokemon.model.ts · caughtPokemon.model.ts
services/                 ← Lógica de negocio (testeada en unitarios)
  auth.service.ts
  task.service.ts
  activity.service.ts     ← Saldo, historial, registros directos y penalizaciones
  pokemon.service.ts
  reward.service.ts
controllers/              ← Valida entrada, llama servicio, devuelve HTTP
routes/
  index.ts                ← Agrega todo bajo /api
middlewares/
  auth.middleware.ts
  familyIsolation.middleware.ts   ← Verifica familyId del JWT en cada petición
  errorHandler.middleware.ts
seeders/
  pokemon.seeder.ts       ← Catálogo de Pokémon (22 Pokémon con cadenas evolutivas)
  demo.seeder.ts          ← Datos de demo
tests/
  unit/                   ← Mocks de modelos Sequelize (5 suites, 58 tests)
  integration/            ← Supertest + BD de test real
```

### Frontend (`familydex-frontend/src/`)

```
features/
  auth/        → LoginPage, hooks, api.ts
  tasks/       → TaskList, TaskForm, flujo de aprobación
  activity/    → BalanceBar, historial, DirectRecordsForm
  pokemon/     → PokemonPage, EvolutionModal, animación CSS
  rewards/     → Tienda, solicitudes, aprobaciones
  admin/       → Dashboard, gestión de hijos, actividad
shared/
  components/
    ChildAvatar.tsx        ← Avatar circular con inicial + color del hijo
  api/
    apiClient.ts           ← Único punto HTTP (axios + interceptor JWT)
App.tsx · router.tsx
```

---

## Instalación y ejecución local

### Prerequisitos

- **Node.js ≥ 18**
- **Docker Desktop** (para PostgreSQL)

### 1. Clonar y preparar variables de entorno

```bash
git clone [URL_REPOSITORIO]
cd familydex

# Backend
cd familydex-api && cp .env.example .env

# Frontend
cd ../familydex-frontend && cp .env.example .env
```

Los valores por defecto de `.env.example` funcionan sin modificación para desarrollo local.

### 2. Levantar PostgreSQL con Docker

```bash
cd familydex-api
docker-compose up -d
```

Esto levanta PostgreSQL en el puerto **5434** (para no colisionar con instalaciones locales). La BD `familydex_dev` se crea automáticamente. Si la BD de test no se crea:

```bash
docker-compose exec postgres psql -U familydex -d familydex_dev -c "CREATE DATABASE familydex_test;"
```

### 3. Instalar dependencias y ejecutar migraciones

```bash
# Backend
cd familydex-api
npm install
npm run db:migrate        # tablas en familydex_dev
npm run db:migrate:test   # tablas en familydex_test

# Frontend
cd ../familydex-frontend
npm install
```

### 4. Sembrar datos de demo (opcional)

```bash
cd familydex-api

# El catálogo de Pokémon se inserta automáticamente al arrancar la API.
# Para tener los usuarios de demo (padre/lucas/sofia):
npx ts-node src/seeders/demo.seeder.ts
```

### 5. Arrancar

```bash
# Terminal 1 — API en http://localhost:3001
cd familydex-api && npm run dev

# Terminal 2 — Frontend en http://localhost:5174
cd familydex-frontend && npm run dev
```

---

## Funcionalidades principales

### Gestión de tareas
- Crear tareas **puntuales o recurrentes** (diarias/semanales) con recompensa configurable en monedas y XP
- Flujo de aprobación: el hijo marca la tarea → el padre aprueba o rechaza
- Habilitar/deshabilitar tareas sin eliminarlas (`isEnabled`)
- El padre puede editar una tarea suelta o toda la serie

### Economía dual (monedas + XP)
- **Monedas**: se ganan con tareas aprobadas, se gastan en recompensas, pueden reducirse por penalización (mínimo 0, nunca negativas)
- **XP**: solo sube; se acumula en el perfil del hijo y simultáneamente en el Pokémon activo
- **Registros directos**: el padre puede añadir o quitar monedas/XP manualmente con justificación (`DirectRecord`)
- Historial de transacciones completo con filtros

### Sistema Pokémon
- **Onboarding**: el hijo elige su Pokémon inicial entre los starters disponibles
- **Nivel en runtime**: `floor(pokemonXp ^ (1/3))` — sin tabla de configuración extra
- **Evolución manual**: cuando `nivel >= evolvesAtLevel`, aparece un banner y el hijo dispara la evolución. Animación CSS de 4 fases (flash blanco × 3 + fade-in del evolucionado)
- **Slots de captura**: `1 + floor(xp / 5000)`. Solo las formas base cuentan como slot (las evoluciones no penalizan al niño)
- **Captura**: solo disponible para formas base; las formas evolucionadas se obtienen evolucionando
- Colección propia por hijo con cambio de Pokémon activo

### Tienda de recompensas
- El padre crea recompensas con coste en monedas (ej: "30 min pantalla = 20 monedas")
- El hijo solicita → las monedas se **reservan** (no deducen aún) → el padre aprueba (se deducen) o rechaza (se devuelven)

### Panel de administración
- Vista global: todos los hijos, saldos, tareas pendientes de aprobación
- Detalle por hijo con historial de actividad
- Gestión completa de tareas, recompensas y registros directos

---

## Testing

```bash
# Tests unitarios (sin BD — mocks de modelos)
cd familydex-api && npm run test:unit
# 5 suites · 58 tests · 0 fallos

# Tests de integración (requieren Docker corriendo)
cd familydex-api && npm run test:integration

# Todos
cd familydex-api && npm test
```

Los tests cubren el flujo completo de tareas (Pending → InReview → Approved/Rejected), penalización sin saldo negativo, XP compartida entre hijo y Pokémon activo, que `addXpToActive` NO auto-evoluciona, que `evolveActive` lanza 404/400 en error, y que las evoluciones no consumen slot de captura.

---

## Decisiones de diseño destacadas

| Decisión | Motivo |
|---|---|
| Evolución **manual** | Mayor engagement: el niño controla el momento, la evolución se convierte en un evento |
| XP **nunca** baja | Protege la motivación a largo plazo; las penalizaciones solo afectan a monedas |
| `FamilyIsolationMiddleware` | Un único punto de seguridad en lugar de validaciones dispersas por controladores |
| Solo formas base en slots de captura | Las evoluciones no deben "penalizar" contando como capturas adicionales |
| `bcryptjs` en lugar de `bcrypt` | Compatibilidad Windows/WSL — bcrypt requiere binarios nativos |
| JWT sin blacklist | Simplificación consciente para MVP (documentada en HU-04) |
| `DirectRecord` unifica premios y penalizaciones | Un solo endpoint/tabla en lugar de lógicas separadas |

---

## Despliegue en producción

| Servicio | Plataforma | Notas |
|---|---|---|
| Frontend | Vercel | SPA con rewrite `/(.*) → /index.html` |
| Backend API | Vercel (serverless) | Entry point `api/index.ts` |
| Base de datos | Supabase (PostgreSQL) | Pooler de sesión, `DB_SSL=true` |

El backend incluye imports explícitos de `pg` y `pg-hstore` (necesarios por bundling ncc en Vercel) e inicializa las asociaciones de Sequelize antes de que llegue cualquier petición.

**node-cron está deshabilitado en producción** — Vercel es serverless y no hay proceso persistente. Las tareas recurrentes no se generan automáticamente en producción.

---

## Documentación adicional

La carpeta `_docs/` contiene:

- `Guia_de_Desarrollo.md` — entorno local, puertos, comandos de referencia
- `Resumen___Historias_de_Usuario__HU-01_a_HU-33_.md` — las 33 HU del proyecto
- `Épica_1` a `Épica_6` — detalle de cada épica
- `ERD___FamilyDex.html` — diagrama entidad-relación
- `Arquitectura___FamilyDex.md` — arquitectura detallada

---

## Licencia

Proyecto académico — TFM Máster en Desarrollo con IA.
