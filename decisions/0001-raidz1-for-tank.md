# 0001: RAIDZ1 for the `tank` pool

**Status:** Accepted
**Date:** TODO

## Context

Three 1 TB WD Green HDDs are available for data. The T20 has only four SATA ports, and one is used by the SSD, so a fourth HDD cannot be added.

## Options considered

| Option | Usable | Fault tolerance | Notes |
|--------|--------|-----------------|-------|
| Single disks / stripe | ~2.7 TiB | None | Any disk failure loses data |
| 3-way mirror | ~0.9 TiB | 2 disks | Too much capacity lost |
| **RAIDZ1** | **1.75 TiB** | **1 disk** | Best capacity/safety balance for 3 disks |

## Decision

Use RAIDZ1.

## Consequences

- Survives one disk failure; a second failure during rebuild loses the pool.
- The drives are old desktop drives, so rebuild risk is real. Important data needs a separate backup copy.
- **RAIDZ1 is redundancy, not backup.** Backups to another device or location are on the roadmap.
- RAIDZ vdevs cannot easily be reshaped later.
