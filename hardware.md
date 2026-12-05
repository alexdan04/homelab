# Hardware

## Host

| Component | Detail |
|-----------|--------|
| Chassis | Dell PowerEdge T20 |
| CPU | Intel Xeon E3-1225 v3 |
| RAM | 24 GB total (2x 8 GB + 2x 4 GB) |
| OS drive | 240 GB SSD |
| Data drives | 3x 1 TB WD Green HDD |
| SATA ports | 4 (all in use) |

## BIOS settings

- Virtualization (VT-x) enabled
- VT-d enabled: TODO confirm
- SATA operation mode set to **AHCI**

## Storage layout

| Port | Device | Role |
|------|--------|------|
| SATA 0 | 240 GB SSD | Proxmox OS (`rpool`/LVM: TODO confirm which) |
| SATA 1 | 1 TB WD Green | `tank` member |
| SATA 2 | 1 TB WD Green | `tank` member |
| SATA 3 | 1 TB WD Green | `tank` member |

A fourth 1 TB HDD was available but dropped, since the T20 only has four SATA ports and one is used by the SSD.

## Drive health baseline

SMART checked on all drives before use. The three HDDs showed no reallocated and no pending sectors.

```bash
smartctl -a /dev/sdX
```

TODO: add power-on hours for each drive as a baseline for later comparison.

## Notes

- The WD Green drives are old, low-power desktop drives and are not ideal for 24/7 ZFS use. See [decision 0001](decisions/0001-raidz1-for-tank.md).
- Mixed DIMM sizes (8 GB and 4 GB) work, but may run in a less optimal memory configuration than matched pairs.
