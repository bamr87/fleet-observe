# fleet-observe

> **Retired (2026-12-18).** The fleet's observability has one home: the hub's plane, [`tools/observability/`](https://github.com/bamr87/bamr87/tree/main/tools/observability) with `tools/dash observe` and [docs/OBSERVABILITY.md](https://github.com/bamr87/bamr87/blob/main/docs/OBSERVABILITY.md), which already runs the OpenTelemetry Collector, Prometheus and Grafana this repo set out to build, plus Logstash, Elasticsearch and Kibana. This repository stays as history and is archived (hub constitution § 36.6, amendment flow-first). Its two ideas worth keeping, the loopback-only port guard (`scripts/check_compose.py`) and the OTLP-reaches-Prometheus smoke test (`scripts/smoke.sh`), are carried to the hub as follow-up issues.

> fleet-observe's direction is to become the ultimate open home for all things fleet observability: data, tools, resources and transparency, with OpenTelemetry, Prometheus and Grafana wired for every fleet service, for everyone ([constitution](docs/constitution.md) §1).

Metrics, traces and dashboards for the whole fleet from one compose file, ready to move onto the fleet-infra cluster.

**Status:** foundation (phase 1). Part of the [bamr87 fleet](https://github.com/bamr87/bamr87).

## Goals

- Run OTel Collector + Prometheus + Grafana locally with one command
- Instrument fleet services with OTLP
- Ship dashboards and alerts as code

## Skills learned

- OpenTelemetry (collector pipelines, OTLP)
- PromQL and alerting rules
- Grafana provisioning as code
- SLOs and observability design

## Fleet tie-in

Collects telemetry from ragio-ai, fredgar-ai, law-ai and the hub's fleet activity log; complements the hub's ELK kit.

## Quick start

You need Docker with Compose v2, plus `curl` and `jq` for the scripts.

```bash
cp .env.example .env              # then set GRAFANA_ADMIN_PASSWORD in .env
scripts/validate.sh               # compose, collector and Prometheus configs, with the images compose.yml pins
scripts/smoke.sh                  # an OTLP metric reaches Prometheus, in a separate throwaway project
docker compose up -d --wait       # your stack; returns once Prometheus and Grafana report healthy
```

- `scripts/validate.sh` runs `docker compose config -q`, then `otelcol-contrib validate` on `otel/config.yaml` and `promtool check config` on `prometheus/prometheus.yml`, in the images compose.yml pins. It names each file that fails.
- `scripts/smoke.sh` starts its own compose project (`fobs-smoke`), checks the collector's health endpoint, posts one OTLP/HTTP gauge with a unique name and waits until Prometheus returns that metric by name. Then it removes that project and its volumes. Your own stack is a different project, so smoke.sh never stops it or deletes its data, but both projects publish the same host ports from `.env`: run smoke.sh before `docker compose up`, as above, or follow the port note below to run it beside your stack. `--keep` leaves the smoke project running (`scripts/smoke.sh --help`).
- `docker compose up -d --wait` starts Grafana only after Prometheus is healthy, and fails if a service does not become healthy.
- To probe the stack you started rather than a throwaway one, run `SMOKE_PROJECT=fleet-observe scripts/smoke.sh --no-up` (`docker compose ls` shows your project's name; by default it is the directory's). With `--no-up` it neither starts nor stops anything; it leaves one `fobs_smoke_*` gauge in your Prometheus.
- `python3 scripts/check_compose.py` checks that every port stays loopback-only and that the Grafana password stays required.

CI runs `validate.sh`, `check_compose.py` and `smoke.sh` (which does the `up --wait`) on every pull request.

Every published port binds `127.0.0.1` only. Each host port can be changed in `.env`, for example when another stack already holds a default. Your stack and smoke.sh's project both read `.env`, so a value there moves both and cannot keep them apart. To run `scripts/smoke.sh` while your own stack is up, export free `*_PORT` values for that run instead (the shell environment overrides `.env`), for example `OTEL_GRPC_PORT=14317 OTEL_HTTP_PORT=14318 OTEL_HEALTH_PORT=23133 PROMETHEUS_PORT=19090 GRAFANA_PORT=13000 scripts/smoke.sh`.

| Variable | Default | Serves |
| --- | --- | --- |
| `OTEL_GRPC_PORT` | `4317` | OTel Collector, OTLP gRPC |
| `OTEL_HTTP_PORT` | `4318` | OTel Collector, OTLP HTTP (`/v1/metrics`, `/v1/traces`) |
| `OTEL_HEALTH_PORT` | `13133` | OTel Collector health check |
| `PROMETHEUS_PORT` | `9090` | Prometheus UI and API |
| `GRAFANA_PORT` | `3000` | Grafana |
| `GRAFANA_ADMIN_USER` | `admin` | Grafana admin login |
| `GRAFANA_ADMIN_PASSWORD` | _required_ | Grafana admin password |

Compose refuses to start until `GRAFANA_ADMIN_PASSWORD` is set, so Grafana never runs with its default `admin`/`admin` login, and self sign-up is off. The password takes effect only when the `grafana-data` volume is first created: changing it in `.env` later changes nothing. To change it, run `docker compose exec grafana grafana cli admin reset-admin-password --password-from-stdin` and type the new one, or start over with `docker compose down -v`.

Stop the stack:

```bash
docker compose down               # keeps Prometheus and Grafana data in the prometheus-data and grafana-data volumes
docker compose down -v            # also DELETES those volumes and all their data
```

Remote or cluster exposure belongs to the Helm deployment (FOBS-006), not this compose file.

## How it grows

The roadmap lives in [PRD.md](PRD.md) and [features/features.yml](features/features.yml) (ids `FOBS-NNN`, most `status: planned`). Work arrives as pull requests from the hub's evolution and fan-out loops, the `@claude` handler, or the local `evolve` lane (off until `EVOLVE_ENABLED=true`). A human merges every PR. Rules: [docs/constitution.md](docs/constitution.md) · agent guide: [AGENTS.md](AGENTS.md) · every document: [docs/README.md](docs/README.md).

## License

[MIT](LICENSE)
