# Appwrite Self-Hosted — Nginx Edition

Production-grade [Appwrite](https://appwrite.io) stack designed to run behind **Nginx Proxy Manager** (or any nginx reverse proxy). No Traefik, no bundled Redis/MongoDB — you bring your own infrastructure.

## Architecture

```
Internet
    │  443 / 80
    ▼
Nginx Proxy Manager  ─── handles TLS, routing, WAF
    │
    ├── /v1/*         → http://127.0.0.1:7080  (Appwrite API)
    ├── /console      → http://127.0.0.1:7081  (Console UI)
    └── /             → http://127.0.0.1:7081  (redirects to /console)
```

## What's Different from Stock Appwrite

| Feature | Stock Appwrite | This Edition |
|---|---|---|
| Reverse proxy | Traefik (bundled) | **Nginx Proxy Manager** (bring your own) |
| Redis | Bundled container | **Orphan** — run externally, configure via `.env` |
| MongoDB | Bundled container | **Orphan** — run externally, configure via `.env` |
| TLS termination | Automatic via Traefik | **NPM handles it** |
| Port exposure | Multiple ports | **7080** (API) + **7081** (Console only) |

This design gives you full control over your data layer — use managed cloud services (MongoDB Atlas, Redis Cloud), separate VMs, or Docker containers on the same host.

## Prerequisites

- Docker & Docker Compose (compose v2)
- Nginx Proxy Manager running on ports 80/443
- External **MongoDB** instance reachable from this host
- External **Redis** instance reachable from this host
- Domain DNS A records pointing to your VPS IP

## Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/your-org/appwrite-self-hosting-nginx-version.git
cd appwrite-self-hosting-nginx-version

# 2. Configure environment
cp .env.example .env
# Edit .env — set your domains, DB credentials, Redis credentials, SMTP, etc.

# 3. Start the stack
docker compose up -d

# 4. Verify
curl -I http://localhost:7080/v1/health
curl -I http://localhost:7081/console
```

## Environment Variables

### Required — You Must Set These

| Variable | Description |
|---|---|
| `_APP_DOMAIN` | Your primary Appwrite domain |
| `_APP_DOMAIN_TARGET_A` | Your VPS public IP |
| `_APP_DB_HOST` | MongoDB hostname/IP |
| `_APP_DB_USER` | MongoDB user |
| `_APP_DB_PASS` | MongoDB password |
| `_APP_REDIS_HOST` | Redis hostname/IP |
| `_APP_REDIS_PASS` | Redis password |
| `_APP_OPENSSL_KEY_V1` | 64-char hex key (generate with `openssl rand -hex 32`) |
| `_APP_EXECUTOR_SECRET` | Shared secret for executor |

### Optional — Common Overrides

| Variable | Default | Description |
|---|---|---|
| `_APP_SMTP_HOST` | — | SMTP server for emails |
| `_APP_SMTP_USERNAME` | — | SMTP login |
| `_APP_SMTP_PASSWORD` | — | SMTP password |
| `_APP_STORAGE_S3_*` | — | S3-compatible storage config |
| `_APP_FUNCTIONS_RUNTIMES` | `node-22,python-3.12,php-8.3` | Available runtimes |

See `.env` for the full list of all supported variables.

## Nginx Proxy Manager Setup

### Proxy Host

| Field | Value |
|---|---|
| Domain Names | `appwrite.your-domain.com` |
| Scheme | `http` |
| Forward Hostname | `127.0.0.1` |
| Forward Port | `7081` |
| Cache Assets | Off |
| Block Common Exploits | On |
| Websockets Support | **On** |

### SSL

| Field | Value |
|---|---|
| SSL Certificate | Request a new Let's Encrypt cert |
| Force SSL | On |
| HTTP/2 Support | On |

### Advanced Tab — /v1 Routing

Paste this to route API and WebSocket traffic to the Appwrite container:

```nginx
location /v1 {
    proxy_pass http://127.0.0.1:7080;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

The default forward (port 7081) handles `/console` and `/` automatically.

## Verify

```bash
curl -I https://your-domain.com/v1/health    # → 401 Unauthorized (expected)
curl -I https://your-domain.com/console      # → 200 OK
curl -I https://your-domain.com/             # → 301 → /console
```

## Running Redis & MongoDB

Since both are orphan services in this stack, here are quick `docker run` examples
to spin them up alongside Appwrite:

```bash
# MongoDB
docker run -d \
  --name appwrite-mongo \
  --network appwrite \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=your-db-root-password \
  -e MONGO_INITDB_DATABASE=appwrite \
  mongo:7

# Redis
docker run -d \
  --name appwrite-redis \
  --network appwrite \
  redis:7-alpine redis-server --requirepass your-redis-password
```

> Or point `_APP_DB_HOST` / `_APP_REDIS_HOST` to any external service (Atlas, Redis Cloud, etc.).

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `/console` returns 404 | NPM not routing to port 7081 | Update NPM forward port to `7081` |
| Sign-in returns 502 | `/v1` not routed to port 7080 | Add `location /v1` block in NPM Advanced tab |
| WebSocket drops | Websockets Support off in NPM | Toggle it on in proxy host settings |
| SSL cert fails | DNS not propagated | Wait, retry Let's Encrypt |
| App can't connect to DB | Wrong `_APP_DB_HOST` or credentials | Check `.env` values and network connectivity |
| App can't connect to Redis | Wrong `_APP_REDIS_HOST` or credentials | Check `.env` values and network connectivity |
| 502 on everything | Container down or wrong port | `docker ps` — verify `appwrite` (7080) and `appwrite-console` (7081) are up |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

See [SECURITY.md](SECURITY.md).

## License

MIT — see [LICENSE](LICENSE).
