The boot procedure in order:
1. Power On Self Test (POST)
	1. Computer discovers itself and read the firmware setting, whether BIOS or UEFI.
2. Boot device (disk)
	1. Master Boot Record (MBR): sector of 512 bytes in the beginning of a disk, default to BIOS
	2. UEFI boot sector: bigger than 512 bytes
3. GRUB: Grand Unified Bootloader version 2
4. GRUB loads the kernel + initramfs
	1. Initial RAM filesystem is needed by the kernel to load all the hardware drivers
5. Kernel calls the init process, which is a symbolic link to systemd
6. Everything is loaded

### Troubleshooting Modes

Boot procedure with troubleshooting mode:

1. Boot device
	1. rescue disk
2. Bootloader (grub2)
	1. grub prompt
3. Kernel + initrd
	1. `rd.break` (root filesystem is mounted as read-only on /sysroot)
	2. `init=/bin/bash`
4. init: systemd
	1. `systemd.unit=emergency.target`
	2. `systemd.unit=rescue.target`
5. All services is loading

You should start from top to bottom when facing issue, to reduce finding the problem that causes the trouble:
1. Enter rescue target
2. Enter emergency target
3. Make init a symbolic link to `/bin/bash`
4. Ram disk break to mount the root as read-only on sysroot
5. Modify the grub prompts
6. Enter the rescue disk when the bootloader shows a blinking cursor, through the BIOS boot menu

#### Rescue Disk

You enter the BIOS boot menu by pressing Escape, F9, F12, F2, whatever key that gets you inside.

Choose then the boot from the boot menu the rescue image, by default it will be the same as you want to install any Linux image, so you will face a boot that says "Install". You don't want to install, you just want to enter the rescue mode using that image.

If you are installing, then you will wipe out the original system that makes the trouble.

Then when booting up the rescue system you could do `chroot /mnt/sysimage` which is the root filesystem is.

#### GRUB2 Prompt

Enter the GRUB prompt and add the line `rd.break`. The root filesystem of the image is on `/sysroot`, and to make it read-write `mount -o remount,rw /sysroot`.

To change root: `chroot /sysroot`.

Also mount proc directory: `mount -t proc proc /proc`.

`init=/bin/bash` mounts the root filesystem but on a read-only state. `mount -o remount,rw /` make it writable.

`exec /sbin/init` replaces the bash with the init, which is systemd.

#### systemd Modes

Two targets that matters:
- rescue target
- emergency target

Enter the rescue target:

```sh
linux ($root)/vmlinuz-4.18.0-305.el8.x86_64 root=UUID=X-X ro crashkernel=auto resume=UUID=X quite systemd.unit=rescue.target
```

Enter the emergency target:

```sh
linux ($root)/vmlinuz-4.18.0-305.el8.x86_64 root=UUID=X-X ro crashkernel=auto resume=UUID=X quite systemd.unit=emergency.target
```

Difference between the two is that rescue address the devices, device access and the emergence not trying to address the other devices, only the root device.

### GRUB (BIOS)

- BIOS loads MBR. GRUB2 stage 1 can be loaded in the MBR or in the boot sector of a bootable partition
- Stage 1.5 and stage 2 are stored between the MBR and start of the first partition, on sector 2048 mostly.

`/boot/grub2/grub.cfg` is the GRUB configuration file.

Specifies the root filesystem, which is the first partition of an MBR, which is the `/boot`.
```sh
set root='hd0,msdos1'
```

It runs the kernel and passes it an arguments:
```sh
linux16 /vmlinuz-<kernel_version> root=/dev/mapper/rhel-root ro .....
```

`/etc/grub.d/` is where you can add grub modules, like password protected grub menu.

`/etc/default/grub` is the default config file.

`/boot/grub2/grubenv`

#### GRUB Troubleshooting (BIOS)

Corrupt the GRUB: `/dev/sda` with:

```sh
dd if=/dev/zero of=/dev/sda bs=470 count=1
```

Reboot the system, the system will not boot. So, enter the rescue mode.

Mount the root and chroot into it and install grub: `grub2-install /dev/sda`.

For manually booting from the GRUB2 prompts:
1. Load required modules
	1. `insmod xfs; insmod lvm; insmod ext4;`
2. Check current disk layout
	1. `ls`
3. Prompt for contents of `/boot` directory
	1. `ls (hd0,gpt1)/`
4. Look for the kernel, initramfs as well as root partition
	1. `set root=(lvm/fedora-root)`
5. Declare the kernel
	1. `linux (hd0,gpt1)/vmlinuz-[Tab] root=/dev/fedora/root`'
6. Load the initrd
	1. `initrd (hd0,gpt1)/initramfs[Tab]`
7. Boot
	1. `boot`
8. Make the new config persistent
	1. `grub2-mkconfig -o /boot/grub2/grub.cfg`

### GRUB (UEFI)

Unified Extensible Firmware Interface (UEFI) boot procedure.

1. UEFI Firmware
	1. Secure boot
2. OS loader on the firmware (not on the hard drive)
	1. shim.efi
3. EFI system partition (on hard disk)
	1. 512MB FAT `/boot/efi`
		1. Kernel
		2. boot loaders (second stage)
		3. grubx64.efi

#### UEFI Concepts

- UEFI replaces BIOS
	- Allows booting from disks larger than 2TB
	- Used with GUID Partition Table (GPT)
- Booting from UEFI is different as OS register themselves with the UEFI firmware
- EFI System Partition (ESP) is required to boot GRUB2 from UEFI
- System ID of this partition is set to
	- `GPT UUID C12A7328-F81F-11D2-BA4B-00A0C93EC93B
	- `MBR type EF`
- This partition has a FAT file system and contains all bootable kernels and the bootloader
- Mounted on `/boot/efi`
- GRUB file names and locations are different on UEFI systems

UEFI Grub2-install and Secure Boot:
- Secure boot on UEFI systems are enabled
- Secure boot denies writes to the UEFI firmware
	- Writes are allowed if UEFI-approved keys are used
- On Red Hat, `grub2-install` will write a bootable target to the UEFI firmware with the name *grubx64.efi* and this will cause system boot to fail, as the UEFI firmware should contain the *shim.efi* file.
- Reinstall GRUB2 on UEFI systems, `dnf reinstall grub2-efi shim` from a **rescue system**.
- Use `grub2-mkconfig -o /boot/efi/EFI/redhat/grub.cfg` to restore the GRUB configuration file.

**shim.efi**:

- The default UEFI boot target on RHEL7
- From shim.efi, the grubx64.efi bootloader is loaded
- shim.efi is signed with a key that is trusted by most UEFI firmware
- The `efibootmgr` tool allows users to manage the available UEFI boot targets
- If you're on Red Hat and want to you want to boot, `efibootmgr`

**efibootmgr**:

- **efibootmgr** makes managing UEFI boot targets possible
- List current targets using **efibootmgr**
- Active boot entries are marked with `*`
- `efibootmgr -v` for listing details
- Force the system to boot into another entry the next time it is started using the `-n` option
	- `efibootmgr -n 2c`

### Systemd Units

- The Unit is the thing that is started by systemd
- Default target determines what will be started
	- The target has *wants* for specific units
	- Units can use *require* to indicate that other units are required

**Dependency Types:**

- `Requires=` by starting this unit, the required units are started as well. On failure, the unit will not load
	- `Requires=` on unit file
	- Or create `/etc/systemd/system/unit.requires`, containing symbolic links to the required modules
- `RequiresOverridable=` allows the required unit to file, but only if started by an administrator
- `Requisite=` the mentioned unit must already be loaded on the system, otherwise it fails
- `Wants=` the unit should be loaded, but failure is tolerated
- `Conflict=` starting this unit will stop conflicting units
- `Before=` this unit will be loaded before the unit specified with `Before=`
- `After=` this unit will be loaded after the all units specified with `After=`

**Dependency Issues:**

- If loading a unit hangs, you may have to wait a very long time
- `systemctl enable debug-shell.service` to enable virtual console on `/dev/tty9` with the logged-in root user
- From the debug shell, you can analyze failing services
	- `systemctl list-jobs` shows all current jobs and gives an option to stop or kill these jobs
- systemd has a strong mechanism to auto fix dependencies, thus preventing vital hangs

> [!DANGER] Debug Shell
> debug-shell service unit is dangerous if left opened, as a root shell will still be open on TTY9.

systemd unit default configuration is on: `/usr/lib/systemd/system`. systemd targets path is on `/etc/systemd/system`.

##### Reset root password

1. GRUB whether `rd.break` or `init=/bin/bash`
2. Remount temp root
	1. `mount -o remount,rw /sysroot` for `rd.break`
	2. `mount -o remount,rw /` for `init=/bin/bash`
3. Use `chroot /sysroot` for `rd.break`
4. `passwd`
5. SELinux auto relabel `touch /.autorelabel` which starts auto relabel on the next reboot to fix the `/etc/shadow` file context. Use `ls -Z /etc/shadow` to verify the context which is `?` because SELinux is not present and disabled.
6. `exit` and `reboot`

You can load SELinux in a minimum environment with:
- `load_policy -i`
- `getenforce` you will see its enforcing
- `ls -Z /etc/shadow` shows its unlabeled
- `restorecon`

![[root-password-reset.png]]

