# 0002: Tailscale subnet router on the Proxmox host for remote access

**Status:** Accepted  **Date:** TODO

## Context
I want to reach the Proxmox UI, SSH, Homarr and Uptime Kuma from outside the house. I don't want to expose the hypervisor to the internet.

## Options considered

| Option                                       | Internet exposure | Reach           | Setup effort | Notes                                                                     |
| -------------------------------------------- | ----------------- | --------------- | ------------ | ------------------------------------------------------------------------- |
| Port-forward on the router                   | Yes               | Proxmox UI only | Low          | Puts the hypervisor login page on the public internet                     |
| Tailscale on the Proxmox host only           | None              | The host only   | Low          | Guests still unreachable                                                  |
| **Tailscale on the host as a subnet router** | None              | Whole LAN       | Medium       | One install covers every current and future guest                         |
| Tailscale inside every guest                 | None              | Per guest       | High         | Per-machine identity, but more installs; LXC also needs TUN device access |
| Tailscale sidecar container per app          | None              | Per app         | High         | Per-app hostnames, more moving parts than needed                          |

## Decision
Install Tailscale on the Proxmox host and advertise as a subnet route, approved in the admin console. No ports are forwarded on the router.

## Consequences
- IP forwarding must be enabled on the host (`net.ipv4.ip_forward = 1`).
- If the Proxmox host is down, remote access is down with it.
- The route can clash if I'm on a remote network that uses the same range.
- My Tailscale identity account is now the key to my network, so it needs 2FA.
- Access can be tightened later with Tailscale ACLs.
