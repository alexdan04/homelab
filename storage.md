# Storage

## Goal

Create a redundant data pool on the three 1 TB HDDs for VM disks, media, files, and backups, while keeping the OS on the SSD.

## Design

| Item | Choice |
|------|--------|
| Pool | `tank` |
| Layout | RAIDZ1 (3 disks, tolerates 1 disk failure) |
| Usable space | 1.75 TiB |
| ARC limit | 6 GiB |

Rationale is in [decision 0001](../decisions/0001-raidz1-for-tank.md).

## Steps

### 1. Disable head parking on the WD Greens

WD Green drives park their heads after a very short idle timer, which causes excessive load cycle counts under 24/7 use. The timer was set to 128 on all three drives and was disabled.

```bash
# TODO: replace with the exact command you ran (for example idle3ctl)
idle3ctl -d /dev/sdX
```

A full power cycle (not just a reboot) is needed for the change to take effect. Verified after a power cycle that the timer stays disabled.

### 2. Cap the ZFS ARC at 6 GiB

By default ZFS can use up to half of RAM for its cache. With 24 GB shared with VMs, the limit is set to 6 GiB (6442450944 bytes).

```bash
echo "options zfs zfs_arc_max=6442450944" > /etc/modprobe.d/zfs.conf
update-initramfs -u -k all
reboot
```

### 3. Create the pool

```bash
# TODO: replace with the exact command you ran; /dev/disk/by-id paths are recommended
zpool create -o ashift=12 tank raidz1 \
  /dev/disk/by-id/DISK1 \
  /dev/disk/by-id/DISK2 \
  /dev/disk/by-id/DISK3
```

### 4. Create datasets

```bash
zfs create tank/media
zfs create tank/files
zfs create tank/backups
```

## Verification

```bash
zpool status tank          # ONLINE, no errors
zpool list tank            # 1.75 TiB usable
zfs list                   # datasets present
cat /sys/module/zfs/parameters/zfs_arc_max   # 6442450944 after reboot
```

Results: pool `ONLINE` with no errors, ARC limit confirmed after reboot.

## Troubleshooting

See [troubleshooting.md](troubleshooting.md).

## Next steps

- Schedule regular ZFS scrubs
- Set up SMART monitoring and alerting
- Add `tank` as Proxmox storage for VM disks and backups
- Configure snapshots (and replication or offsite copies, since RAIDZ1 is not a backup)
- Set per-dataset properties (compression, quotas)
