# Distributed URL Shortener

[![ci](https://github.com/tusharsingh3199/Distributed-URL-Shortener/actions/workflows/ci.yml/badge.svg)](https://github.com/tusharsingh3199/Distributed-URL-Shortener/actions/workflows/ci.yml)

A production-minded URL shortener: FastAPI, Postgres, Redis, async analytics, API keys, distributed rate limiting,
metrics and tracing, Terraform + Kubernetes deployment. Replace `OWNER` in the badge URLs with your GitHub user name.

- **Fast redirects:** local cache -> Redis -> Postgres, negative caching, stampede protection; Redis outage falls back to Postgres.
- **No-coordination ids:** block allocation + keyed permutation + base62 (7 chars, unguessable, collision-free).
- **Analytics off the hot path:** Redis Streams -> worker -> idempotent Postgres writes, monthly partitions, daily rollups, dead-letter handling.
- **Safe to expose:** API keys (hashed), per-key and per-IP limits ([distributed-rate-limiter](https://github.com/tusharsingh3199/Distributed-Rate-Limiter)), private-network and domain blocking, reports with auto-disable.
- **Operable:** `/readyz`, Prometheus + Grafana dashboard, SLO burn-rate alerts, request ids, optional OpenTelemetry, runbook, backups with restore test.

Design and trade-offs: [docs/DESIGN.md](docs/DESIGN.md) | Operations: [docs/SELF_HOSTING.md](docs/SELF_HOSTING.md), [docs/RUNBOOK.md](docs/RUNBOOK.md) | Measured results: [docs/BENCHMARKS.md](docs/BENCHMARKS.md) and [docs/CHAOS.md](docs/CHAOS.md) (templates until you fill them in).

## Quick start
```bash
make up                 # stages 1-4 on Docker Compose (admin token defaults to a dev value)
make smoke              # create -> redirect -> analytics check
make up-obs             # adds Prometheus :9090, Grafana :3000 (admin/admin), Jaeger :16686
```
```bash
ADMIN=dev-admin-token-0123456789
KEY=$(curl -s -X POST localhost:8000/v1/admin/keys -H "Authorization: Bearer $ADMIN" -H 'Content-Type: application/json' -d '{"name":"me"}' | python3 -c 'import sys,json;print(json.load(sys.stdin)["key"])')
curl -s -X POST localhost:8000/v1/links -H "X-API-Key: $KEY" -H 'Content-Type: application/json' -d '{"url":"https://example.com","alias":"hello","ttl_seconds":86400}'
curl -i localhost:8000/hello
curl -s localhost:8000/v1/links/hello/stats -H "X-API-Key: $KEY"
```
Without `compose.stage4.yml` the API is open (no auth, no limits).

## API
| Method | Path | Notes |
|---|---|---|
| POST | `/v1/links` | `url`, optional `alias`, `expires_at` or `ttl_seconds` |
| GET / DELETE | `/v1/links/{code}` | delete is owner-only when auth is on |
| GET | `/{code}` | 302 (configurable); 404 unknown; 410 expired or disabled |
| GET | `/v1/links/{code}/stats?days=30` | owner-only, eventually consistent |
| POST | `/v1/links/{code}/report` | public; reasons: spam, phishing, malware, abuse, other |
| POST / GET / DELETE | `/v1/admin/keys` | admin token |
| POST / GET | `/v1/admin/links/{code}/disable\|enable`, `/v1/admin/reports` | admin token |
| GET | `/livez`, `/readyz`, `/metrics` | health, readiness, Prometheus |

## How it is organized
Stages 0-8 were built so that each only **adds** files. `contracts.py` defines the extension points; stage modules in
`src/urlshortener/stages/` are auto-discovered (sorted by `ORDER`) and plug in through `AppContext`:
`provide` (replace a component), `decorate` (wrap one, e.g. the cache around the repository), `add_router`,
`add_middleware`, `add_url_check`, `on_event`, `on_startup`, `on_shutdown`.

| Stage | Module | Adds |
|---|---|---|
| 0 | `app.py`, `context.py`, `contracts.py` | foundation |
| 1 | `s01_core` | storage, ids, link API |
| 2 | `s02_cache` | cache |
| 3 | `s03_analytics` | click pipeline, stats |
| 4 | `s04_auth_limits` | API keys, rate limits |
| 5 | `s05_safety` | abuse controls, breakers, readiness |
| 6 | `s06_observability` | metrics, tracing, logs |
| 7 | `deploy/`, `.github/`, `loadtest/`, `Dockerfile.prod` | infra, CI/CD, load and chaos tooling |
| 8 | `docs/`, release workflow | docs, release |

## Develop and test
```bash
make install && make lint && make test            # SQLite + fakeredis, no services needed
make integration                                  # needs URLS_TEST_POSTGRES_URL (real Postgres SQL, worker end to end)
```
CI runs lint, tests on Python 3.11 and 3.12, Postgres/Redis integration tests, a Compose smoke test, an image scan and infra validation.

## License
MIT
