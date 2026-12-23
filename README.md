# PromptVault AI

Gestor de prompts de inteligencia artificial con extracción automática de metadata mediante IA.

![PromptVault](https://img.shields.io/badge/PromptVault-AI-00d4ff?style=for-the-badge&labelColor=0a0a0f)

---

## Estado actual: contenedores

> Verificado el 2026-12-19. Producción corre en contenedores Docker en el host local; Railway está detenido como respaldo frío.

- **Stack:** `/home/ubuntu/stacks/promptvault/` (`compose.yaml` es la fuente de verdad). Repo: `/home/ubuntu/repos/promptvault`, rama `main`.
- **Servicios:** `promptvault-app` (Node/Express, `node server.js`, puerto 8091 dentro del contenedor, publicado solo en `127.0.0.1:8091`; 192m RAM / 0.5 CPU) y `promptvault-postgres` (PostgreSQL con TLS, 256m RAM / 0.5 CPU, volumen `pgdata`, sin puertos en el host).
- **Exposición pública:** `https://vault.srtak.ink` vía `cloudflared-edge` (red `edge`, alias `promptvault`) hacia `promptvault:8091`.
- **Datos:** restaurados desde Railway el 2026-12-14 (4 tablas, 82 filas, 67 prompts). El esquema lo inicializa la app al arrancar; no hay servicio `migrate`.
- **Operación y despliegue:** usa `/home/ubuntu/stacks/scripts/stackctl` y `deploy.sh`. Un push a `main` (merge del PR de release `dev` → `main`) dispara autodeploy en producción. El flujo de ramas está en `/home/ubuntu/stacks/FLUJO_RAMAS.md`.

Guía completa: [`docs/CONTENEDORES.md`](docs/CONTENEDORES.md).

---

## Características

- **Gestión de Prompts**: Crea, edita, organiza y busca prompts en un solo lugar.
- **Extracción Automática con IA**: Analiza el contenido de tus prompts y extrae automáticamente tipo, subtipo, etiquetas y descripción usando OpenRouter.
- **Flujos de Trabajo (Workflows)**: Crea cadenas de prompts reutilizables que puedes ejecutar en secuencia.
- **Categorización Inteligente**: Filtra por tipo (imagen, video, código, texto) y subtipos personalizados.
- **Sistema de Favoritos**: Marca prompts importantes para acceso rápido.
- **Soporte de Imágenes**: Adjunta imágenes de referencia a cada prompt.
- **Importación/Exportación**: Migra tus datos en formato JSON.
- **Interfaz Oscura**: Diseño moderno y optimizado para lectura en entornos oscuros.
- **Responsive**: Funciona en escritorio y móvil.

---

## Stack Tecnológico

| Capa       | Tecnología                          |
|------------|-------------------------------------|
| Frontend   | HTML5, Tailwind CSS, JavaScript ES6 |
| Backend    | Node.js, Express.js                 |
| Base de datos | PostgreSQL con TLS en contenedor (`postgres-ssl` fijada por digest; volumen `pgdata`) |
| API de IA  | OpenRouter (modelos LLM)           |
| Deploy     | Docker Compose en el host local (`/home/ubuntu/stacks/promptvault`), con auto-deploy por push vía Komodo y `deploy.sh`; Railway detenido como respaldo frío |

---

## Requisitos

### Desarrollo local

- Node.js >= 18.0.0
- PostgreSQL accesible mediante `DATABASE_URL` (con SSL/TLS, porque `server.js` activa SSL cuando esa variable está definida)
- API key de OpenRouter (opcional, solo para extracción con IA desde el navegador)

### Producción (contenedores)

- Docker y Docker Compose v2 en el host, con el stack en `/home/ubuntu/stacks/promptvault/`
- Secretos en `/home/ubuntu/stacks/promptvault/secrets/` (directorio `700`, archivos `600`); nunca se leen ni se citan sus valores
- Imágenes fijadas por digest en `/home/ubuntu/stacks/base-images.txt` (nunca `:latest`)
- Para operar, usa `/home/ubuntu/stacks/scripts/stackctl` o `sg docker -c '...'`; las mutaciones y despliegues requieren aprobación explícita. Consulta [`docs/CONTENEDORES.md`](docs/CONTENEDORES.md)

---

## Instalación local (desarrollo)

> Esta sección es solo para desarrollo. En producción el stack corre en contenedores con `node:20-alpine`, `npm ci --omit=dev` y secretos montados en `/run/secrets`; consulta [`docs/CONTENEDORES.md`](docs/CONTENEDORES.md).

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/promptvault.git
cd promptvault

# Instalar dependencias
npm install

# Crear base de datos PostgreSQL local o usar una URL de conexión
# Establecer la variable de entorno
export DATABASE_URL="postgresql://usuario:contraseña@localhost:5432/promptvault"

# Iniciar el servidor
npm start
```

El servidor escuchará en `http://localhost:3000` si `PORT` no está definido.

---

## Variables de Entorno

| Variable       | Descripción                                      | Requerido |
|----------------|--------------------------------------------------|-----------|
| `DATABASE_URL` | URL de conexión a PostgreSQL. En producción se monta como secreto Docker en `/run/secrets/DATABASE_URL` y `entrypoint.sh` la exporta. | Sí        |
| `PORT`         | Puerto HTTP del servidor; si no se define, `server.js` usa `3000`. En producción se configura en `/home/ubuntu/stacks/promptvault/app.env` (no se versiona en el repo) y el contenedor expone el puerto 8091. | No        |

> **Nota**: La API key de OpenRouter se guarda en el navegador del usuario (localStorage) y nunca se envía al servidor. El stack de producción también monta `AI_API_KEY`, `EMBEDDING_API_KEY` y `OPENAI_API_KEY` en `/run/secrets` y `entrypoint.sh` las exporta, pero el `server.js` actual no las consume.

---

## API REST

### Prompts

| Método | Ruta                     | Descripción                         |
|--------|--------------------------|-------------------------------------|
| GET    | `/api/prompts`           | Listar prompts (paginado)          |
| POST   | `/api/prompts`           | Crear/actualizar prompt (upsert)    |
| POST   | `/api/prompts/bulk`      | Importación masiva                  |
| PUT    | `/api/prompts/:id`       | Actualizar prompt completo          |
| PATCH  | `/api/prompts/:id/favorite` | Alternar favorito               |
| PATCH  | `/api/prompts/:id/use`   | Incrementar contador de uso        |
| DELETE | `/api/prompts/:id`       | Eliminar prompt                    |

### Workflows

| Método | Ruta                              | Descripción                    |
|--------|-----------------------------------|--------------------------------|
| GET    | `/api/workflows`                  | Listar todos los workflows     |
| POST   | `/api/workflows`                  | Crear workflow                 |
| GET    | `/api/workflows/:id`              | Ver workflow con sus nodos     |
| PUT    | `/api/workflows/:id`              | Actualizar nombre/descripción  |
| DELETE | `/api/workflows/:id`             | Eliminar workflow              |
| PATCH  | `/api/workflows/:id/nodes`       | Añadir/remover/reordenar nodos |
| GET    | `/api/workflows/prompt/:promptId` | Ver workflows de un prompt    |

---

## Modelo de Datos

### Prompts

```sql
id          TEXT PRIMARY KEY
title       TEXT
description TEXT
content     TEXT NOT NULL
type        TEXT DEFAULT 'uncategorized'  -- image, video, code, text, uncategorized
subtype     TEXT DEFAULT 'other'
tags        JSONB DEFAULT '[]'
confidence  REAL DEFAULT 0.5
attributes  JSONB DEFAULT '{}'
favorite    BOOLEAN DEFAULT FALSE
image       TEXT
created     TIMESTAMPTZ DEFAULT NOW()
updated     TIMESTAMPTZ DEFAULT NOW()
usage_count INTEGER DEFAULT 0
```

### Workflows

```sql
-- Tabla principal
id          TEXT PRIMARY KEY
name        TEXT NOT NULL
description TEXT
created     TIMESTAMPTZ DEFAULT NOW()
updated     TIMESTAMPTZ DEFAULT NOW()

-- Nodos (prompts dentro de un workflow)
workflow_id TEXT REFERENCES workflows(id) ON DELETE CASCADE
prompt_id   TEXT REFERENCES prompts(id) ON DELETE CASCADE
position    INTEGER NOT NULL DEFAULT 0
PRIMARY KEY (workflow_id, prompt_id)
```

---

## Despliegue en contenedores (producción)

- Revisa estado y salud en solo lectura con `stackctl`:

  ```bash
  /home/ubuntu/stacks/scripts/stackctl ps promptvault
  /home/ubuntu/stacks/scripts/stackctl health promptvault
  /home/ubuntu/stacks/scripts/stackctl logs promptvault app
  ```

- Despliegue manual versionado (requiere aprobación explícita):

  ```bash
  /home/ubuntu/stacks/scripts/deploy.sh promptvault [--tag <version>] [--skip-build] [--dry-run]
  ```

  El script respalda solo la base de datos de `promptvault`, construye la imagen con tag `YYYYMMDD-<shortsha>` (o el `--tag` indicado), levanta con `up -d` (nunca `down`/`down -v`), espera `healthy`, corre smoke tests (`http://127.0.0.1:8091/` 200 y `/api/prompts` con `total` válido) y hace rollback automático a `.last_successful_tag` si algo falla.

- **Auto-deploy en push:** un push a `main` dispara el webhook de GitHub → Action `autodeploy` de Komodo → `autodeploy.sh promptvault` → `git fetch` + `merge --ff-only` + `deploy.sh`. Si el repo del servidor tiene cambios locales sin commit en archivos versionados, el autodeploy aborta y avisa por Telegram. Para pausarlo, edita `ENABLED_STACKS` en `/home/ubuntu/stacks/scripts/autodeploy.conf`. **No hagas push directo a `main`**: se llega a `main` solo con el PR de release `dev` → `main` (ver `/home/ubuntu/stacks/FLUJO_RAMAS.md`), y ese merge es el que despliega en producción.

- El esquema lo inicializa `server.js` al arrancar (`initDB()`); no hay servicio `migrate`. El rollback restaura la imagen anterior, no revierte datos ya escritos en el volumen `pgdata`.

Detalles completos (límites, secretos, backups, restauración, prohibiciones): [`docs/CONTENEDORES.md`](docs/CONTENEDORES.md).

---

## Historial: despliegue en Railway (detenido)

> Esta sección es histórica. Railway **no** es el entorno actual.

El 2026-12-14 se completó el corte a contenedores Docker locales y el deployment de Railway quedó detenido (`deploymentStopped=true`); el 2026-12-15 se desactivó su auto-deploy. Railway se conserva como respaldo frío, sin borrar bases ni variables.

Los pasos originales (subir el repo a GitHub, crear el proyecto en Railway, agregar PostgreSQL y dejar que Railway desplegara en cada push) ya no aplican a producción. Para el procedimiento de corte y rollback consulta `/home/ubuntu/repos/MIGRACION_RAILWAY_RUNBOOK.md`.

---

## Migración desde Versión Local (localStorage)

Si tienes datos guardados en el navegador:

1. Abre la versión antigua → **Exportar** → Copia el JSON
2. En la nueva versión → **Importar** → Pega el JSON → Importar

---

## Scripts Disponibles

```bash
npm start    # Iniciar servidor local (desarrollo)
npm run dev  # Iniciar con --watch (recarga en cambios)
```

Los scripts de operación y despliegue de producción viven fuera del repo, en `/home/ubuntu/stacks/scripts/` (`stackctl`, `deploy.sh`, `check-all.sh`, `backup-databases.sh`, `restore-test.sh`); consulta [`docs/CONTENEDORES.md`](docs/CONTENEDORES.md).

---

## Licencia

MIT