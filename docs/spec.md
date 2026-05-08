# Spec — homelab agentic platform on Raspberry Pi

## Goals (in order)

1. **Reusable homelab reference.** Public on GitHub from day one. Generic enough to fork; documented enough to deploy in under an hour.
2. **Learning.** Touch k3s, Flux, MCP, OTel, Phoenix end-to-end on hardware that punishes waste.
3. **Substrate for the `family-office` tenant** — a separate (deferred) public repo containing personal agents (Gmail expense ingestion first). The substrate's design is informed by this workload but stays generic.

## In scope

- **LLM gateway** — multi-provider routing, key & budget management, request logging.
- **MCP gateway(s)** — proxy MCP servers (local and remote) to MCP clients.
- **Agent runtime** — containerized agents (Anthropic SDK and friends) on `linux/arm64`.
- **Observability** — infra metrics & logs (Grafana Cloud free tier); LLM traces TBD (Grafana Cloud AI Observability vs Phoenix on Pi — Phase 5 decision).
- **GitOps** — repo as source of truth via Flux.
- **Backups** — Restic to Backblaze B2 for the small amount of state that can't be reproduced from git.

## Out of scope (explicit)

- **SSO / IdP front door.** Two-user Tailscale tailnet — ACLs are sufficient.
- **Multi-tenant** beyond Stas + wife.
- **Public-internet exposure.** Tailscale-only.
- **GPU inference / local model serving.**
- **Model fine-tuning or training.**
- **High availability.** Single node, single point of failure.

## Non-goals

- Building a SaaS.
- Matching cloud-vendor SLAs or hardening posture.

## Hybrid hosting principle

**Pi for things that must be local; cloud free tiers for everything else.**

| Component | Where | Why |
|---|---|---|
| k3s, Flux, MCP servers, agents | Pi | Need LAN access or operate on local data |
| LLM trace store | TBD (Pi: Phoenix, or Cloud: Grafana AI Observability) | Phase 5 decision — privacy of prompt content vs single-pane-of-glass with infra |
| LLM gateway | TBD (Pi or Cloudflare Worker) | Decision deferred to Phase 4 |
| Infra metrics + logs | Grafana Cloud free tier | Free, no Pi RAM, no state on Pi |
| Backups | Backblaze B2 (~$0.005/GB/month) | Off-site by definition |
| Container images | GHCR free tier | Free, multi-arch supported |
| Remote access | Tailscale | Free for personal use, no port-forward |

## Hard constraints

| Constraint | Implication |
|---|---|
| `aarch64` only | Every image must be `linux/arm64` or multi-arch. |
| 8 GB RAM total | Budget each component (see [`CLAUDE.md`](../CLAUDE.md)); keep ≥ 2 GB free. |
| Single node | No HA. **Failure tolerance = zero** — casual posture, but state-that-matters has B2 backups. |
| SD-card durability | Stateful directories (k3s data, DB volumes) move to external USB SSD before any stateful workload deploys. |
| Tailscale-only | No public ingress. |
| **Public repo** | No plaintext secrets ever. SOPS / sealed-secrets only. gitleaks pre-commit. |

## Success criteria

The substrate is "v1 done" when **all** of the following are true:

1. A stranger with a Pi 4, a Tailscale account, and ~1 hour can `git clone` this repo, follow the README, and reach a working LLM-gateway endpoint over their tailnet.
2. The full stack — k3s, Flux, gateway, MCP gateway, Phoenix, Grafana-Cloud agent — is described entirely by files in this repo. `git pull && flux reconcile` reproduces it on a fresh SD card.
3. An MCP server proxied through the MCP gateway is reachable to a Claude / Claude Code client and returns tool results end-to-end.
4. An LLM call through the gateway from a laptop produces a trace in Phoenix.
5. The planned `family-office` repo can deploy on top of this substrate without modifying anything in `homelab-pi`.

## Stretch goals (post-v1)

- A second Pi for active/passive failover of stateless services.
- Self-hosted small model (Llama / Phi via llama.cpp or Ollama) for offline or cheap requests.
- Public ingress via Cloudflare Tunnel for a deliberately narrow API surface.
