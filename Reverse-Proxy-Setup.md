# Reverse Proxy Setup

Use this guide to publish the Pyra Web UI securely behind HTTPS with Traefik, Caddy, or Nginx.

## 1. Required Pyra configuration

Set these values in your `config.yaml`:

```yaml
web:
  enabled: true
  host: "127.0.0.1"
  port: 8080
  trusted_proxies:
    - "127.0.0.1"
```

When to change these values:

- Use `web.host: "127.0.0.1"` when your proxy and Pyra run on the same server.
- Use `web.host: "0.0.0.0"` if Pyra and the proxy are in different Docker containers.
- Add your real proxy IP/CIDR to `web.trusted_proxies` if it is not localhost.

After config changes:

```bash
docker compose -f docker/docker-compose.prod.yml restart pyra
```

## 2. Nginx (HTTPS)

```nginx
server {
    listen 80;
    server_name pyra.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name pyra.example.com;

    ssl_certificate /etc/letsencrypt/live/pyra.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/pyra.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Notes:

- The upgrade headers are required for the `/console/ws` WebSocket endpoint.
- Open only ports `80/443` publicly, not `8080`.

## 3. Caddy (HTTPS)

```caddy
pyra.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

Notes:

- Caddy handles HTTPS certificates automatically by default.
- Caddy forwards standard proxy headers automatically.

## 4. Traefik (HTTPS)

Dynamic config example (`dynamic/pyra.yml`):

```yaml
http:
  routers:
    pyra:
      rule: Host(`pyra.example.com`)
      entryPoints:
        - websecure
      tls:
        certResolver: letsencrypt
      service: pyra

  services:
    pyra:
      loadBalancer:
        servers:
          - url: http://127.0.0.1:8080
```

Your Traefik static config must also define:

- `entryPoints.web` on `:80`
- `entryPoints.websecure` on `:443`
- an ACME certificate resolver named `letsencrypt`

## 5. Quick verification

After proxy setup, verify:

1. `https://pyra.example.com/login` loads.
2. Browser padlock is valid (no cert warning).
3. Web console works (confirms WebSocket proxying is correct).
4. Direct access to `http://SERVER_IP:8080` is blocked externally.

## 6. Security checklist

- Keep partyline bound to `127.0.0.1`.
- Set a strong `web.secret_key`.
- Keep proxy and OS packages updated.
- Do not expose database or partyline ports to the internet.
