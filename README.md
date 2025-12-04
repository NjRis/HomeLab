# DevOps HomeLab – Windows WSL

## Objectif
Infrastructure DevOps complète sur Windows WSL utilisant Docker, Prometheus, Grafana, PostgreSQL et Pi-hole. Monitoring, automatisation et sécurité intégrées.

## Installation
1. Installer Docker Desktop
2. Activer WSL2 + Ubuntu
3. `docker compose up -d`

## Services
- Portainer
- Pi-hole
- Watchtower
- PostgreSQL
- Prometheus
- Blackbox Exporter
- Speedtest Exporter
- Grafana

## Monitoring
Dashboards Grafana depuis `grafana_dashboard.json`

## Alerting
Telegram Bot configurable dans `.env`

## Sécurité
`.env` ignoré via `.gitignore`
