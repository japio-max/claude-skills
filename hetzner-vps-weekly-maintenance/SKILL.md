---
name: hetzner-vps-weekly-maintenance
description: Use when performing weekly VPS maintenance on the Hetzner server (jaap@178.105.98.96) — updates, cleanup, and health checks for all Docker services
---

# Hetzner VPS — Wekelijks Onderhoud

Wekelijkse onderhoudsroutine voor de Hetzner VPS (`jaap@178.105.98.96`). Loop elke stap af en rapporteer bevindingen.

## Services & Gepinde Versies

| Service | Compose locatie | Huidig gepinde versie |
|---|---|---|
| n8n | `/home/jaap/n8n/docker-compose.yml` | `n8nio/n8n:2.27.2` |
| n8n-db | idem | `postgres:16-alpine` |
| limesurvey | `/home/jaap/limesurvey/docker-compose.yml` | `martialblog/limesurvey:6.17.8-260616-apache` |
| portainer | `/home/jaap/portainer/docker-compose.yml` | `portainer/portainer-ce:2.39.3` |
| suitecrm | `/home/jaap/suitecrm-upgrade/docker-compose.yml` | `public.ecr.aws/bitnami/suitecrm:latest` (bewust latest) |
| suitecrm-db | idem | `mariadb:10.11` |
| traefik | `/home/jaap/traefik/` | — |
| golf-app | `/home/jaap/golf-app/` | — |
| web-app-sa | `/home/jaap/web-app-sa/docker-compose.prod.yml` | gepind |

## Checklist

### 1. Health check — alle containers draaien?
```bash
ssh jaap@178.105.98.96 "docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}'"
```
Verwacht: alle containers `Up`. Controleer op `Restarting` of `Exited`.

### 2. n8n — nieuwe versie beschikbaar?
Controleer de [n8n releases](https://github.com/n8n-io/n8n/releases) of Docker Hub voor nieuwe stable patch releases.
```bash
# Haal recente tags op
curl -s "https://hub.docker.com/v2/repositories/n8nio/n8n/tags?page_size=10&ordering=last_updated" \
  | python3 -c "import json,sys; [print(t['name']) for t in json.load(sys.stdin)['results'] if not any(x in t['name'] for x in ['beta','rc','nightly'])]"
```
Bij nieuwe versie: update image tag in compose, `docker compose pull`, `docker compose up -d`, verifieer op `https://n8n.phigure.trade/healthz`.

### 3. LimeSurvey — nieuwe versie beschikbaar?
```bash
curl -s "https://hub.docker.com/v2/repositories/martialblog/limesurvey/tags?page_size=10&ordering=last_updated" \
  | python3 -c "import json,sys; [print(t['name'], t['last_updated'][:10]) for t in json.load(sys.stdin)['results'] if 'apache' in t['name'] and 'fpm' not in t['name']]"
```
Bij nieuwe versie: controleer changelog op beveiligingspatches, dan updaten.

### 4. Portainer — nieuwe versie beschikbaar?
Vergelijk huidige versie (`2.39.3`) met [Portainer releases](https://github.com/portainer/portainer/releases). Bij update: pas de tag in de compose file aan (niet `latest` maar het exacte versienummer), pull, restart.
```bash
ssh jaap@178.105.98.96 "grep 'image:' /home/jaap/portainer/docker-compose.yml"
```

### 5. Compose bestanden — `version:` waarschuwing?
```bash
ssh jaap@178.105.98.96 "grep -rl '^version:' /home/jaap/*/docker-compose*.yml 2>/dev/null"
```
Geen output = goed. Anders: `sed -i '/^version:/d'` toepassen.

### 6. Compose bestanden — ongewenste `:latest` tags?
```bash
ssh jaap@178.105.98.96 "grep -rn ':latest' /home/jaap/*/docker-compose*.yml"
```
SuiteCRM op `:latest` is bewust. Overige `:latest` tags pinnen op draaiende versie.

### 7. Dangling images opruimen
```bash
ssh jaap@178.105.98.96 "docker images -f dangling=true"
```
Bij output: `docker image prune -f`.

### 8. Ongebruikte volumes?
```bash
ssh jaap@178.105.98.96 "docker volume ls -f dangling=true"
```

### 9. Ongebruikte netwerken?
```bash
ssh jaap@178.105.98.96 "docker network prune --dry-run 2>/dev/null || docker network ls --filter type=custom"
```

### 10. Memory bijwerken
Werk na updates de memory bij:
- `project_hetzner_server.md` — gepinde versies
- `project_situatie_20260518.md` — image versies in containertabel

## Na Update: Verificatie
- n8n: `curl -s -o /dev/null -w "%{http_code}" https://n8n.phigure.trade/healthz` → `200`
- LimeSurvey: bereikbaar op `https://surveys.phigure.trade`
- Portainer: bereikbaar op de geconfigureerde URL
- Logs controleren: `docker logs <container> --tail 20`

## Aandachtspunten
- SuiteCRM blijft op `:latest` — Bitnami-migraties verwachten dit
- Oude images verwijderen na elke update: `docker image rm <image>:<oude-tag>`
- LimeSurvey gebruikt de MariaDB van SuiteCRM (`suitecrm_suitecrm-backend` netwerk) — dat is correct
