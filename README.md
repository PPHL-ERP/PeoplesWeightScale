<p align="center"><a href="https://peoplespoultry.com/" target="_blank"><img src="https://peoplespoultry.com/storage/logo/peoples-poultry.svg" width="400" alt="Logo"></a></p>

# Peoples WeighHub

Weight-scale management system for the Peoples Poultry group: vehicle weighing
transactions, customer/vendor/material masters, camera image capture, printed
invoices/receipts, dashboards, and the reporting pieces inherited from the
Peoples ERP backend.

## Stack

| Component | Version |
| --- | --- |
| PHP | 8.5 (Laravel 13 supports 8.3 - 8.6) |
| Laravel | 13.x |
| Database | PostgreSQL 16 (MySQL is configured but dashboard SQL uses PostgreSQL `TO_CHAR`) |
| API auth | `tymon/jwt-auth` 2.3 |
| Image handling | `intervention/image` 4 + `intervention/image-laravel` 4 |
| PDF | `barryvdh/laravel-dompdf` 3 |
| Frontend | Blade + Vite 8 / `laravel-vite-plugin` 3 |
| Tests | PHPUnit 12 |

## Requirements

- PHP 8.5 with `gd`, `mbstring`, `pdo_pgsql` (or `pdo_mysql`), `zip`,
  `bcmath`, `curl`, `xml`
- Composer 2
- Node current LTS (Vite 8 needs Node 20.19+ or 22.12+)

## Local development with Docker

The repository ships a ready-to-run stack (`Dockerfile`, `docker-compose.yml`).

```bash
docker compose up -d --build
docker compose exec -T app php artisan migrate:fresh --seed --force
docker compose exec -T app php artisan storage:link
```

- App: <http://localhost:8034> (`php artisan serve` on PHP 8.5)
- PostgreSQL: `localhost:5444` (`pphl_scale` / `pphl` / `pphl_local_secret`)
- App service: `pphl-scale-app`, database service: `pphl-scale-db`
- Logs: `docker compose logs -f app`
- Stop: `docker compose down` (add `-v` to drop the database volume)

See [docs/LOCAL_DOCKER.md](docs/LOCAL_DOCKER.md) for environment variables,
restoring a `pg_dump` backup, and troubleshooting.

## Environment

Copy `.env.example` to `.env`, then set `APP_KEY`, `DB_*` and `JWT_SECRET`
(`php artisan key:generate`, `php artisan jwt:secret --force`). The Docker
compose file passes `DB_HOST=db` to the app service.

## Authentication

- Mobile/API clients authenticate at `POST /api/v1/auth/login` and send
  `Authorization: Bearer <token>` to protected routes. See
  [docs/mobile-api-v1.md](docs/mobile-api-v1.md).
- The web UI uses `WebAuthController`: when `APP_ENV=local` it authenticates
  against the local `users` table (JWT stored in the session) and otherwise
  proxies credentials to the configured production auth API.

## Database backup / restore

`pg_dump` custom-format backups can be restored into the compose database:

```bash
docker cp backup.sql pphl-scale-db:/tmp/backup.sql
'CREATE DATABASE "restored_db" OWNER pphl;' | docker exec -i pphl-scale-db psql -U pphl -d postgres
docker exec pphl-scale-db pg_restore -U pphl -d restored_db --no-owner --no-privileges /tmp/backup.sql
```

Then point `DB_DATABASE` in `.env` at the restored database and recreate the
app container (`docker compose up -d --force-recreate app`) so the new env
value is picked up.

## Tests

```bash
docker compose exec -T app php artisan test
```

## Quick Access

Every dashboard page includes a right-side Quick Access drawer with shortcuts
to the main weighbridge tasks (dashboard, weight table, transactions, new
weighing, customers, vendors, materials, pending) and a Weight Search panel
that searches transactions by text, customer or material. See
[docs/QUICK_ACCESS.md](docs/QUICK_ACCESS.md).

## Documentation

- [docs/mobile-api-v1.md](docs/mobile-api-v1.md) - mobile API contract
- [docs/LOCAL_DOCKER.md](docs/LOCAL_DOCKER.md) - local Docker stack, restore, troubleshooting
- [docs/QUICK_ACCESS.md](docs/QUICK_ACCESS.md) - dashboard Quick Access drawer and search endpoint
- [docs/UPGRADE_LARAVEL_13.md](docs/UPGRADE_LARAVEL_13.md) - Laravel 13 / PHP 8.5 upgrade notes
