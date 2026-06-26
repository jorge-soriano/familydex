# Guía de desarrollo — FamilyDex

Instrucciones para levantar el entorno local, ejecutar tests y trabajar con la aplicación.

---

## Puertos del proyecto

| Servicio | Puerto | Notas |
|---|---|---|
| PostgreSQL (Docker) | **5434** | Evita conflictos con instalaciones locales en 5432/5433 |
| API backend | **3001** | Express + Node.js |
| Frontend Vite | **5174** | React + TypeScript |

---

## Prerequisitos

- **Docker Desktop** (con WSL2 o backend Linux)
- **Node.js ≥ 18** (recomendado via [nvm](https://github.com/nvm-sh/nvm))
  - Node 21 también funciona; evitar versiones impares en producción

---

## Primera vez — configuración completa

### 1. Clonar y preparar variables de entorno

```bash
# Backend
cd familydex-api
cp .env.example .env
# Edita .env si necesitas cambiar algo (por defecto todo está listo)

# Frontend
cd familydex-frontend
cp .env.example .env
```

### 2. Levantar PostgreSQL con Docker

```powershell
cd familydex-api
docker-compose up -d

# Verifica que arrancó correctamente
docker-compose logs postgres
```

Docker crea automáticamente la base de datos `familydex_dev`.  
El script `init-db.sh` intenta crear `familydex_test` en el primer arranque.  
Si no se crea automáticamente, créala manualmente:

```powershell
docker-compose exec postgres psql -U familydex -d familydex_dev -c "CREATE DATABASE familydex_test;"
```

### 3. Instalar dependencias

```powershell
# Backend
cd familydex-api
npm install

# Frontend
cd familydex-frontend
npm install
```

### 4. Ejecutar migraciones

```powershell
# Desde familydex-api/
npm run db:migrate       # crea tablas en familydex_dev
npm run db:migrate:test  # crea tablas en familydex_test
```

Las 10 migraciones crean: `users`, `child_profiles`, `task_series`, `tasks`,
`transactions`, `pokemon`, `caught_pokemon`, `rewards`, `reward_requests`
y la FK `transactions → reward_requests`.

---

## Arranque diario

```powershell
# Terminal 1 — API
cd familydex-api
docker-compose up -d   # si no está corriendo
npm run dev            # http://localhost:3001

# Terminal 2 — Frontend
cd familydex-frontend
npm run dev            # http://localhost:5174
```

Al arrancar, la API:
- Conecta a PostgreSQL
- Ejecuta `seedPokemon()` → inserta los 22 Pokémon si la tabla está vacía
- Arranca el cron de tareas recurrentes (medianoche)

---

## Tests

### Unit tests (sin base de datos)

```powershell
cd familydex-api
npm run test:unit
# Resultado esperado: 5 suites, 58 tests, 0 todo
```

### Integration tests (requieren Docker corriendo)

```powershell
cd familydex-api
npm run test:integration
# Cada suite: migrateDown → migrateUp → clearAll entre tests
```

Si falla con `database does not exist`:
```powershell
docker-compose exec postgres psql -U familydex -d familydex_dev -c "CREATE DATABASE familydex_test;"
npm run test:integration
```

### Todos los tests

```powershell
cd familydex-api
npm test
```

---

## Flujo manual completo — probar la app

1. **Abre** `http://localhost:5174`
2. **Crea cuenta admin**: `/register` → email + username + password (8 chars, 1 mayúscula, 1 número)
3. **Crea un hijo** via API o terminal:
   ```powershell
   # Obtén el token del login primero, luego:
   curl -X POST http://localhost:3001/api/auth/children \
     -H "Authorization: Bearer TU_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"username":"lucas","password":"pass123","displayName":"Lucas","avatarColor":"#3b82f6"}'
   ```
4. **Login como hijo**: `/login` → username (no email) + contraseña
5. **Onboarding Pokémon**: `/child/pokemon` → elige uno de los 4 starters
6. **Ciclo de tarea**:
   - Admin → `/admin/tasks` → Nueva tarea (asigna al hijo, 10 monedas, 50 XP)
   - Hijo → `/child/tasks` → "Marcar como completada"
   - Admin → `/admin/tasks` → "✓ Aprobar"
   - La BalanceBar del hijo actualiza; el Pokémon gana XP
7. **Tienda de recompensas**:
   - Admin → `/admin/rewards` → Nueva recompensa (coste 10 monedas)
   - Hijo → `/child/rewards` → Solicitar
   - Admin → `/admin/rewards` → Aprobar (deduce monedas)

---

## Referencia de comandos

```powershell
# Docker
docker-compose up -d                    # arrancar PostgreSQL
docker-compose down                     # parar (datos persistentes)
docker-compose down -v                  # parar + borrar volumen (reset total)
docker-compose logs postgres            # ver logs

# Migraciones
npm run db:migrate                      # aplicar en familydex_dev
npm run db:migrate:test                 # aplicar en familydex_test
npm run db:migrate:undo                 # deshacer TODAS en familydex_dev

# Backend
npm run dev                             # modo desarrollo (nodemon)
npm run build && npm start              # producción
npm run typecheck                       # verificar TypeScript

# Tests
npm run test:unit                       # sin base de datos
npm run test:integration                # requiere Docker
npm test                                # todos

# Frontend
npm run dev                             # http://localhost:5174
npm run build                           # build de producción en dist/
npm run typecheck                       # verificar TypeScript
```

---

## Problemas conocidos en Windows

### Error "password authentication failed" aunque las credenciales sean correctas

**Causa**: otro proceso (PostgreSQL local u otro contenedor) ocupa el mismo puerto.  
**Diagnóstico**: `netstat -ano | findstr :5434` — si hay dos PIDs distintos, hay conflicto.  
**Solución**: cambiar `ports` en `docker-compose.yml` a un puerto libre y actualizar `DB_PORT` en `.env`.

### `NODE_ENV=test` no reconocido en PowerShell

**Causa**: PowerShell no soporta la sintaxis `VAR=valor comando`.  
**Solución**: `cross-env` (ya instalado). Los scripts de `package.json` ya lo usan.

### PostgreSQL usa `scram-sha-256` y falla con Node en Windows

**Causa**: PostgreSQL 16 usa `scram-sha-256` por defecto; el driver `pg` tiene problemas con él en algunas versiones de Node en Windows.  
**Solución**: `POSTGRES_HOST_AUTH_METHOD: trust` en `docker-compose.yml` (ya configurado).

---

## Variables de entorno — backend (`.env`)

| Variable | Valor local | Descripción |
|---|---|---|
| `PORT` | `3001` | Puerto de la API |
| `NODE_ENV` | `development` | Entorno |
| `DB_HOST` | `localhost` | Host de PostgreSQL |
| `DB_PORT` | `5434` | Puerto mapeado en Docker |
| `DB_NAME` | `familydex_dev` | Base de datos de desarrollo |
| `DB_USER` | `familydex` | Usuario de PostgreSQL |
| `DB_PASSWORD` | `familydex` | Contraseña |
| `DB_NAME_TEST` | `familydex_test` | Base de datos de tests |
| `DB_SSL` | `false` | SSL (activar en producción) |
| `JWT_SECRET` | `change-me` | Secreto JWT — **cambiar en producción** |
| `JWT_EXPIRES_IN` | `7d` | Expiración del token |

## Variables de entorno — frontend (`.env`)

| Variable | Valor local | Descripción |
|---|---|---|
| `VITE_API_URL` | `http://localhost:3001/api` | URL base de la API |

---

## Producción (Supabase)

En producción el esquema es el mismo, solo cambian las variables de entorno:

```env
DB_HOST=db.XXXX.supabase.co
DB_PORT=5432
DB_NAME=postgres
DB_USER=postgres
DB_PASSWORD=tu-password-supabase
DB_SSL=true
JWT_SECRET=un-secreto-largo-y-aleatorio
```

Las migraciones se ejecutan igual: `npm run db:migrate`.
