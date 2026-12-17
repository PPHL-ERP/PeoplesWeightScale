# Local Docker environment

The project runs on PHP 8.5 with PostgreSQL 16 through a two-service compose
stack. Everything is bind-mounted from the repository root, so code changes are
picked up without rebuilding the image.

## Services and ports

| Service | Container | Host port | Notes |
| --- | --- | --- | --- |
| `app` | `pphl-scale-app` | `8034` -> `8000` | `php artisan serve`, PHP 8.5 CLI |
| `db` | `pphl-scale-db` | `5444` -> `5432` | PostgreSQL 16, named volume `pphl_scale_db` |

The image installs `gd`, `pdo_pgsql`, `pdo_mysql`, `pdo_sqlite`, `mbstring`,
`zip`, `bcmath`, `curl`, `xml` and Composer 2.

## First run

```bash
docker compose up -d --build
docker compose exec -T app php artisan jwt:secret --force
docker compose exec -T app php artisan migrate:fresh --seed --force
docker compose exec -T app php artisan storage:link
```

Open <http://localhost:8034>. The database holds seeded countries, divisions,
districts and upazilas only; application data comes from a backup or manual
entry.

## Environment variables

`.env` (gitignored) is loaded by both compose and Laravel:

```dotenv
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8034

DB_CONNECTION=pgsql
DB_HOST=db
DB_PORT=5432
DB_DATABASE=pphl_scale
DB_USERNAME=pphl
DB_PASSWORD=pphl_local_secret

SESSION_DRIVER=file
CACHE_DRIVER=file
QUEUE_CONNECTION=sync
```

Compose also sets `DB_HOST=db` for the app service. If you change
`DB_DATABASE`, recreate the app container (`docker compose up -d
--force-recreate app`) rather than only restarting it, because container-level
environment values are fixed at creation.

## Restoring a pg_dump backup

```bash
docker cp scale-backup.sql pphl-scale-db:/tmp/scale.sql
docker exec pphl-scale-db psql -U pphl -d postgres -c \
  'DROP DATABASE IF EXISTS "target_db" WITH (FORCE);'
'CREATE DATABASE "target_db" OWNER pphl;' | docker exec -i pphl-scale-db psql -U pphl -d postgres
docker exec pphl-scale-db pg_restore -U pphl -d target_db \
  --no-owner --no-privileges /tmp/scale.sql
```

Because the dump may contain its own `CREATE DATABASE`, create the target
database first and restore without `-C`. Use the quoted database name exactly
as it appears in `pg_dump -l` (PostgreSQL folds unquoted names to lowercase).

Then set `DB_DATABASE=target_db` in `.env` and recreate the app service.

## Useful commands

```bash
docker compose ps
docker compose logs -f app
docker compose exec -T app php artisan route:list
docker compose exec -T app php artisan test
docker compose down            # stop
docker compose down -v         # stop and drop the database volume
```

## Troubleshooting

- **Login fails with a DB connection refused on `127.0.0.1`**: `php artisan
  serve` reads `.env` for its child process. Set `DB_HOST=db` in `.env`, not
  only in compose.
- **`storage:link` says the link already exists**: `public/storage` may be a
  real directory in the checkout; uploaded files are served from it directly.
- **Port already in use**: change the host side of the `8034:8000` mapping in
  `docker-compose.yml` (workspace reservation list is in
  `SERVER_COMMANDS.md`).
