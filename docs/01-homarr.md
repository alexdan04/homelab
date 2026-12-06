# Homarr: Deployment

## Goal
A single dashboard linking to every homelab service.

## Environment
- Host: Debian/Ubuntu LXC or VM on Proxmox (Docker + Compose plugin installed)
- LXC only: **Nesting** and **keyctl** enabled under Options → Features
- Resources: 1-2 vCPU, 2 GB RAM, ~8-10 GB disk

## Steps

1. Generate a 64-character hex encryption key and store it in a password manager:
   ```bash
   openssl rand -hex 32
   ```
2. Create the project directory and compose file:
   ```bash
   mkdir -p ~/homarr && cd ~/homarr
   nano docker-compose.yml
   ```
   See [`../homarr/docker-compose.example.yml`](../homarr/docker-compose.example.yml).
3. Start it:
   ```bash
   docker compose up -d
   docker compose ps
   docker compose logs -f
   ```
4. Open `http://<host-ip>:7575` and complete onboarding (create the admin account).
5. Enable start-on-boot: `systemctl enable docker` on the guest, and "Start at boot" on the Proxmox guest.

## Operations

- **Update:** `docker compose pull && docker compose up -d`
- **Pin a major version** instead of `latest` to avoid surprise major upgrades (e.g. `ghcr.io/homarr-labs/homarr:v2`)
- **Backup:** `./appdata` **and** `SECRET_ENCRYPTION_KEY` together. Without the key the stored integration credentials can't be decrypted.

## Notes
- The Docker socket mount is optional and left out on purpose (least privilege).
