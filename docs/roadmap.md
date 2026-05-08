# Roadmap

Phased rollout. Each phase leaves the platform in a working state before the next one starts. Details deferred to the phase's own PR / ADRs.

| Phase | Name | Outcome |
|---|---|---|
| **0** | **Spec & repo** *(this commit)* | Docs in place. Decisions logged. Public on GitHub. |
| **1** | Host prep | External SSD, Tailscale, unattended-upgrades, firewall, key-only SSH, time sync, swap/zram. Ansible playbooks for everything above. |
| **2** | Orchestration | k3s installed (data dir on SSD), Traefik exposed, cert-manager + sealed-secrets / SOPS ready. |
| **3** | GitOps | Flux bootstrapped via Helmfile (chicken-and-egg). Repo becomes the source of truth thereafter. |
| **4** | LLM gateway | Decision locked from `decisions.md` §5 with workload volume in hand. Deployed via Flux (or Cloudflare Worker). Smoke test from laptop over Tailscale. |
| **5** | Observability | Grafana Cloud agent shipping infra metrics + logs. **LLM-trace product chosen here** (`decisions.md` §4: Grafana Cloud AI Observability vs Phoenix on Pi), wired to the gateway. End-to-end trace visible from a laptop call. |
| **6** | Agent runtime + infra MCP suite | First agent container deployed on k3s. Five Tier 1 MCP servers operational and proxied through the MCP gateway, reachable from a Claude / Claude Code client over Tailscale: `@modelcontextprotocol/server-filesystem`, `@modelcontextprotocol/server-github`, kubectl/k8s MCP (`mcp-k8s-go`), `@grafana/mcp-grafana` (Loki + Prometheus), and LLM trace viewer MCP (product chosen at Phase 5). MCP gateway product chosen here. |
| **7** | Hardening | gitleaks in CI, key rotation runbook, restore drill from B2 once. |

The phases are listed in dependency order. Phase 3 (GitOps) is positioned deliberately early so every later component lands through Flux instead of being installed by hand.

Backups are no longer a discrete late phase — Restic-to-B2 is set up alongside whatever first creates state in Phase 5 / Phase 6.

> **Stretch goal (post-v1):** Hardware MCP for GPIO / NFC (via `mcp2serial` or similar) — an NFC shield is attached to the Pi but is not part of the production stack.
