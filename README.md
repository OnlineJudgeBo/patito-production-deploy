# Patito public deployment

English · [Español](README.es.md)

Docker Compose to run the whole Patito online judge: MariaDB, [website](https://github.com/OnlineJudgeBo/patito-client-web), [judge engine](https://github.com/OnlineJudgeBo/patito-sandbox-kernel), [API](https://github.com/OnlineJudgeBo/onlinejudgebo-admin-api), [admin panel](https://github.com/OnlineJudgeBo/patito-admin-front), [IDE](https://github.com/OnlineJudgeBo/patito-ide) and [LSP server](https://github.com/OnlineJudgeBo/patito-ide-lsp-server).

- `docker-compose.yml` publishes the services on ports.
- `docker-compose.traefik.yml` adds Traefik, HTTPS and a single domain.

## Configuration

You need Docker Compose v2 and access to the GHCR images.

Create the local file:

```bash
cp .env.example .env
```

Before starting the stack, review `.env` and change:

- MariaDB users and passwords;
- `VIBE_IDE_TOKEN_SECRET` and `LSP_AUTH_TOKEN`;
- `JWT_ISS` and `JWT_AUD`;
- ports and public URLs;
- `PATITO_HOST` and the Let's Encrypt email if you use Traefik.

A new database starts with two users and sample problems and contests:

| User | Password | Role |
| --- | --- | --- |
| `patitoAdmin` | `patitoAdmin` | administrator |
| `patito` | `patito` | student |

Change these passwords the first time you log in.

Passwords and tokens go only in `.env`. `config/` holds the files mounted into the services:

- `appsettings.json`: API. Connection strings and JWT are passed as environment variables.
- `admin.config.js` and `patito-ide.config.json`: use relative paths (`/api`), so they work for any domain behind Traefik.
- `patito-web.env`: empty, the website uses the compose variables.

The variables are grouped in `.env.example`:

| Group | Main variables |
| --- | --- |
| MariaDB | `MARIADB_DATABASE`, `MARIADB_USER`, `MARIADB_PASSWORD`, `MARIADB_ROOT_PASSWORD`, `MARIADB_PORT` |
| Kernel | `OJ_HOST_NAME`, `OJ_USER_NAME`, `OJ_PASSWORD`, `OJ_DB_NAME`, `OJ_RUNNING`, `OJ_SLEEP_TIME`, `OJ_JAVA_*`, `OJ_SIM_ENABLE` |
| Web | `PATITO_WEB_PUBLIC_URL`, `APP_DOMAIN*`, `SITE_ID`, `THEME_TEMPLATE` |
| API | `ADMIN_API_PUBLIC_URL`, `ASPNETCORE_ENVIRONMENT`, `JWT_ISS`, `JWT_AUD` |
| IDE | `VIBE_IDE_PUBLIC_URL`, `VIBE_IDE_CONTEXT_URL`, `VIBE_IDE_TOKEN_SECRET` |
| LSP | `VIBE_LSP_PORT`, `LSP_AUTH_TOKEN` |
| Traefik | `PATITO_HOST`, `TRAEFIK_ACME_EMAIL`, ports and certificate resolver |
| Optional | email, Telegram and phpMyAdmin |

`OJ_USER_NAME` and `OJ_PASSWORD` must match the MariaDB application user. `JWT_ISS`, `JWT_AUD` and `VIBE_IDE_TOKEN_SECRET` must also match between the website, the API and the IDE.

## Startup order

Docker Compose takes care of the dependencies. The general order is:

```text
MariaDB
  ├──> web
  ├──> kernel
  └──> API ──> panel and IDE
LSP ──────────> IDE
```

There is no need to start containers one by one. `docker compose up -d` starts the stack and follows the `depends_on` set in the file.

This compose pulls published images. To work on the source code use the [local development](#local-development) environment.

## Running on ports

```bash
cd patito-public-deploy
docker compose pull --ignore-buildable
docker compose up -d --build
docker compose ps
```

phpMyAdmin is optional:

```bash
docker compose --profile tools up -d
```

## Running with Traefik

```bash
docker compose \
  -f docker-compose.yml \
  -f docker-compose.traefik.yml \
  up -d --build
```

`control-server` has no published image: it is built on the server (`--build`) and `pull --ignore-buildable` skips it.

The DNS of `PATITO_HOST` must point to the server, and ports 80 and 443 must be open.

| Path | Service |
| --- | --- |
| `/oj/` | website |
| `/api/` | API |
| `/admin/` | admin panel |
| `/ide/` | IDE |
| `/lsp/` | LSP WebSocket |
| `/pma/` | phpMyAdmin, with the `tools` profile |

The `/` path also goes to the website. The Traefik dashboard is not published.

## Lab machines

For exams on PCs running the contest ISO. Each contest marked as an exam is a group of machines; they are shown and managed from the contest, in the admin panel.

1. Generate the key used to sign commands:

   ```bash
   mkdir -p control/keys control/config control/data
   openssl genpkey -algorithm ed25519 -out control/keys/command-signing.key
   openssl pkey -in control/keys/command-signing.key -pubout -out control/keys/command-signing.pub
   ```

2. In `.env` fill in `CONTROL_TOKEN_SECRET`, `CONTROL_LOBBY_ENROLL_TOKEN` and `CONTROL_ADMIN_TOKEN`.
3. Build the ISO with this configuration in `config/iso.conf`:

   ```bash
   AUTH_SERVICE_URL="https://<PATITO_HOST>/api/lab/login"
   CONTROL_SERVICE_URL="https://<PATITO_HOST>/control"
   GROUP_ID="lobby"
   ENROLL_TOKEN="<CONTROL_LOBBY_ENROLL_TOKEN>"
   ```

   and bake `control/keys/command-signing.pub` in as the ISO public key. The Patito domain must be in the network allowlist so students can reach the judge.

Students log in to the PC with their Patito account. If they have an active exam, the PC moves to that exam's group; if not, the login is rejected.

## Local development

To work with the source code:

```bash
./scripts/init-development-local.sh --up
```

The script clones the repos into `src/`, creates `.env.development` with local keys and starts everything with `docker-compose.dev.yml`. If the repos are already cloned, it updates them. Use `--https` if you do not have SSH set up for GitHub.

To start it again later:

```bash
docker compose --env-file .env.development -f docker-compose.dev.yml up -d
```

| Service | URL |
| --- | --- |
| Website | <http://localhost:8082/oj/> |
| Panel | <http://localhost:8083/admin/> |
| API | <http://localhost:8088/api> |
| IDE | <http://localhost:3000/ide/> |
| MariaDB | `localhost:3307` |

Test users: `patito`/`patito` and `patitoAdmin`/`patitoAdmin`.

To start with a clean database, stop the stack and delete `db/dev_mysql_data/`.

## Project structure

```text
.
├── config/                    files mounted into the clients
├── control/                   keys, groups and data of the machine control (not versioned)
├── control-server/            lab machine control (copy of icpcbo-live)
├── data/
│   ├── judge/                 configuration and problems
│   └── vibe-lsp/              workspace and cache
├── db/
│   ├── init/                  scripts for a new database
│   └── mysql_data/            MariaDB data
├── scripts/                   permissions and judge.json generation
├── src/                       repos cloned for development (not versioned)
├── traefik/                   rules and certificates
├── .env.example               configuration without secrets
├── docker-compose.yml          base services
├── docker-compose.dev.yml      development from source
└── docker-compose.traefik.yml  HTTPS proxy
```

The scripts in `db/init/` only run when `db/mysql_data/` is empty. Do not delete that folder or use `docker compose down -v` if you want to keep the database.

The kernel (`patito-sandbox-kernel`) generates `data/judge/etc/judge.json` with `scripts/write-judge-conf.sh`. It runs as a privileged container and the server needs cgroup v2; check it with `docker run --rm --privileged ghcr.io/onlinejudgebo/patito-sandbox-kernel:develop --check`. It connects to MariaDB with `MARIADB_USER` and `MARIADB_PASSWORD`, not the root account.

## Updating an existing installation

The scripts in `db/init/` do not run again on a database with data. When updating, apply the new ones by hand, for example the subtask scoring one:

```bash
docker compose exec -T patito-db sh -c 'mariadb -uroot -p"$MARIADB_ROOT_PASSWORD"' < db/init/08-group-scoring.sql
docker compose pull
docker compose up -d
```

## Everyday commands

```bash
docker compose ps
docker compose logs -f api patito-web patito-judge-kernel
docker compose pull --ignore-buildable
docker compose up -d --build
```

If an old database lacks the permissions of the application user, run `./scripts/apply-db-grants.sh`.

The Traefik configuration is explained in [`traefik/README.md`](traefik/README.md) (in Spanish).
