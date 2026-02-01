## Crash Dumps

- A dump of the kernel memory image that occurs at a kernel crash
- Crash dumps contain information for developers, no much for administrators
- **kdump** software works with **kexec** to boot a secondary Linux kernel without rebooting
- **kdump** is a Red Hat solution, other solution exists such as the Linux kernel Crash Dump, which works from one kernel and triggers on crashing
- The secondary kernel boots from a reserved memory area of the primary kernel so that a memory dump can be made
- Because it uses a secondary kernel, **kdump** is very reliable

Configuring **kdump**:
- Easy config from `system-config-kdump`
- kdump requires a minimum of 160MB of reserved memory, plus an additional 2 bits for every 4KB of physical RAM installed
	- 64MB for every 1GB of RAM
	- `crashkernel=auto` as a GRUB kernel boot argument to reserve this memory automatically
- Ensure the **kdump** service is started and enabled
- dumps are written to `/var/crash` by default
	- Remote locations can be specified through `kdump.conf`
- `/etc/kdump.conf` to modify its parameters

Preparing a remote core dump location:
1. Create a directory on the target server for dumps
2. Edit `kdump.conf` with this content
	1. `ssh root@trouble2.lab`
	2. `sshkey /root/.ssh/kdump_id_rsa`
	3. `core_collector scp`
	4. `path /var/kdump`
	5. `core_collector makedumpfile -F -l --message-level 1 -d 31`
3. `kdumpctl propagate`

`makedumpfile` to make a dump

