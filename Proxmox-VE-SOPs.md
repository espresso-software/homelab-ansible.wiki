# Disaster Recovery
## Add backups directory
1. Navigate to `Datacenter`
2. `Add` a `Directory`
3. Mount the directory to `/var/lib/vz/backups`, set the `Content` to `Backup`
4. Determine the partition of the old backup mounts
```bash
fdisk -l
```
5. Update `/etc/fstab`
```bash
echo "/dev/sdb1 /var/lib/vz/backups ext4 defaults 0 1" >> /etc/fstab
```
6. 
```bash
systemctl daemon-reload
```
7. 
```bash
mount -a
```
8. Verify with 
```bash
df -h
```
9. Restore VM backups from Proxmox UI