# Architectural decisions

Each open question gets a short trade-off table and a recommended pick. **OPEN** means the recommendation is provisional — we can override before the relevant phase begins.

When a decision is locked in, the row gets dated and the rationale moves to its own `docs/adr/NNNN-title.md` file.

---

## 1. Provision with Terraform? — **OPEN**

| Option | Pros | Cons |
|---|---|---|
| **Ansible only** *(recommended)* | Agentless over SSH, idempotent, fits single-host config, low ceremony | No state file; drift detection manual |
| Terraform + Ansible | State, plan/apply discipline, future cloud-ready | Overkill for one host; TF doesn't really do OS config |

**Recommendation: Ansible only.** Reconsider Terraform when (a) we provision a second host, or (b) we start touching cloud APIs (Cloudflare DNS, Tailscale ACLs).

---

## 2. Container orchestration — **OPEN**

Reference: <https://canonical.com/microk8s/compare>.

| Option | RAM overhead | Fit |
|---|---|---|
| **k3s** *(recommended)* | ~300–500 MB | Single binary, Traefik built-in, ARM64 first-class, no snap dependency, large homelab community |
| MicroK8s | ~600–800 MB | Canonical-aligned; requires `snapd` on Debian, less idiomatic on trixie |
| k0s | ~300–500 MB | Lightweight; smaller community |
| Docker Compose / Podman quadlets | ~50 MB | Simplest; gives up Helm, operators, rolling updates, GitOps |

**Recommendation: k3s.** Helm/operator ecosystem (cert-manager, sealed-secrets, etc.) at near-Compose memory cost. Documented "Compose-only" off-ramp if k3s overhead crowds out agents.

---

## 3. GitOps tool — **OPEN**

| Option | RAM (trimmed) | Fit |
|---|---|---|
| **Flux** *(recommended)* | ~200–400 MB | Kubernetes-native (Source / Kustomize / Helm controllers), CLI-first, image automation built-in, ARM64 first-class. Best fit for a single-tailnet setup where no UI is needed. |
| ArgoCD | ~600 MB–1 GB (trimmed) | Useful UI, but most of its UI value is for team coordination — wasted on a single user. ~3× the RAM. |
| Helmfile only | minimal | Lightest; no drift detection, no controllers, no image automation |

**Recommendation: Flux.** Bootstrap with Helmfile so the repo can deploy Flux before Flux takes over (chicken-and-egg). Helmfile then becomes the "what bootstraps Flux" only; everything else is Flux-managed.

---

## 4. LLM observability / traces — **OPEN (no recommendation yet)**

Two strong candidates; deciding at Phase 5 once we wire observability and have a real workload to compare against.

| Option | Footprint | Notes |
|---|---|---|
| **Grafana Cloud AI Observability** | 0 MB on Pi (thin SDK in agent process) | Single pane of glass with infra metrics + logs (already on Grafana Cloud). Purpose-built LLM UI: conversations, tool calls, token/cost. Free tier: 50 GB traces / 14-day retention — vastly more than this homelab will produce. **Concern:** prompts + responses leave the Pi to Grafana's cloud. Redaction would require an OTel collector layer in front. |
| **Arize Phoenix on Pi** | ~200–300 MB, SQLite-backed | Self-hosted, purpose-built LLM-trace UI, OTel-native, ARM64 image. **Privacy:** trace payloads stay on the Pi. **Concern:** one more component to run; second observability backend to context-switch into. |
| Langfuse Cloud (free tier) | 0 MB on Pi | Best LLM-trace UX as a product; not aligned with the "consolidate into Grafana Cloud" reference story. Payload-logging-off keeps prompts local. |
| DIY: structured JSON logs → Grafana Cloud Loki | ~50 MB on Pi (shipper) | Reuses Grafana Cloud. No per-trace LLM UI. |
| Lunary | ~400 MB, Postgres | OSS; less polish than Langfuse, lighter than self-hosted Langfuse. |
| **Reject:** self-hosted Langfuse / Helicone / Pezzo / OpenLIT | ~1.5–2 GB (ClickHouse) | Too heavy for an 8 GB Pi. |

**Decision criteria for Phase 5:**

- Is the privacy posture acceptable for the substrate's *example* traces? (Probably yes — they're toy calls.)
- Does `family-office` need prompt-content privacy? (Yes — financial data.) If so, the substrate can default to Grafana Cloud while the tenant overrides to Phoenix locally, *or* family-office puts a redacting OTel collector between its agents and Grafana Cloud. The substrate doesn't have to dictate.
- Free-tier limits hold up at our volume? (Almost certainly — a typical LLM trace is a few KB; 50 GB ≈ 10M+ traces/month.)

---

## 5. LLM gateway — **OPEN (spectrum)**

Decision deferred to Phase 4 with the actual workload (Gmail expense ingestion volume) in hand.

| Option | Where | RAM | Notes |
|---|---|---|---|
| LiteLLM proxy | Pi | ~300–500 MB | Best ecosystem (100+ providers), key/budget UI, native OTel/Phoenix hook. Heaviest realistic option. |
| Bifrost (Maxim AI) | Pi | ~100 MB | Go, fast, single binary. Younger ecosystem, fewer providers. |
| Portkey Gateway (OSS) | Pi | ~150 MB | Node, multi-provider, has its own observability hooks. |
| **Cloudflare Worker (custom thin proxy)** | Cloud | 0 MB on Pi | Free tier 100k req/day. Reproducible from `wrangler.toml` in repo. Strong fit for low-volume + privacy: log nothing by default. |
| No gateway, direct provider calls | — | — | Cheapest. Loses unified logging and budget caps. |

**Decision criteria for Phase 4:**

- Will family-office actually saturate the free Cloudflare Worker quota? (Almost certainly no.)
- Do we need budget caps and key rotation across multiple providers? (Probably yes — multiple providers worth using for the homelab reference.)
- Is the gateway's RAM overhead worth it on the Pi vs zero on Cloudflare? (Lean cloud unless local logging matters.)

---

## 6. What runs on Pi vs cloud free tier — **PRINCIPLE (locked)**

A locked-in design tenet, not an open question.

| Component | Pi | Cloud | Why |
|---|---|---|---|
| k3s, Flux | ✅ | — | The substrate itself |
| MCP servers needing LAN access | ✅ | — | Have to be where the LAN is |
| Agents acting on local data | ✅ | — | Same |
| LLM trace store | ✅ or — | TBD | Phase 5 — Phoenix-on-Pi vs Grafana Cloud AI Observability (see §4) |
| LLM gateway | ✅ or — (CF Worker) | TBD | Phase 4 decision |
| Infra metrics + logs | — | Grafana Cloud | Free, no Pi RAM, no state on Pi |
| Backups | — | Backblaze B2 | Off-site by definition |
| Container images | — | GHCR | Free, multi-arch |
| Remote access | — | Tailscale | Free, no port-forward |

---

## Decisions already made (no longer open)

- **Repo visibility:** public on personal GitHub.
- **Failure tolerance:** zero (homelab posture). State-that-matters → B2; everything else reproducible from git.
- **SSO front door:** none. Tailscale ACLs only.
- **Backup target:** Restic → Backblaze B2.
- **Remote access:** Tailscale.
- **Container registry:** GHCR.
- **Infra metrics / logs:** Grafana Cloud free tier.

## Family-office tenant — out of scope here

Will live in a separate public repo (not yet created). Planned v1 = Gmail expense ingestion → SQLite + Restic to B2. Telegram and Obsidian are v2/v3. That repo will track its own decisions doc.
