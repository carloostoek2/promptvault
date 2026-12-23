# PromptVault en contenedores Docker

Estado verificado: **2026-12-19**. Producción corre en contenedores Docker en el host local; Railway está detenido como respaldo frío.

- Repo: `/home/ubuntu/repos/promptvault` (rama `main`).
- Stack y fuente de verdad: `/home/ubuntu/stacks/promptvault/` (`compose.yaml`).
- Reglas operativas obligatorias: `/home/ubuntu/stacks/AGENTS.md`.

## 1. Estado actual

| Aspecto | Estado al 2026-12-19 |
| --- | --- |
| Contenedores | `promptvault-app` y `promptvault-postgres` en ejecución y `healthy` |
| Imagen de la app en ejecución | `promptvault-app:20261215-6bfdd2a` (tag versionado; el compose usa `promptvault-app:${IMAGE_TAG:-local}`) |
| Exposición pública | `https://vault.srtak.ink` vía `cloudflared-edge` |
| Datos | Restaurados desde Railway el 2026-12-14: 4 tablas, 82 filas, `prompts=67` |
| Servicio de migración | No existe; la app inicializa el esquema al arrancar |
| Backups automáticos | Activos (`bot-backups.timer` y `bot-restore-test.timer`) |
| Railway | Deployment detenido y auto-deploy desactivado; no es el entorno actual |

## 2. Servicios, contenedores y límites

| Servicio | Contenedor | Imagen | Rol | Límites (RAM/CPU/PIDs) | Puertos | Healthcheck |
| --- | --- | --- | --- | --- | --- | --- |
| `postgres` | `promptvault-postgres` | `ghcr.io/railwayapp-templates/postgres-ssl@sha256:503144c9...` (fijada por digest en `base-images.txt`) | PostgreSQL con TLS | `256m` / `0.5` / `128` | `5432/tcp` solo en la red interna; sin publicación en el host | `pg_isready -U $POSTGRES_USER -d $POSTGRES_DB` cada 10 s (timeout 5 s, 5 reintentos, `start_period` 10 s) |
| `app` | `promptvault-app` | `promptvault-app:${IMAGE_TAG:-local}` (build desde el repo con el `Dockerfile` del stack) | Node.js/Express (`node server.js`) | `192m` / `0.5` / `256` | `127.0.0.1:8091 -> 8091/tcp` | `fetch('http://127.0.0.1:8091/')` cada 15 s (timeout 5 s, 5 reintentos, `start_period` 15 s) |

Detalles relevantes de `compose.yaml`:

- Ambos servicios usan `restart: unless-stopped`, `no-new-privileges:true` y logging `json-file` rotado (10 MB × 3 archivos).
- `postgres` usa `env_file: .env`, `PGDATA=/var/lib/postgresql/data/pgdata`, `POSTGRES_PASSWORD_FILE=/run/secrets/postgres_password` y arranca con `shared_buffers=64MB`, `work_mem=4MB` y `max_connections=40` (imagen `postgres-ssl` porque `server.js` exige SSL).
- `app` usa `env_file: app.env`, `init: true`, `entrypoint /usr/local/bin/entrypoint.sh` (montado read-only desde `./entrypoint.sh`), `command: node server.js` y espera a que `postgres` esté `healthy` (`depends_on`).
- El `Dockerfile` del stack construye desde `/home/ubuntu/repos/promptvault` sobre `node:20-alpine` fijado por digest, ejecuta `npm ci --omit=dev`, corre como usuario `app` (UID/GID 1000) y expone el puerto 8091.
- Las imágenes base y sus digests están en `/home/ubuntu/stacks/base-images.txt`. No se usa `:latest`.

## 3. Redes y exposición pública

- Red interna propia: `promptvault_net` (`bridge`). Solo `postgres` y `app` están en ella; `postgres` nunca se conecta a la red pública.
- Red externa compartida: `edge`. El servicio `app` se une con el alias `promptvault`.
- Exposición pública: `https://vault.srtak.ink` → `cloudflared-edge` (stack `edge`) → `http://promptvault:8091`.
- Publicación local: solo `127.0.0.1:8091` en el host; nunca `0.0.0.0`.
- No toques `cloudflared-edge` ni el stack `edge` fuera de operaciones de lectura (`stackctl list`, `stackctl ps edge`).

## 4. Datos, volumen y esquema

- Volumen Docker con nombre: `pgdata`, montado en `/var/lib/postgresql/data` del contenedor `promptvault-postgres`.
- Datos restaurados desde Railway el 2026-12-14: **4 tablas, 82 filas, `prompts=67`** (manifiesto: `prompts=67`, `workflows=4`, `workflow_nodes=11`, `prompt_relation_suggestions=0`).
- Dumps y manifiesto del corte: `/home/ubuntu/backups/railway-2026-12-14/` (`promptvault.sql`, `promptvault-final.sql`, `promptvault-final-manifest.json`).
- No hay servicio `migrate`: `server.js` ejecuta `initDB()` al arrancar y crea de forma idempotente `prompts`, `workflows` y `workflow_nodes`, el índice GIN `idx_prompts_attributes_image` (con `CREATE INDEX CONCURRENTLY IF NOT EXISTS`), la columna `image` si falta y el índice `idx_workflow_nodes_prompt_id`. Si la inicialización falla, el proceso sale con código 1 y el contenedor reinicia según `restart: unless-stopped`.
- `server.js` activa SSL siempre que `DATABASE_URL` está definida (`ssl: { rejectUnauthorized: false }`); por eso producción usa la imagen `postgres-ssl`.

## 5. Secretos y configuración (sin valores)

- Directorio `/home/ubuntu/stacks/promptvault/secrets/` con permisos `700` y archivos `600`. Se monta en `/run/secrets` como Docker Compose secrets:

| Secreto | Quién lo consume | Uso |
| --- | --- | --- |
| `postgres_password` | `postgres` | `POSTGRES_PASSWORD_FILE=/run/secrets/postgres_password` |
| `DATABASE_URL` | `app` | `entrypoint.sh` lo lee y lo exporta; `server.js` lo usa para conectarse |
| `AI_API_KEY` | `app` | `entrypoint.sh` lo lee y lo exporta |
| `EMBEDDING_API_KEY` | `app` | `entrypoint.sh` lo lee y lo exporta |
| `OPENAI_API_KEY` | `app` | `entrypoint.sh` lo lee y lo exporta |

- `entrypoint.sh` recorre `AI_API_KEY`, `EMBEDDING_API_KEY`, `OPENAI_API_KEY` y `DATABASE_URL`, lee cada archivo de `/run/secrets` y lo exporta al entorno; si un archivo no es legible, escribe un aviso a `stderr` y continúa.
- `server.js` actualmente solo lee `DATABASE_URL` y `PORT`; las tres variables de IA quedan exportadas pero no se consumen en el código del servidor.
- `/home/ubuntu/stacks/promptvault/.env` (usado por `postgres` con `env_file`) y `app.env` (usado por `app` con `env_file`) contienen solo configuración no sensible y no se versionan en git.
- **Regla:** nunca leas, imprimas, copies ni cites el contenido de `.env`, `app.env` o `secrets/*`, ni lo incluyas en reportes, logs, commits o prompts externos.

## 6. Operación diaria

Usa el wrapper seguro `/home/ubuntu/stacks/scripts/stackctl` (rutas fijas y `sg docker -c` interno). En sesiones sin el grupo `docker` activo, usa `sg docker -c '...'` o el propio `stackctl`.

```bash
# Ver stacks y estado
/home/ubuntu/stacks/scripts/stackctl list
/home/ubuntu/stacks/scripts/stackctl ps promptvault
/home/ubuntu/stacks/scripts/stackctl health promptvault

# Logs (sin volcar secretos)
/home/ubuntu/stacks/scripts/stackctl logs promptvault app
/home/ubuntu/stacks/scripts/stackctl logs promptvault postgres
```

- `stackctl health promptvault` valida estado y healthcheck de `promptvault-postgres` y `promptvault-app`.
- `restart`, `up` y `stop` son operaciones mutantes: requieren confirmación interactiva o `--yes` y, en producción, aprobación explícita antes de ejecutarlas.
- `stackctl` rechaza `down`, `down -v`, `rm`, `--remove-orphans`, flags desconocidos y servicios no declarados; no ejecuta `exec`, `run`, `build`, `pull`, `push`, `prune` ni `kill`.

## 7. Desarrollo local (npm) vs producción en contenedores

| Aspecto | Desarrollo local (npm) | Producción (contenedores) |
| --- | --- | --- |
| Ejecución | `npm install` y `npm start` (o `npm run dev` con `node --watch`) | `docker compose up -d` desde `/home/ubuntu/stacks/promptvault`; build con `Dockerfile` del stack |
| Runtime | Node.js >= 18 del host | `node:20-alpine` fijado por digest, `npm ci --omit=dev`, usuario `app` (UID/GID 1000) |
| Puerto | Por defecto `3000` (`PORT` sin definir) | 8091 dentro del contenedor, publicado solo en `127.0.0.1:8091` |
| Base de datos | PostgreSQL local accesible vía `DATABASE_URL` | `promptvault-postgres` en `promptvault_net`, volumen `pgdata`, TLS obligatorio |
| Secretos | Variables de entorno locales | Docker secrets en `/run/secrets`, exportados por `entrypoint.sh` |
| Configuración | `.env` local o variables del shell | `.env` y `app.env` del stack (solo configuración no sensible) |

Notas para desarrollo:

- `server.js` activa SSL siempre que `DATABASE_URL` está definida, así que tu PostgreSQL local debe aceptar TLS; la imagen `postgres-ssl` de producción sí lo hace.
- El repo solo define `scripts.start` y `scripts.dev` en `package.json`; no hay lint, typecheck, tests ni build en npm.

## 8. Despliegue

### 8.1 Despliegue manual versionado

```bash
/home/ubuntu/stacks/scripts/deploy.sh promptvault [--tag <version>] [--skip-build] [--dry-run]
```

- Requiere aprobación explícita antes de ejecutarlo contra producción.
- Sin `--tag`, usa `YYYYMMDD-<shortsha>` (fecha UTC + `git rev-parse --short HEAD` de `/home/ubuntu/repos/promptvault`). `--skip-build` exige que la imagen `<repo>:<tag>` ya exista; `--dry-run` solo muestra el plan.
- Flujo: verifica salud previa, respalda solo la DB de `promptvault` con `backup-databases.sh --stack promptvault`, construye con `IMAGE_TAG=<tag> docker compose build`, levanta con `IMAGE_TAG=<tag> docker compose up -d` (nunca `down`/`down -v`), espera `healthy`, ejecuta smoke tests locales y guarda el tag en `/home/ubuntu/stacks/promptvault/.last_successful_tag` (`600`).
- Smoke tests de `promptvault`: `GET http://127.0.0.1:8091/` debe responder 200 y `GET /api/prompts` debe devolver un `total` numérico `>= 1` (el script no fija el valor 67; los datos actuales tienen 67 prompts).
- Al terminar con éxito también actualiza la etiqueta `:local`. Logs sin secretos en `/home/ubuntu/backups/deploy/deploy-promptvault-*.log` (directorio `700`, archivo `600`). Retención: últimas 3 etiquetas versionadas del repo más `:local`, `:latest` y la última sana; nunca `docker image prune -a` global.

### 8.2 Auto-deploy en push

Un push a `main` en `carloostoek2/promptvault` dispara:

1. Webhook de GitHub (ID `726418087`) hacia `https://admon.srtak.ink/listener/github/action/autodeploy/__ANY__`.
2. La Action `autodeploy` de Komodo llama a `/home/ubuntu/stacks/scripts/autodeploy.sh promptvault <sha>`.
3. `autodeploy.sh` toma un candado global (`flock`), verifica que el repo local esté en `main` y sin cambios sin commit en archivos versionados, ejecuta `git fetch` + `git merge --ff-only` (nunca `reset --hard` ni `force`) y corre `deploy.sh promptvault`. Si el `HEAD` ya se desplegó en la corrida anterior, omite el build duplicado.
4. El resultado se avisa por Telegram.

Consideraciones:

- Si hay cambios locales sin commit en archivos versionados (`ALLOW_DIRTY=""` en `/home/ubuntu/stacks/scripts/autodeploy.conf`), el autodeploy **aborta sin tocar producción** y avisa por Telegram. Deja el repo limpio antes de un push.
- Para pausar el auto-deploy de este stack, edita `ENABLED_STACKS` en `/home/ubuntu/stacks/scripts/autodeploy.conf` y quita `promptvault`.
- **Cada cambio se commitea en su propia rama desde `dev` y entra por PR a `dev`**; llega a `main` con el PR de release `dev` → `main`, y ese merge dispara autodeploy en producción. Deja el repo limpio antes de empujar y no reescribas historia publicada (ver `/home/ubuntu/stacks/FLUJO_RAMAS.md`).

### 8.3 Rollback

- La última versión sana queda en `/home/ubuntu/stacks/promptvault/.last_successful_tag` (`600`). Si build, `up`, healthcheck o smoke falla, `deploy.sh` restaura automáticamente la imagen anterior con `IMAGE_TAG=<tag_anterior> docker compose up -d` y vuelve a validar salud y smoke.
- Si no existe tag anterior, el script falla y deja el stack como esté.
- El rollback de imagen no revierte cambios ya escritos en la base de datos ni en el volumen `pgdata`; `promptvault` no tiene migraciones one-shot, pero `initDB()` pudo haber aplicado cambios de esquema antes de un fallo.

## 9. Respaldos y restauración

- Automáticos (systemd `--user`, linger activo):
  - `bot-backups.timer` → `bot-backups.service`: diario **03:30 UTC** (`Persistent=true`, `RandomizedDelaySec=5m`). Ejecuta `/home/ubuntu/stacks/scripts/backup-databases.sh` (cubre `promotkimi`, `promptvault`, `lucienbot`, `tg-calendar` y `dianav2`).
  - `bot-restore-test.timer` → `bot-restore-test.service`: semanal, **domingo 04:30 UTC** (`Persistent=true`, `RandomizedDelaySec=10m`). Ejecuta `/home/ubuntu/stacks/scripts/restore-test.sh`.
- `backup-databases.sh` ejecuta `pg_dump --no-owner --no-privileges` dentro de cada `*-postgres`, leyendo `/run/secrets/postgres_password` dentro del contenedor. Genera `/home/ubuntu/backups/scheduled/<stack>-YYYYmmddTHHMMSSZ.sql.gz` (`600`), valida `gzip -t` y tamaño mínimo, y usa retención de 14 días por defecto (`--retention-days`). Log en `/home/ubuntu/backups/scheduled/backup.log` (`600`).
  - Solo `promptvault`: `/home/ubuntu/stacks/scripts/backup-databases.sh --stack promptvault`.
- `restore-test.sh` toma el dump más reciente de los cinco stacks (o dumps indicados), levanta un Postgres temporal aislado (`--network none`, volumen temporal, contraseña aleatoria no impresa) con la imagen fijada por digest, restaura, valida tablas y filas, limpia siempre y sale con `0` solo si los cinco stacks restauran bien.
- Antes de cambios manuales, crea un respaldo `pre-ajuste` en `/home/ubuntu/backups/pre-ajuste-<fecha>/promptvault/` siguiendo el procedimiento operativo y verifica que termine correctamente. Nunca borres ni muevas respaldos sin aprobación explícita.
- Restauración manual de `promptvault` (procedimiento destructivo; requiere aprobación explícita, respaldo previo y detener solo `app`, no `postgres`):

```bash
cd /home/ubuntu/stacks/promptvault
sg docker -c 'docker compose stop app'
gunzip -c /home/ubuntu/backups/scheduled/promptvault-<timestamp>.sql.gz | \
  docker compose exec -T postgres sh -c 'PGPASSWORD="$(cat /run/secrets/postgres_password)" exec psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
sg docker -c 'docker compose up -d app'
```

  En una sesión sin el grupo `docker` activo, ejecuta todo el pipeline dentro de `sg docker -c '...'`. Después verifica con `stackctl ps promptvault`, `stackctl health promptvault` y `restore-test.sh`. Referencia: `/home/ubuntu/repos/MIGRACION_RAILWAY_RUNBOOK.md`.

## 10. Validaciones

```bash
/home/ubuntu/stacks/scripts/check-all.sh
```

Para `promptvault` ejecuta:

- `docker compose config -q` sobre `/home/ubuntu/stacks/promptvault/compose.yaml`.
- Verificación de permisos de `secrets/` (`700`) y archivos (`600`).
- `node --check server.js`.
- `SKIP` explícito de lint/typecheck/tests/build porque `package.json` solo define `start` y `dev`.

Salida con líneas `[PASS|FAIL|SKIP]` por check y resumen por proyecto; código de salida `0` si no hay `FAIL`, `1` si alguno falla. No oculta fallos, no toca contenedores en ejecución y no lee `.env`/`secrets/`.

## 11. Seguridad y prohibiciones

- **Secretos:** nunca leas, imprimas, copies, registres ni cites valores de `secrets/*`, `.env` o `app.env`; no los pases por argumentos de `docker`/`docker compose` ni a servicios externos. Los secretos solo entran por `secrets/` y `*_FILE` / `/run/secrets`.
- **Prohibido:** `docker compose down`, `docker compose down -v`, `docker volume rm`, `docker rm -f`, `docker system prune`, `docker image prune -a` global, borrar volúmenes, bases, respaldos o archivos de datos.
- **No toques** `cloudflared-edge`, el stack `edge` (fuera de `list`/`ps` de solo lectura) ni otros stacks fuera del alcance.
- **Mutaciones:** desplegar, reconstruir, reiniciar, detener o restaurar producción requiere aprobación explícita; primero inspecciona y propone. Detener o reiniciar contenedores es mutante.
- **Git:** cada cambio se commitea y se pushea a su rama desde `dev` y entra por PR a `dev` (Conventional Commits); el merge del PR de release `dev` → `main` dispara autodeploy en producción, así que deja el repo limpio antes de empujar. Flujo completo en `/home/ubuntu/stacks/FLUJO_RAMAS.md`.
- **Docker y privilegios:** usa `stackctl` o `sg docker -c '...'`; no montes `/var/run/docker.sock`, no uses contenedores privilegiados ni comandos destructivos (`rm -rf`, `kill`, `docker exec` arbitrario).
- **Imágenes:** fijadas por digest en `/home/ubuntu/stacks/base-images.txt`; nunca `:latest`.
- **Validaciones:** no instales paquetes pesados ni modifiques lockfiles para correr checks; usa `check-all.sh` y las herramientas existentes.

## 12. Historial Railway (respaldo frío)

- El corte a Docker se completó el **2026-12-14**. El deployment de Railway `4df96737-2953-4675-bdfa-3048e1dac53e` quedó detenido (`deploymentStopped=true`).
- El **2026-12-15** se desactivó el auto-deploy de Railway. Un push de ese día había levantado el deployment `27e95266-361f-40f1-bdd2-70d6376adc8b`, que también se detuvo.
- Railway **no es el entorno actual**; se conserva como respaldo frío sin borrar bases ni variables. Los IDs de rollback y el procedimiento de reactivación están en `/home/ubuntu/repos/MIGRACION_RAILWAY_RUNBOOK.md`.
- Dumps y manifiesto del corte: `/home/ubuntu/backups/railway-2026-12-14/`.

## 13. Referencias

- `/home/ubuntu/stacks/AGENTS.md` — reglas operativas y de seguridad del host.
- `/home/ubuntu/stacks/promptvault/compose.yaml` — fuente de verdad del stack.
- `/home/ubuntu/stacks/promptvault/Dockerfile` y `entrypoint.sh` — build e inyección de secretos.
- `/home/ubuntu/stacks/base-images.txt` — imágenes fijadas por digest.
- `/home/ubuntu/stacks/scripts/README.md` — uso de `stackctl`, `deploy.sh`, `check-all.sh`, `backup-databases.sh` y `restore-test.sh`.
- `/home/ubuntu/stacks/komodo/README.md` — auto-deploy por push, Action `autodeploy` y alertas.
- `/home/ubuntu/repos/MIGRACION_RAILWAY_RUNBOOK.md` — corte Railway → Docker, respaldos, restauración y rollback.
- `/home/ubuntu/repos/MIGRACION_SEGUNDA_OLA_RUNBOOK.md` — segunda ola de migración (otros stacks).
- `/home/ubuntu/backups/railway-2026-12-14/promptvault-final-manifest.json` — conteos y sha256 del corte.
