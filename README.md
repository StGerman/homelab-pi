# homelab-pi

A small, self-hosted **agentic platform** running on a single Raspberry Pi 4 — published as a reference homelab anyone can fork.

The repo describes how to bring up the substrate end-to-end: a tuned Debian host, k3s, Flux for GitOps, an LLM gateway, MCP gateway(s), an agent runtime, and an observability layer that mixes Pi-local trace storage (Phoenix) with cloud free tiers (Grafana Cloud) where it makes sense.

> **Status: spec phase.** No infrastructure is deployed yet. This commit is documentation only.

## Goals (in order)

1. **Reusable homelab reference.** Generic and well-documented enough that another homelabber can fork and adapt without surgery.
2. **Learning.** k3s, Flux, MCP, OpenTelemetry, Phoenix — touched end-to-end on hardware that punishes waste.
3. **Substrate for `family-office`** — a planned separate repo containing personal agents (Gmail expense ingestion first, then Telegram and Obsidian). Substrate-vs-tenant by design; this repo stays generic.

## Hardware / OS snapshot

| | |
|---|---|
| Host | Raspberry Pi 4 Model B Rev 1.4 |
| CPU / Arch | 4 cores, `aarch64` |
| RAM | 8 GB |
| Storage | 117 GB microSD (external USB SSD planned for stateful workloads) |
| OS | Debian 13 (trixie), kernel 6.12.75 |
| Hostname | `pi-pi` |
| LAN address | `192.168.0.111` |

Full host facts in [`docs/host.md`](docs/host.md).

## Target stack at a glance

- **LLM gateway** — multi-provider routing, key & budget management *(product TBD — see [decisions](docs/decisions.md))*
- **MCP gateways** — proxy MCP servers (Home Assistant, etc.) to remote Claude / Claude Code clients
- **Agent runtime** — containerized agents on `linux/arm64`
- **Observability** — Grafana Cloud free tier for infra metrics + logs; LLM trace product TBD (Grafana Cloud AI Observability vs Phoenix on Pi — see [decisions](docs/decisions.md))
- **GitOps** — Flux with the repo as source of truth
- **Backups** — Restic to Backblaze B2 for the small amount of state that can't be reproduced from git
- **Access** — Tailscale-only; no SSO front door (ACLs are sufficient at this scale)

The **hybrid principle** runs through every choice: *Pi for things that must be local; cloud free tiers for everything else.*

## Where to start

1. [`docs/spec.md`](docs/spec.md) — goals, scope, hard constraints, success criteria
2. [`docs/host.md`](docs/host.md) — Pi facts, SSH baseline, network layout, host-prep todo
3. [`docs/decisions.md`](docs/decisions.md) — open architectural questions with recommendations + trade-offs
4. [`docs/roadmap.md`](docs/roadmap.md) — phased rollout

## Connecting to the Pi

```sh
ssh stgerman@192.168.0.111
```

Key-based auth on port 22 — verified working from the workstation that owns this repo. The address is RFC1918 and routable only inside the LAN / Tailscale tailnet.

## Planned tenant: `family-office`

A separate public repo (not yet created) for personal agents: scheduled Gmail expense ingestion (v1), Telegram receipt forwarding (v2), Obsidian query MCP (v3). The two-repo split is deliberate — `homelab-pi` is the substrate; `family-office` is one opinionated tenant. A homelab user could deploy the substrate and skip the tenant entirely.

## License

TBD before first external contribution. Likely MIT or Apache-2.0.
