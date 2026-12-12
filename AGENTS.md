# AGENTS.md

## Scope
- This repo is the source of truth for the homelab k3s cluster. Flux syncs branch `master` from `cluster/base/`.
- Treat `cluster/base/ -> cluster/crds/ -> cluster/apps/` as the durable apply order.
- For Kubernetes changes, prefer updating manifests in this repo over imperative live-cluster changes.

## Layout that matters
- `cluster/base/`: Flux bootstrap, sync config, and cluster wiring.
- `cluster/crds/`: CRDs and prerequisites that must exist before apps.
- `cluster/apps/`: Flux-managed workloads grouped by namespace/platform area.
- `ansible/`: machine bootstrap/host automation; separate from Flux sync and uses its own Poetry project.
- `docs/`: documentation website tooling and its own MkDocs/Poetry project; site content lives under `docs/content/`.

## Commands and environments
- Use the folder-local devcontainers for docs and Ansible work when running commands or making environment-dependent changes. These devcontainers are intended for direct devcontainer CLI use, not editor-specific workflows:
  - Docs: `devcontainer up --workspace-folder docs`
  - Ansible: `devcontainer up --workspace-folder ansible`
- Docs site commands run from `docs/`: `poetry install`, `poetry run mkdocs serve`, `poetry run mkdocs build`.
- Ansible work should use the separate `ansible/pyproject.toml` environment, not the repo-root Poetry environment.
- There is no repo task runner; prefer exact commands already encoded in tracked configs and workflows.

## Secrets and substitutions
- Do not commit plaintext Kubernetes secrets. `.sops.yaml` encrypts `data` and `stringData`, and pre-commit runs `forbid-secrets`.
- `cluster/base/apps.yaml` enables SOPS decryption and `cluster-secrets` substitution for app manifests.

## Automation to avoid fighting
- Docs publishing is handled by `.github/workflows/mkdocs.yaml` and only triggers for docs-related paths.
- `.github/workflows/flux-schedule.yaml` rewrites `cluster/base/flux-system/gotk-components.yaml` during Flux upgrade automation; avoid manual churn there unless the task is about Flux bootstrap.

## Operator guidance
- This repo/cluster includes Prometheus and Loki in the monitoring stack; use them during debugging, incident investigation, and post-change verification when metrics or logs can help narrow the problem.
- The GPU node `k8-gpu` is a privileged LXC container on Proxmox `pve`. It cannot attach Longhorn volumes and carries the `nvidia.com/gpu:NoSchedule` taint; see `docs/content/runbooks/proxmox_gpu_lxc_node.md` before changing GPU workloads, its driver, or `pve` memory.
- For Raspberry Pi USB SSD boot failures, check `docs/content/runbooks/raspberry_pi_usb_ssd_boot.md` before assuming SSD hardware, USB-SATA adapter, or UAS failure.
