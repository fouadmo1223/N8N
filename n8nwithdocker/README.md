# n8n on Docker

Self-hosted [n8n](https://n8n.io) with PostgreSQL and optional automatic HTTPS (Caddy + Let's Encrypt).

| File | Purpose |
|------|---------|
| `docker-compose.yml` | n8n + Postgres, plus a `caddy` service in the `https` profile |
| `Caddyfile` | Reverse proxy config (domain comes from `.env`) |
| `.env.example` | Settings template — copy to `.env` |

## 1. Prepare the server

Any Linux VPS with ≥ 1 GB RAM (2 GB recommended). Install Docker:

```bash
curl -fsSL https://get.docker.com | sh
```

Copy this folder to the server (e.g. `scp -r . user@SERVER:~/n8n`) and `cd` into it.

## 2. Configure

```bash
cp .env.example .env
openssl rand -hex 32   # paste into N8N_ENCRYPTION_KEY
nano .env              # set N8N_DOMAIN, passwords, TIMEZONE
```

> **Back up `N8N_ENCRYPTION_KEY`.** If it is lost, every saved credential in n8n becomes unreadable.

## 3. Start

**With a domain (HTTPS)** — first point a DNS `A` record for your domain at the server IP, and open ports 80 and 443 in the firewall:

```bash
docker compose --profile https up -d
```

Open `https://your-domain` and create the owner account.

**Without a domain (HTTP, testing only)** — use the "Without a domain" values in `.env`, open port 5678, then:

```bash
docker compose up -d
```

Open `http://SERVER_IP:5678`.

## Everyday commands

```bash
docker compose logs -f n8n                     # follow logs
docker compose --profile https pull            # fetch new images
docker compose --profile https up -d           # apply update / restart
docker compose --profile https down            # stop (data is kept in volumes)
```

## Backup & restore

```bash
mkdir -p backups
docker compose exec -T postgres pg_dump -U n8n n8n > backups/n8n-$(date +%F).sql
```

Restore into a fresh install (same `N8N_ENCRYPTION_KEY`!):

```bash
docker compose up -d postgres
docker compose exec -T postgres psql -U n8n n8n < backups/n8n-YYYY-MM-DD.sql
docker compose --profile https up -d
```

Files your workflows read/write should go in `/files` inside n8n, which maps to `./local-files` on the host.
