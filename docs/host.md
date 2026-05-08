# Host — `pi-pi` baseline

Captured during the spec-phase SSH probe. Refresh this page whenever the host materially changes.

## Connection

```sh
ssh stgerman@192.168.0.111
```

Port 22, key-based auth, no password fallback in use during this session. Initial `connect to host: No route to host` was transient; reachability returned within seconds and has been stable since.

## Identity

| | |
|---|---|
| Hostname | `pi-pi` |
| User | `stgerman` |
| LAN address | `192.168.0.111` |
| Subnet | `192.168.0.0/24` |
| Workstation | `192.168.0.195` (same `/24`) |

## Hardware

| | |
|---|---|
| Model | Raspberry Pi 4 Model B Rev 1.4 |
| Architecture | `aarch64` |
| Cores | 4 |
| RAM | 8 GB (7.6 Gi reported, ~7.3 Gi available at idle) |
| Root storage | 117 GB microSD (`/dev/mmcblk0p2`), ~6.7 GB used |

## OS / kernel

| | |
|---|---|
| Distribution | Debian GNU/Linux 13 (trixie) |
| Version | 13.4 |
| Kernel | `6.12.75+rpt-rpi-v8 #1 SMP PREEMPT Debian 1:6.12.75-1+rpt1 (2026-03-11)` |
| Uptime at probe | ~1h 14m, load 0.08 / 0.02 / 0.01 |

## Network reachability check (workstation → Pi)

- `ping 192.168.0.111` — RTT ~9–60 ms, no loss.
- `nc -zv 192.168.0.111 22` — succeeded (SSH).
- `nc -zv 192.168.0.111 2222` — connection refused (no alt SSH port).

## Before going public — repo hygiene check

Since this repo is public:

- LAN-internal IP `192.168.0.111` is RFC1918 — fine to publish (discloses nothing routable).
- No MAC addresses, SSH key fingerprints, or router-internal hostnames committed.
- Screenshots / logs scrubbed before commit.
- Tailscale device IDs and tailnet name not leaked.

## Host-prep TODO (Phase 1 — not done this session)

- [ ] Static DHCP reservation for `192.168.0.111` on the router.
- [ ] Install Tailscale and join the tailnet.
- [ ] Attach external USB SSD and migrate `/var/lib/rancher` (k3s data dir) and DB volumes to it.
- [ ] Enable `unattended-upgrades` for security updates.
- [ ] Baseline firewall (`ufw` or `nftables`) — allow only 22 (SSH) and Tailscale by default.
- [ ] Disable password SSH auth (key-only) and confirm `PermitRootLogin no`.
- [ ] Set up time sync (`chrony` or `systemd-timesyncd`).
- [ ] Increase swap or add zram (8 GB RAM is tight once Langfuse + ArgoCD + LiteLLM coexist).
- [ ] Install Ansible prerequisites on the Pi (`python3`, `python3-apt`).
