# Homelab

A Proxmox VE homelab built on a Dell PowerEdge T20, documented as I build it. The goal is to practice real sysadmin work (virtualization, storage, backups, networking, monitoring, automation) and keep reproducible notes on every step.

## Status

| Area | State |
|------|-------|
| Hardware prep | Done |
| Proxmox VE install | Done |
| ZFS storage (`tank`) | Done |
| Network plan / VLANs | Planned |
| Backups (tested restore) | Planned |
| First services | Planned |
| Monitoring | Planned |
| Automation (Ansible / cloud-init) | Planned |

## Overview

- **Host:** Dell PowerEdge T20
- **Hypervisor:** Proxmox VE 9.3.1 (no-subscription repository)
- **Storage:** 240 GB SSD for the OS, 3x 1 TB HDD in a ZFS RAIDZ1 pool (`tank`, 1.75 TiB usable)
- **Memory:** 24 GB, with ZFS ARC capped at 6 GiB

## Repository layout

```
homelab/
├── README.md
├── hardware.md
├── changelog.md
├── proxmox/
│   ├── install-notes.md
│   ├── storage.md
│   └── troubleshooting.md
└── decisions/
    └── 0001-raidz1-for-tank.md
```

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
