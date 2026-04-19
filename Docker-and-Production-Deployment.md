# Docker and Production Deployment

Use this guide for reliable long-running deployments.

## Basic Stack

```bash
cd docker
docker compose up -d
```

## Production Stack with PostgreSQL

```bash
cd docker
cp .env.example .env
# set POSTGRES_PASSWORD in .env
docker compose -f docker-compose.prod.yml up -d
```

## Operational Commands

```bash
docker compose -f docker-compose.prod.yml restart pyra
docker compose -f docker-compose.prod.yml logs -f pyra
docker compose -f docker-compose.prod.yml ps
```

## Persistent Data

Ensure these persist across restarts:

- data/config.yaml
- database volume
- logs volume

## Reverse Proxy and TLS

Recommended:

- Put Web UI behind nginx or Caddy
- Restrict direct internet access to partyline port
- Use HTTPS for all admin access

![Reverse proxy setup diagram](https://raw.githubusercontent.com/Jarsky/pyra/main/assets/screenshots/ReverseProxyDiagram.png)
