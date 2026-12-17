# Behnush Akbari — Portfolio

Multilingual (`EN` / `DE` / `FA`) static portfolio with downloadable PDF CVs.

## Deploy with Docker (VPS / Custom Domain)

```bash
git clone https://github.com/Behnush-Akbari/index.git
cd index
docker compose up -d --build
```

The site will be served on port `80`. Point your domain's `A` record to your server IP (and optionally place Caddy, Nginx, or Cloudflare in front for HTTPS).
