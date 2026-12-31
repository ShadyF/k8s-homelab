# Sure

[Sure](https://docs.sure.am/self-hosting-helm) is a personal finance app (Rails web + Sidekiq worker). It runs in the `sure` namespace from the official Helm chart.

## Layout

| Path | Purpose |
| - | - |
| `sure/sure-helm-release.yaml` | Chart `sure` (stable channel), web, worker, migration job and chart-managed Redis (`redisSimple`). |
| `sure/secrets.enc.yaml` | `sure-secrets`: `SECRET_KEY_BASE`, `ACTIVE_RECORD_ENCRYPTION_*`, `DATABASE_URL`, `redis-password`, `MCP_API_TOKEN`, `OPENAI_ACCESS_TOKEN` (same key as speakr's `BASALT_API_KEY`). |
| `sure/uploads-pvc.yaml` | 5Gi Longhorn RWX volume at `/rails/storage` for uploads, shared by web and worker. |
| `sure/ingress.yaml` | `sure.${SECRET_DOMAIN}`, external, behind oauth2-proxy. |
| `sure/mcp-ingress.yaml` | `sure-mcp.${SECRET_DOMAIN}/mcp`, internal only, static bearer token. |
| `sure/network-policy.yaml` | Ingress limits for web, worker, Postgres and Redis. |
| `postgresql/` | Plain Postgres 16 with pgvector on a 10Gi Longhorn volume. |

The chart's CloudNativePG and OT redis-operator subcharts are off.

## Important

- Back up `sure-secrets` outside the cluster. Without the `ACTIVE_RECORD_ENCRYPTION_*` keys, the encrypted columns cannot be read.
- Do not change `SECRET_KEY_BASE` or the encryption keys on a running instance.
- All paths, including `/api`, sit behind oauth2-proxy. The Sure mobile app and API keys do not work from outside.
- Longhorn job `midnight-backups` backs up all volumes daily. The Postgres snapshot is crash-consistent only.

## First start

1. Open `https://sure.${SECRET_DOMAIN}` and register. The first user becomes `super_admin`. Use `${SECRET_EMAIL}`, because `MCP_USER_EMAIL` points at it.
2. Set `ONBOARDING_STATE` to `closed` in the HelmRelease and commit. (Done: signups are closed.)

## AI

Sure uses the local OpenAI-compatible endpoint `http://192.168.1.195:8080/v1` with model `glimmer-1.5-30b`.

Document search uses pgvector in the Sure Postgres. The `qwen3-embedding` server in the `default` namespace creates the embeddings (`qwen3-embedding-0.6b`, 1024 dimensions). Do not change the embedding model without rebuilding the index; see the Sure AI docs.

`AI_HEALTH_PROBE_TIMEOUT` is `60`. The 5-second default is too short for the reasoning model, so the System health checks fail with a timeout.

## Upgrades

Bump the chart `version` and `image.tag` together. The chart runs `db:prepare` in a post-upgrade job.
