File Systems troubleshooting covers:

- Recovering a corrupted file system (Ext4, XFS)
- Recovering a misconfigured or broken LVM
- Recover data from an encrypted file system
- Identify and fix iSCSI issue

# Corrupted File System (Ext4, XFS)

Prepare a corruption for both XFS and Ext4 partitions:

```sh
# XFS partition
dd if=/dev/urandom of=/dev/sdb1 bs=4096 count=10 seek=10000
mkswap /dev/sdb1

# Ext4 parition
dd if=/dev/urandom of=/dev/sdc1 bs=4096 count=10 seek=10000
mkswap /dev/sdc1
```

For fixing a corrupted XFS file system, the command `xfs_repair` is used to fix XFS-based file systems.

Flags supplemented with `xfs_repair`:
- `-n` run check without actual repair (dry-run)
- `-L` remove the journal log, if the journal log is corrupted

```sh
# Run dry run
xfs_repair -n /dev/sdb1
```

For fixing a corrupted Ext-based file system, the command `e2fsck` is used to fix Ext-based file systems.

Flags supplemented with `e2fsck`:
- `-n` read-only, non-interactive
- `-p` automatically repair

In addition to repairing Ext-based file system, we can output information about the defined file systems with `dumpe2fs`

Fixing an Ext-based file system:

```sh
e2fsck /dev/sdc1
```

Dumping information about super blocks:

```sh
dumpe2fs /dev/sdc1 | grep superblock
```

Fixing using a superblock:

```sh
# 229376 was taken from the previous comman above
e2fsck -b 229376 /dev/sdc1
```

# LVM

View if the LVM archiving is enabled via LVM config:

```sh
grep "archive" /etc/lvm/lvm.conf
```

The location of the archive is at `/etc/lvm/archive`.

You can view the archive files by volume group:

```sh
vgcfgrestore -l <volume_group>
```

Create a logical volume with the size of 1G:

```sh
pvcreate /dev/sdb1
vgcreate vgstorage /dev/sdb1
lvcreate -n lvstore -L 1G vgstorage
mkfs.ext4 /dev/vgstorage/lvstore
vi /etc/fstab # put an fstab entry using logical volume uuid
mount /storage
touch file /storage
```

Perform logical volume size reduction:

```sh
umount /storage
lvresize -L 100M /dev/vgstorage/lvstore

# eventually would fail, and the reason is obvious, we didn't resize the filesystem
mount /storage
```

Restore back to the previous archive:

```sh
vgcfgrestore -l vgstorage
vgcfgrestore -f /etc/lvm/archive/vgstorage_00004.vg vgstorage
```

Deactivate and reactivate the logical volume:

```sh
lvchange -an /dev/vgstorage/lvstore
lvchange -ay /dev/vgstorage/lvstore
```

```sh
mount /storage #👍
```

# Linux Unified Key Setup (LUKS)

Creating a LUKS partition:

```sh
cryptsetup luksFormat /dev/luksstorage/luksstore
# Enter a key
```

Open the LUKS partition:

```sh
cryptsetup luksOpen /dev/luksstorage/luksstore luksSecret
# /dev/mapper/luksSecret
```

Format and mount:

```sh
mkfs.xfs /deb/mapper/luksSecret
mount -t xfs /dev/mapper/luksSecret /secret
touch /secret/data
# add to fstab
```

Add an entry to crypttab:

```sh
vi /etc/crypttab
# luksSecret /dev/luksstorage/luksstore /root/secret.key
```

Add the key:

```sh
cryptsetup luksAddKey /dev/luksstorage/luksstore /root/secret.key
# View the key headers
cryptsetup luksDump /dev/luksstorage/luksstore
```

Take a backup for the LUKS header before breaking things:

```sh
cryptsetup luksHeaderBackup /dev/luksstorage/luksstore --header-backup-file /root/luks-backup
```

Restoring from a LUKS header backup is fairly easy:

```sh
cryptsetup luksHeaderRestore /dev/luksstorage/luksstore --header-backup-file /root/luks-backup
```

To corrupt your LUKS, remove all the keys and then restore the LUKS header backup.

After closing the LUKS partition, deactivate and reactivate the lvm `lvchange`

# iSCSI

For iSCSI troubleshooting, refer to this document [[iSCSI]]