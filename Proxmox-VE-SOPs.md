# Disaster Recovery

Use this after reinstalling Proxmox VE on a new OS disk when data/backup disks survived.

## 0. Inspect before restoring

Do this first. Surviving data disks may already hold the VM disks, in which case a full restore is wasteful or impossible.

```
lsblk -f
pvs; vgs; lvs
```

- A volume group with `vm-<vmid>-disk-<n>` logical volumes means the VM disks survived. Only the VM configs (`/etc/pve/qemu-server/*.conf`) were lost. Reattach them (see "Reattach surviving VM disks") instead of restoring.
- Check free space before restoring anything. A full LVM-thin pool can corrupt every VM on it. Compare the VMs' **provisioned** disk sizes against the pool size, and stop restoring before the pool passes ~85% used.

## Add backups directory

1. Navigate to `Datacenter` > `Storage`
2. `Add` a `Directory`
3. Set the directory to `/var/lib/vz/backups` and the `Content` to `Backup` only. Leave "Keep all backups" checked so nothing on the old disk is pruned.
4. Identify the old backup disk and its filesystem UUID. Do not guess; confirm the device is the backup disk.

```
fdisk -l
lsblk -f
```

5. Create the mount point and back up fstab

```
mkdir -p /var/lib/vz/backups
cp -p /etc/fstab /etc/fstab.bak-$(date +%Y%m%d)
```

6. Update `/etc/fstab`, using the UUID (device names such as `/dev/sdb1` can change) and `nofail` (so a missing disk cannot block boot)

```
echo "UUID=<uuid-from-lsblk> /var/lib/vz/backups ext4 defaults,nofail 0 2" >> /etc/fstab
```

7.

```
systemctl daemon-reload
```

8.

```
mount -a
```

9. Verify with

```
findmnt /var/lib/vz/backups
df -h /var/lib/vz/backups
ls /var/lib/vz/backups/dump
```

10. The backups now appear under the `backups` storage. List them in the UI (`backups` > `Backups`) or with

```
pvesh get /nodes/<node>/storage/backups/content --content backup
```

## Add the surviving data volume group as storage

If `vgs` showed a volume group holding VM disks (for example `data` on an NVMe drive):

1. `Datacenter` > `Storage` > `Add` > `LVM`
2. `ID`: use the **same storage ID the old VM configs used** (check a backup config: `scsi0: data:vm-100-disk-0` means ID `data`)
3. `Volume group`: select the existing group. `Content`: `Disk image, Container`.
4. Leave `Wipe Removed Volumes` and `Discard Removed Volumes` **unchecked**.
5. Verify the surviving disks are listed:

```
pvesh get /nodes/<node>/storage/<id>/content
```

## Reattach surviving VM disks (no copy)

For each VM whose disk already exists on the data volume group:

1. Read the config out of its newest backup

```
pvesh get /nodes/<node>/vzdump/extractconfig --volume backups:backup/vzdump-qemu-<vmid>-<timestamp>.vma.zst
```

2. Create the VM with that config. Keep the MAC addresses, tags and startup order. Make these adjustments:
   - Drop `digest`, `parent`, `snaptime`, `lock`, and `meta` (the API rejects `meta`).
   - Set `ide2` to `none,media=cdrom`. The ISO it referenced does not exist on the new host and would stop the VM from starting.
   - Keep `scsi0: <id>:vm-<vmid>-disk-0,...` pointing at the **existing** volume. Do not let Proxmox allocate a new one.

```
pvesh create /nodes/<node>/qemu --vmid <vmid> --name <name> --scsi0 <id>:vm-<vmid>-disk-0,iothread=1,size=<size> ... (remaining keys from the backup config)
```

3. Start one VM and confirm it boots and its NIC passes traffic (see "VLAN tags on restored VMs") before starting the rest. Start them in their configured `startup` order.

## Restore VM backups from Proxmox UI

Use for VMs whose disks did not survive, or that you want on a different storage.

1. Select the backup under `backups` > `Backups` and press `Restore`
2. Set the VMID (the original is fine if no VM exists yet) and the target storage
3. Leave `Start after restore` **unchecked**; check NICs first
4. Restore one VM at a time and watch the thin pool between restores
5. After restore, set `ide2` to an empty CD-ROM if its ISO no longer exists

Do not restore a VM to a storage that already holds that VM's old disk volume if free space is short. Remove or reuse the old volume deliberately; do not leave duplicates unnoticed.

## VLAN tags on restored VMs

VMs use tagged NICs (for example `bridge=vmbr0,tag=26`). A VLAN-aware bridge is **not required** for these to work: on a non-VLAN-aware bridge Proxmox automatically creates a per-tag bridge (`vmbr0v26`) when a tagged VM starts. Verified on 9.3.1 with VLANs 26 and 420 on a plain `vmbr0`:

```
ip -br link | grep vmbr     # vmbr0, vmbr0v26, vmbr0v420 appear once tagged VMs run
```

Making `vmbr0` VLAN aware (see the VM VLAN Setup page) is still preferable when you run many VLANs or want trunking. To change it:

1. Back up the network config

```
cp -p /etc/network/interfaces /etc/network/interfaces.bak-$(date +%Y%m%d)
```

2. `<node>` > `System` > `Network` > edit `vmbr0` > check `VLAN aware`
3. Apply configuration. The management address sits on `vmbr0`; if access is lost, restore the backup from the console.

The upstream switch port must still carry the tagged VLANs.

## After recovery

- Confirm each VM's `net0` bridge and tag, and its start order.
- VMs flagged `onboot` will start at the next host boot.
- Old volumes of VMs you restored elsewhere remain on the data volume group until removed. Remove them deliberately once the restored VM is confirmed good.

# Host setup: read-only API token for automation (MCP)

Create a dedicated, least-privilege identity for tools that read the host.

1. `Datacenter` > `Permissions` > `Users` > `Add`: user `mcp`, realm `Proxmox VE authentication server`, no password
2. `API Tokens` > `Add`: user `mcp@pve`, token ID `claude`, **Privilege Separation checked**, set an expiry
3. `Permissions` > `Add` > `API Token Permission`: path `/`, token `mcp@pve!claude`, role `PVEAuditor`
4. `Permissions` > `Add` > `User Permission`: path `/`, user `mcp@pve`, role `PVEAuditor`

With privilege separation the token's effective rights are the **intersection** of the token's and the user's permissions. Granting the role only to the token gives it no rights (it would only see the node). Grant it to both.

Never grant `Administrator`, `PVEAdmin`, `VM.Monitor` (guest-agent command execution), `VM.Console`, `Sys.Modify`, or `Permissions.Modify` to an automation token.

Store the token secret in a mode-600 file, not in config files or chat. For TLS, use the cluster root CA (`/etc/pve/pve-root-ca.pem`) and verify its SHA-256 fingerprint against `Node` > `System` > `Certificates`.
