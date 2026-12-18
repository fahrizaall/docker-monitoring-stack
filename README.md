# Docker Monitoring Stack

Self-hosted monitoring for a single Docker host: metrics with Prometheus, logs with Loki, and dashboards with Grafana.

## Services

| Service | Image | Role |
|---|---|---|
| `loki` | grafana/loki:3.7 | Log storage (7-day retention) |
| `alloy` | grafana/alloy:v1.18.0 | Collects all Docker container logs, ships them to Loki |
| `grafana` | grafana/grafana:12.4.0 | Dashboards and query UI |
| `prometheus` | prom/prometheus:v3.15.0 | Metrics storage (15-day retention) |
| `cadvisor` | gcr.io/cadvisor/cadvisor:v0.55.1 | Per-container metrics |
| `node-exporter` | quay.io/prometheus/node-exporter:v1.9.1 | Host metrics |

`loki-init` is a one-shot `busybox` container that fixes ownership on the Loki data volume before Loki starts.

## Requirements

- A **Linux** host with Docker and Docker Compose (the stack mounts `/var/run/docker.sock`, `/sys`, `/dev/kmsg`, and runs cAdvisor privileged, so it will not work on Windows/macOS).
- Suggested VPS: **minimum** 2 vCPU / 2 GB RAM / 20 GB SSD; **comfortable** 4 vCPU / 4 GB RAM / 40–80 GB SSD.

## Quick start

```sh
cp .env.example .env
# edit .env and set a long random GRAFANA_ADMIN_PASSWORD
docker compose up -d
```

Grafana is then available at <http://127.0.0.1:3200> (bound to localhost on the host).

## Configuration

- `docker-compose.yaml` – services, resource limits, volumes, network.
- `.env` – Grafana admin credentials (`GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD`).
- `prometheus/prometheus.yml` – scrape targets (15s interval). Add your app's `/metrics` endpoint by uncommenting the `application` job.
- `loki/config.yaml` – single-instance Loki with filesystem storage, 168h retention, compactor-based deletion.
- `alloy/config.alloy` – Docker log discovery and relabeling (`container`, `service`, `service_name` labels).
- `grafana/provisioning/datasources/datasources.yaml` – auto-provisions Prometheus and Loki datasources.

## Access and security

- Only Grafana publishes a port, and only on `127.0.0.1`. Loki, Prometheus, Alloy and the exporters are reachable only inside the `monitoring` network.
- To reach Grafana remotely, put a reverse proxy (e.g. Caddy, Traefik, nginx) on the same Docker network instead of exposing the containers directly. The commented `GF_SERVER_DOMAIN` / `GF_SERVER_ROOT_URL` lines in the compose file are for that setup.
- Sign-up and org creation are disabled; anonymous access is disabled.
- **cAdvisor runs `privileged`** with the host `/`, `/var/run`, `/sys`, `/var/lib/docker` and `/dev/disk` mounted read-only. It needs this to read container and host metrics; a privileged container is effectively equivalent to root on the host, so only run this stack on a host you control, keep the cAdvisor image pinned/updated, and never expose it outside the `monitoring` network (it publishes no port here). Alloy likewise mounts the Docker socket, which also grants host-level control.

## Resource limits

| Service | `mem_limit` | `cpus` |
|---|---|---|
| Loki | 512m | 0.50 |
| Alloy | 256m | 0.25 |
| Grafana | 384m | 0.50 |
| Prometheus | 768m | 0.50 |
| cAdvisor | 384m | 0.50 |
| node-exporter | 64m | – |

Typical actual usage is ~1.1–1.5 GB RAM in total. Disk use is dominated by Prometheus (~150–400 MB per 15 days) and Loki (log volume, bounded by 7-day retention); images take ~1.5–2 GB.

## Data and retention

Named volumes: `loki-data`, `alloy-data`, `grafana-data`, `prometheus_data`.

- Prometheus keeps 15 days of metrics.
- Loki keeps 7 days of logs (compactor deletes older data).

To wipe all stored data: `docker compose down -v`.
