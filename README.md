# OpenProject Docker Setup

Self-hosted [OpenProject](https://www.openproject.org/) project management via Docker Compose.

## Prerequisites

- Docker and Docker Compose installed
- Ports 8080 available on the host

## Quick Start

1. **Clone and configure:**

```bash
cp .env.example .env
# Edit .env and set SECRET_KEY_BASE to a random value:
# head /dev/urandom | tr -dc A-Za-z0-9 | head -c 32
```

2. **Start OpenProject:**

```bash
OPENPROJECT_HTTPS=false docker compose up -d
```

3. **Access OpenProject:**

Open http://localhost:8080 in your browser.

Default credentials: **admin** / **admin** (you'll be prompted to change the password on first login).

## Services

| Service | Description |
|---------|-------------|
| **db** | PostgreSQL 13 database |
| **cache** | Memcached for caching |
| **web** | OpenProject application server |
| **worker** | Background job processor |
| **cron** | Scheduled tasks |
| **seeder** | Database initialization |
| **hocuspocus** | Collaborative editing server |
| **proxy** | Caddy reverse proxy |
| **autoheal** | Container health monitoring |

## Common Commands

```bash
# Start all services
docker compose up -d

# View logs
docker compose logs -f

# Stop all services
docker compose down

# Stop and remove all data (fresh start)
docker compose down -v

# Upgrade to latest version
docker compose pull --ignore-buildable
docker compose up -d

# View status
docker compose ps
```

## Configuration

Edit the `.env` file to customize settings. Key variables:

- `SECRET_KEY_BASE` - Application secret (required, change from default)
- `OPENPROJECT_HOST__NAME` - Your domain/hostname
- `OPENPROJECT_HTTPS` - Set to `true` when behind a TLS-terminating proxy
- `PORT` - Host port mapping (default: `8080:80`)
- `POSTGRES_PASSWORD` - Database password

See [OpenProject environment docs](https://www.openproject.org/docs/installation-and-operations/configuration/environment/) for all available options.

## Production Notes

- Change `SECRET_KEY_BASE`, `POSTGRES_PASSWORD`, and `COLLABORATIVE_SERVER_SECRET` to strong random values
- Set `OPENPROJECT_HTTPS=true` and place behind a TLS-terminating reverse proxy
- Set `OPENPROJECT_HOST__NAME` to your actual domain
- Consider binding the port to `127.0.0.1:8080:80` if using an external reverse proxy
