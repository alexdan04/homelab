# Proxmox VE Install

## Goal

Install Proxmox VE as the hypervisor for the homelab, on the SSD, using UEFI.

## Design

- **Version:** Proxmox VE 9.3.1
- **Boot mode:** EFI
- **Target disk:** 240 GB SSD (keeps the OS separate from the data pool)
- **Hostname:** `bc`
- **Repository:** no-subscription (homelab use, no paid subscription)

## Steps

1. Wrote the Proxmox VE ISO to USB and booted the T20 in UEFI mode.
2. Selected the SSD as the install target.
3. Set hostname `bc`, network, and root credentials (stored in a password manager).
4. After first boot, enabled the no-subscription repository and disabled the enterprise repository.
5. Updated the system:

```bash
apt update
apt full-upgrade
```

## Verification

```bash
pveversion
```

Reports Proxmox VE 9.3.1. Web UI reachable on port 8006.

## Troubleshooting

See [troubleshooting.md](troubleshooting.md).

## Next steps

- Set up backups for the host configuration
- Create a non-root admin user and enable 2FA
- Plan the network and VLANs
