# Homelab

Single-node Proxmox virtualization platform on a Dell PowerEdge T20 with ZFS RAIDZ1 storage. On top of it, an LXC-based Docker environment hosting a dashboard (Homarr), monitoring (Uptime Kuma), and a media automation stack, with secure remote access through Tailscale and no exposed ports. All of it is documented in Git with runbooks, troubleshooting logs, and architecture decision records (ADRs).

> **Goal:** The goal is to practice real sysadmin work (virtualization, storage, backups, networking, monitoring, automation) and keep reproducible notes on every step.

## Services

| Service     | Purpose                                             | Image                               |
| ----------- | --------------------------------------------------- | ----------------------------------- |
| Homarr      | Dashboard for all homelab services                  | `ghcr.io/homarr-labs/homarr`        |
| Uptime Kuma | Uptime and status monitoring with alerts            | `louislam/uptime-kuma:2`            |
| Tailscale   | Remote access via subnet router on the Proxmox host | installed from Tailscale's apt repo |


## Overview

- **Host:** Dell PowerEdge T20
- **Hypervisor:** Proxmox VE 9.3.1 (no-subscription repository)
- **Storage:** 240 GB SSD for the OS, 3x 1 TB HDD in a ZFS RAIDZ1 pool
- **Memory:** 24 GB, with ZFS ARC capped at 6 GiB

## Documentation conventions

Each project follows the same template: Goal, Design, Steps, Verification, Troubleshooting, Next steps. Design choices are recorded in `decisions/` so the reasoning is preserved, not just the result.

## Roadmap

1. Network plan and diagram
2. Backup strategy for the host and VMs, including a tested restore
3. First services (DNS/Pi-hole, reverse proxy, file sharing on `tank/files`)
4. Monitoring (Prometheus + Grafana or Zabbix)
5. Identity (Active Directory or LDAP)
6. VPN and remote access
7. Automation with Ansible and cloud-init templates

## Security

No credentials, tokens, or public IP addresses are committed to this repository. Screenshots are scrubbed before publishing.
