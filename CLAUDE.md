# CLAUDE.md — orientation for Claude Code sessions

## What this repo is

`homelab-pi` is a **public** reference homelab on personal GitHub — a small agentic platform running on a single Raspberry Pi 4. As of this commit it is **docs only**.

## Goals (in priority order)

1. **Reusable homelab reference** — generic, well-documented, forkable. When two options are close, pick the one a stranger can follow.
2. **Learning** — k3s, Flux, MCP, OTel, Phoenix touched in depth.
3. **Substrate for the `family-office` tenant** — a separate (deferred) public repo doing Gmail expense ingestion → SQLite. The substrate's design is informed by this workload but stays generic.

When in doubt about scope or intent, [`docs/spec.md`](docs/spec.md) is canonical.

## The target Pi

- SSH: `ssh stgerman@192.168.0.111`
- Hostname: `pi-pi`
- Arch: **`aarch64`** — every container image must be `linux/arm64` or multi-arch. If a Helm chart only publishes amd64, flag it before suggesting it.
- OS: Debian 13 (trixie). Use `apt`, not snap.

## Hard constraints

- **8 GB RAM total.** Updated budget given current decisions:
  - k3s: ~500 MB
  - Flux (not ArgoCD): ~300 MB
  - LLM gateway *(product TBD)*: ~50 MB (Cloudflare Worker) up to ~500 MB (LiteLLM) depending on choice
  - LLM traces *(product TBD)*: 0 MB (Grafana Cloud AI Observability) or ~250 MB (Phoenix on Pi)
  - Grafana Cloud agent (metrics/logs shipper): ~150 MB
  - Headroom for OS, agents, MCP servers: keep ≥ 2 GB free.
- **Single node, single point of failure.** Failure tolerance is **zero** — it's a homelab. No HA. State that matters → Restic to Backblaze B2; everything else reproducible from git.
- **SD-card durability.** Move stateful directories (k3s data, DB volumes) to external USB SSD before deploying anything stateful.
- **Tailscale-only access.** No public ingress for the foreseeable future.
- **Public repo.** No plaintext secrets, ever. Sealed-secrets / SOPS only. Run gitleaks before any push.

## Hybrid hosting principle

**Pi for things that must be local; cloud free tiers for everything else.**

- **Pi-local:** k3s, Flux, MCP servers needing LAN access, agents acting on local data, the LLM gateway *(if a self-hosted option is chosen)*, and optionally Phoenix *(if we end up wanting LLM trace payloads to stay on-Pi)*.
- **Cloud free tiers:** Grafana Cloud (metrics + logs, and possibly AI Observability for LLM traces), Backblaze B2 (Restic backups), GitHub Container Registry (images), Tailscale (VPN), optionally Cloudflare Workers (LLM gateway, if chosen).

This is itself part of the lesson: most homelab repos try to host everything and end up with under-resourced toy installs.

## Auth posture

No SSO front door. **Tailscale ACLs are the authn/authz boundary.** Two users (Stas + wife) on the tailnet; per-service auth only when a service genuinely demands it (e.g. LLM gateway API keys for agents). Authelia/Authentik intentionally not used.

## Editing conventions

- All documentation lives in [`docs/`](docs/).
- Architecture Decision Records (when introduced): `docs/adr/NNNN-title.md`, zero-padded, lowercase-hyphenated.
- Future infra: `ansible/` for host config, `infra/` for cluster manifests, `apps/` for Flux `Kustomization`s and `HelmRelease`s.
- One concern per commit. Imperative mood, conventional prefix where it fits (`docs:`, `feat:`, `fix:`, `chore:`).

## Safety rails

- **Never commit secrets.** API keys, kubeconfigs, age private keys, `.env`, TLS keys, Gmail OAuth tokens — none. The `.gitignore` is line-of-defense one; gitleaks pre-commit will be line two.
- **Never push to `main` without explicit confirmation.** Commit and push are separate steps.
- **Treat the Pi as a single point of failure.** Don't run destructive commands on it without confirming intent and having a backup path (B2 once state exists).
- **No `--no-verify` on commits, no `--force` on push, no `reset --hard` without asking.**
- **Verify before recommending.** If something on the Pi looks like it should already exist, check it before assuming.

## Open questions to be aware of

Tracked in [`docs/decisions.md`](docs/decisions.md):

1. Provisioning: **Ansible only** (recommended) vs Terraform.
2. Container orchestration: **k3s** (recommended) vs MicroK8s vs k0s vs Compose.
3. GitOps: **Flux** (recommended) vs ArgoCD vs Helmfile-only.
4. LLM observability: **OPEN** — Grafana Cloud AI Observability vs Phoenix on Pi (top two), Langfuse Cloud / DIY-Loki / Lunary (also-rans). Deciding at Phase 5.
5. **LLM gateway: open spectrum** — LiteLLM, Bifrost, Portkey, Cloudflare Worker, no-gateway. Decide at Phase 4.
6. **What runs on Pi vs cloud** — guiding principle table (already locked in).

Items still without a recommendation:
- MCP gateway product (Phase 6).
