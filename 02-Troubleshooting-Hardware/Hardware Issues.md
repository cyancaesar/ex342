Hardware process is between the *kernel* and *systemd-udevd*.

The kernel sends a signal to udev when plugging a hardware, udev process **rules**:
- Create devnode
- Run a program
- Tell the kernel to load a module
- Create a symlink

`/sysfs` is a pseudo-filesystem in Linux kernel that servers as a bridge between kernel-space and user-space

Tools to identify hardware:
- `lscpu` lists CPUs
- `dmidecode` dumps BIOS information
	- `dmidecoded -t memory`
- `lsscsi` lists SCSI devices
- `hdparam -I /dev/sda` shows disk properties
- `lspci`: list PCI devices
- `lsusb` list USB devices

Finding hardware issues:
- `dmesg`
- `journalctl`
- `mcelog` for more specific
	- `systemctl enable --now mcelog`
	- `journalctl -u mcelog.service`
	- Enable `/etc/cron.hourly/mcelog.cron`
- `rasdaemon` which hooks in to the kernel tracing subsystem
	- Kernel must be compiled with `edac_mc` support
	- `systemctl enable --now rasdaemon`
	- Find errors `ras-mc-ctl --errors`
	- Check status `ras-mc-ctl --status`

Testing memory:
- `mcelog` can set memory pages offline after exceeding an error threshold
- `memtest86+` works with GRUB to test memory
	- Not supported in EFI
	- `dnf install memtest86+`
	- `memtest-setup`
	- `grub2-mkconfig -o /boot/grub2/grub.cfg`

### Driver Loading

- The Linux kernel observes hardware events
- systemd-udevd probes hardware properties and informs the Linux kernel
- Based on discovered hardware properties, the Linux kernel load the appropriate drivers if they are available

Observe driver availability:
- Most hardware is connected to the PCI bus
- `lspci -k` for kernel driver information
- `lsmod` list all kernel modules

Dealing with driver issues:
- After an upgrade of a system with a nvidia driver, no graphical display was shown
	- Issue: Driver problem
- Boot the the system in multi-user mode, does it work?
	- Test hypothesis
- After reboot, the `lspci -k` command got stalled with the message `kernel:watchdog: BUG: soft lockup CPU stuck for 22s`. After that, a core dump followed on the *nouveau* driver.
- Gather information: Google suggestion to start the kernel with `acpi=off`
- Test hypothesis: restart gives 1 CPU only and is not acceptable. Solution was rejects
- Gather information: *nouveau* driver is used, a proprietary driver is available
- New hypothesis: we may need another driver
- The nvidia driver is not in the default repositories. To install it the rpmfusion repository was added, followed by `dnf install xorg-x11-drv-nvidia akmod-nvidia`
- New issue: that provided a package version mismatch. Installing package requires version xxx but version yyyy was found so issue `dnf install xorg-x11-drv-nvidia akmod-nvidia --allowerasing`

### Manage Kernel Module

- Kernel and udev loads module automagically.
- There are generic dependencies and specific dependencies
- `modules.dep` has a list of modules
- Modules are loaded by
	- udev
	- `modprobe` (by administrator)
	- `insmod` (not used anymore)
- Module options
- `modprobe.conf`
	- `/usr/lib/modeprobe.d`
	- `/etc/modeprobe.d`

```sh
lsmod
modprobe vfat
modprobe -r vfat
find / -name "modules.dep"
# remove modules.dep
depmod -a # write a modules.dep
modinfo cdrom
vim /etc/modprobe.d/cdrom.conf
# options cdrom debg=1 "typo"
```

The cdrom will load and kernel will handle this by ignoring it. To view the error:

```sh
dmesg
```

Kernel modules parameter:

```sh
find / -name "parameter"
```

### KVM Hardware Support

- Virtualization support must be offered through system firmware
- `vmx` or `svm` flag must be on `/proc/cpuinfo`
- If hardware support is available, `kvm_intel` or `kvm_amd` kernel modules can be loaded
- `virsh capabilities` for more details
	- `<guest>` defines a type of virtualization guest
	- `<arch_name>` check for specific platform support
	- `<domain type`> for supported virtualizations options for the architecture

##### Overcommitted Resources
- CPU overcommitting
- Memory overcommitting
	- VM memory can be swapped out
	- Kernel Samepage Merging (KSM) reduces duplicate memory pages to a single page
- Disk
	- Sparse images can be larger than total of available disk space

Troubleshooting VM XML files:
- VM spec is saved in XML files in `/etc/libvirt/qemu`
- `xmllint --noout <file>` to validate the syntax
- `virt-xml-validate <file>` to verify the XML file matches the correct schema

libvirt:
- libvirt defines software bridges for networking
- Network configuration is stored in `/etc/libvirt/qemu/networks`
- Create symlinks in `/etc/libvirt/qemu/networks/autostart/` to auto start specific network


Exposing the virtual network
```sh
ip addr
```

```
3: virbr0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default qlen 1000
    link/ether 52:54:00:00:d5:53 brd ff:ff:ff:ff:ff:ff
    inet 192.168.122.1/24 brd 192.168.122.255 scope global virbr0
       valid_lft forever preferred_lft forever
4: virbr0-nic: <BROADCAST,MULTICAST> mtu 1500 qdisc fq_codel master virbr0 state DOWN group default qlen 1000
    link/ether 52:54:00:00:d5:53 brd ff:ff:ff:ff:ff:ff
```


```sh
cd /etc/libvirt/qemu/networks
systemctl status libvirtd
```

