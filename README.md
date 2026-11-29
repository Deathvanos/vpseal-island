# vpseal-island

![nginx](https://img.shields.io/badge/nginx-1.31-009639?logo=nginx&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-GPLv3-blue)

Static demo website on **[sub.cm-lab.online](https://sub.cm-lab.online)**, served by nginx behind Traefik.
A minimal template for adding a new website to the server.

Part of a self-hosted server: requires **[vpseal](https://github.com/Deathvanos/vpseal)**
(Traefik, `proxy` network, shared middlewares).

## Repository structure

```
docker-compose.yml   nginx container + Traefik labels (sub.cm-lab.online)
src/                 website content (index.html, main.js, fonts.css, fonts/ (OFL fonts), robots.txt)
.github/             Dependabot (monthly nginx upgrade pull requests)
```

## Requirements

- [vpseal](https://github.com/Deathvanos/vpseal) installed and running.
- DNS: A record `sub` → server IP.

## Installation

🖥️ On the server (SSH session, as your sudo user):
```bash
git clone https://github.com/Deathvanos/vpseal-island /srv/website/vpseal-island
cd /srv/website/vpseal-island && docker compose up -d
```
The HTTPS certificate is issued automatically on the first request.

## Maintenance

Commands run on the server, in `/srv/website/vpseal-island`.

| Task | How |
|---|---|
| Edit the content | change `src/`, commit, push, then on the server `git pull` |
| nginx patches | automatic every Monday (`vpseal/scripts/update.sh`, tag `nginx:1.31-alpine`) |
| nginx upgrades | Dependabot pull request: merge, then `git pull && docker compose up -d` |
| Logs | `docker logs sub` or Dozzle |

No runtime data, nothing to back up.

## Use as a template for a new website

1. Copy this repository, rename the service, `container_name` and router (`traefik.http.routers.<name>`).
2. Change the `Host(...)` rule and add the DNS record.
3. Keep the network `proxy` and the middlewares `errors@docker,compress,blocked-paths,rate-limit,secure-headers,static-csp,static-cache`.
4. `static-csp` forbids inline scripts: put JavaScript in files (like `src/main.js`), never in `<script>…</script>`
   or `onclick=`. Inline styles are allowed. Fonts are self-hosted (`src/fonts/`, `src/fonts.css`):
   `static-csp` blocks fonts and files from other sites (Google Fonts…).

## License

Copyright © 2026 Deathvanos. Released under the **GNU General Public License v3.0**: you may use,
study, share and modify this template, and any distributed modified version must be released under the same
license, with its source code. See [LICENSE](LICENSE).
