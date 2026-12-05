# Changelog

## TODO: date of today

### Added
- Hardware prep: RAM upgraded to 24 GB, BIOS configured for virtualization and AHCI
- Proxmox VE 9.3.1 installed in EFI mode on the SSD (hostname `bc`)
- No-subscription repository enabled, system updated
- SMART baseline checked on all drives
- WD Green head-parking timer disabled on all three HDDs (verified after power cycle)
- ZFS ARC capped at 6 GiB (verified after reboot)
- RAIDZ1 pool `tank` created (1.75 TiB usable)
- Datasets `tank/media`, `tank/files`, `tank/backups`

### Notes
- Fourth HDD left out: only four SATA ports
