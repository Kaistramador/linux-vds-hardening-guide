# LEMP + Certbot Checklist (`zixelent.com`)

- [x] UFW enabled with `22/tcp`, `80/tcp`, `443/tcp` (extra ports removed)
- [x] Cloudflare DNS `A` records in **DNS only** mode (`@`, `www`, `cheatsheet`, `lab`, `n8n`, `api`, `status`)
- [x] Nginx + MariaDB + PHP 8.5 FPM active
- [x] Virtual hosts configured under `/etc/nginx/sites-available/` and symlinked to `sites-enabled/`
- [x] Let's Encrypt certificates issued via `certbot --nginx`
- [x] `certbot renew --dry-run` passed and `certbot.timer` active
- [ ] Review `/etc/letsencrypt/` and `/var/log/` before publishing (no secrets/tokens)
