![[linux-storage.png]]

### VFS Cache

- *inode cache* caches inode entries
- *dentry cache* caches directory entries
- *buffer cache* since kernel 2.4 only used for file metadata and raw block I/O
- *page cache* cache pages of data from files that are read or written
- Used `/proc/slabinfo` or `slabtop` for information about caches
- `/proc/meminfo` has more generic information about memory usage

### Filesystems

- A logical structure that determine how file data and metadata is organized and stored
- POSIX defines common features
- Filesystems can be backed by different storage solutions
	- block storage: *XFS*, *Ext4*
	- network storage: NFS and CIFS
	- nothing (pseudo filesystems like procfs and sysfs)
	- memory: tmpfs

### Device Mapper

- An abstraction layer between LUKS, LVM and some other device types and physical storage devices
- Device mapper devices are created dynamically when these volumes are added
- You can manually address specific physical locations and create a device mapper device
- `dmsetup`

### Block Layer

- It receives read/write requests from the file system
- It organizes these requests in a queue and passes them to the device mapper
- It maximizes performance with I/O schedulers

### SCSI Mid/Low Layer

- SCSI mid layer is the connection between high-level SCSI drivers represented by core device files `/dev/sda` and the low level drivers that operate on the individual host bus
- The mid layer is implemented by the *sd*, *sr*, *st* and *sg* drivers
- The low-level drivers can be SCSI drivers for specific devices (like the qla Qlogic drivers), or SATA (libata) or USB (ahci)

```sh
dmsetup ls
dmsetup table /dev/mapper/vgdata-lvdata
dmsetup info /dev/mapper/vgdata-lvdata
```


## Partition Storage and Recovery

These are a partitioning scheme:

- MBR partitions are stored in byte **446** to **510** of the MBR
- GPT partitions are stored in the on-disk metadata area beyond the MBR
	- A backup of the GPT partition table is stored at the end of the device
	- If the GPT gets damaged, it is easily recovered

#### Lost Partition Lab

This lab will corrupt the partition table of the MBR:

| Offset          | Content         |
| --------------- | --------------- |
| First 446 bytes | bootloader code |
| Next 64 bytes   | Partition table |
| Last 2 bytes    | boot signature  |
```sh
dd if=/dev/zero of=/dev/sda bs=1 count=64 seek=446
sync
```

![[wipe-partition-table.png]]

Boot into the firmware and boot from the CDROM, the rescue image, and continue to enter the rescue shell.

- Analyze the partitions: `cat /proc/partitions`
	- There're no sda1, sda2, sda3
- Create the first partition with the full size:
	- `fdisk /dev/sda`
	- `n`
	- And enter then `w` to flush the changes

## Filesystem Corruption

Dealing with filesystem corruption:
- Check logging for hardware errors
- If corruption is because of bad hardware, start cloning the filesystem to a new device
- Before a repair, check the filesystem
- Never repair on a mounted filesystem

#### Repairing Ext3/4

- After a power loss, `e2fsck` runs automatically
- Manual check `e2fsck -n /dev/sdb1` after unmounting
- On Ext, corrupt superblock may occur
	- `dumpe2fs` to find the location of the superblock
	- Restore backup superblock with `e2fsck -n /dev/sdb1 -b 32768`
- `e2fsck` without options starts a repair

#### Repairing XFS

- No automatic XFS check after power outage
- `xfs_repair` is used for check and repair
	- `xfs_repair -n` for check only
	- It will fail if the journal log is unclean, a fix is by unmounting and mounting the filesystem
	- If it doesn't work, `xfs_repair -L` to clear the journal log

### LVM

- While booting, Linux scans for LVM devices
- A filter can be specified in */etc/lvm/lvm.conf* to exclude devices from being scanned
- Ensure *lvm.conf* archive option is set to 1
	- Make a metadata copy of the current VG before making changes to the actual configuration
	- Archive files in */etc/lvm/archive*
	- `vgcfgrestore -l <vg>` to list

```sh
gdisk /dev/sdb
# create an LVM partition
vgcreate vgdata /dev/sdb1
lvcreate -n lvdata -L 400M vgdata
mkfs.ext4 /dev/vgdata/lvdata
# mount the lvm partition on /data in /etc/fstab
vim /etc/lvm/lvm.conf
# add this entry
# filter = [ "r|/dev/sdb|" ]
```

On reboot, the PV won't scan the second device.

```sh
vgcfgrestore -l vgdata
```

#### LVM Lab

```
A resize operation on an Ext4 file system didn't work out well. Analyze and fix it!!
```

## LUKS

1. fdisk
2. `cryptsetup luksFormat <DEVICE>`
	1. Adds a layer on top of the partition
3. `cryptsetup luksOpen <DEVICE> <DM_NAME>`
	1. Gets the environment of the device mapper
4. `mkfs /dev/mapper/secret`
	1. Create a filesystem on the device mapper device
5. `mount /dev/mapper/secret`
6. `cryptsetup luksClose`
	1. It removes the device mapper and see the partition with the encryption layer

When creating a LUKS partition and format it with a filesystem, put an entry into `/etc/fstab` and `/etc/crypttab`

```sh
# /etc/crypttab
secret  /dev/sdb1       none
# none or keyfile
```

Preventing password loss:

- LUKS can use up to 8 key slots to store passwords
- `cryptsetup luksDump /dev/device` to check currently used key slots
- `cryptsetup luksAddKey /dev/device` to add more passwords
- If a password got compromised, `cryptsetup luksRemoveKey /dev/device` to clear it
- If you don't know a password in a specific slot, but you do still know one of the passwords, `cryptsetup luksKillKey /dev/device n` to remove it from a specific slot

Using keyfiles:

- Keyfiles are a security risk, hide them very well
	- Prepare a key file: `dd if=/dev/random bs=32 count=1 of=/root/lukskey`
	- `cryptsetup luksAddkey /dev/device /root/lukskey` and enter the existing passphrase
	- On crypttab: `secret /dev/device /root/lukskey`

#### Troubleshooting LUKS

Firstly, identify where the problem occurs:
- Decryption
- Mounting

If its a decryption problem:
- Error is related to crypttab
- `cryptset luksDump /dev/sdb1` to find if there are additional key slots where backup passphrases may have been stored
- Everything else, just restore the backup

For mounting issues:
- Error is related to fstab
- Check the device name, mount the LUKS device and not the underlaying device

Managing LUKS headers:
- LUKS headers are essential for decrypting the device
- Make a regular backup
	- `cryptsetup luksHeaderBackup /dev/sdb1 --header-backup-file /path/to/backup`
- Verify LUKS header backups
	- `cryptsetup luksOpen /dev/sdb1 secret --header /path/to/backup` and enter the password
- Restore LUKS header backup
	- `cryptsetup luksHeaderRestore /dev/sdb1 --header-backup-file /path/to/backup`

## Virtual Machine Storage

- Virtual Machines have a file or raw device as storage backend for their disks
- `qcow2` is the default disk format for disk image files in KVM
- To access data in image files of VMS, `libguestfs`
- To access data on raw devices `kpartx -a /dev/<name>` to create device nodes for the partitions within the device, then you can mount them

```sh
dnf install libguestfs-tools
guestmount -a /var/lib/libvirt/images/image.qcow2 -m /dev/anything /mnt
# it will show the devices on that images
guestmount -a /var/lib/libvirt/images/image.qcow2 -m /dev/centos/root /mnt
# to unmount
guestunmount /mnt
```

## iSCSI

There is a target machine, on it you will create a storage that is a LUN (Logical Unit) that points to a disk.

There is an initiator, client software, the initiator does a discovery, you need to take care of the firewall and ACL inside the target. The ACL is based on *iqn* (internet qualified name) or *wwn* (world wide name) which needs to match in the initiator.

During the discovery, `/var/lib/iscsi` directory holds the information. When success, you login to connect to the device.

Setting up iSCSI target on trouble01:

```sh
yum install -y targetcli
targetcli
> ls
> cd backstores/block
/backstores/block> create dev=/dev/sdb3 name=lun0
/backstores/block> cd /iscsi
/iscsi> ls
/iscsi> create wwn=iqn.2026-01.internal.trouble01:target
/iscsi> cd iqn.2026-01.internal.trouble01:target/tpg1/luns
/iscsi/iqn.20...get/tpg1/luns> create /backstores/block/lun0
/iscsi/iqn.20...get/tpg1/luns> cd ../acls
/iscsi/iqn.20...get/tpg1/acls> create wwn=iqn.2026-01.internal.trouble02:c28acf63a60
/iscsi/iqn.20...get/tpg1/acls> exit
```

The `wwn` in creating the ACL must match the wwn of the initiator: `cat /etc/iscsi/initiatorname.iscsi`.

```sh
firewall-cmd --add-service=iscsi-target
firewall-cmd --add-service=iscsi-target --permanent
```

On the client (initiator):

```sh
# man the iscsciadm
iscsiadm --mode discoverydb --type sendtargets --portal 192.168.177.132 --discover
# 192.168.177.132:3260,1 iqn.2026-01.internal.trouble01:target
ls /var/lib/iscsi/nodes/iqn.2026-01.internal.trouble01\:target/192.168.177.132\,3260\,1/
```

After the discovery of the target, you need to login:

```sh
# man the iscsciadm
iscsiadm --mode node --targetname iqn.2026-01.internal.trouble01:target --portal 192.168.177.132:3260 --login
lsscsi
```

```
[1:0:0:0]    cd/dvd  NECVMWar VMware IDE CDR10 1.00  /dev/sr0
[2:0:0:0]    disk    VMware,  VMware Virtual S 1.0   /dev/sda
[3:0:0:0]    disk    LIO-ORG  lun0             4.0   /dev/sdb
```

Now the disk `/dev/sdb` is available.


### iSCSI Misconfiguration

- Authentication settings
	- Client authentication settings are defined in `/etc/iscsi/iscsiid.conf`
	- Restart the iscsi service after any changes
	- No authentication by default, use CHAP if required
- IQN name related to ACLs
	- Client IQN is set in `/etc/iscsi/initiatorname.iscsi`
- Target service not enabled and started after configuration

Reboot the target machine, and you will see that iSCSI target config is gone.

```sh
cat /etc/target/saveconfig.json
```

View the last backup:

```sh
less /etc/target/backup/saveconfig-20260123-20:07:34-json.gz
```

Enable the target service:

```sh
systemctl enable --now target.service
```

Restore config:

```sh
> restoreconfig 
```