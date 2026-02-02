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

## kdump 

kdump triggers when the kernel encounters an unrecoverable software or hardware error. Some `sysctl` parameters can be set to trigger kdump:
- `vm.panic_on_oom=1`
- `kernel.hung_task_timeout_secs=120`
- `kernel.softlockup_panic=1`
- `kernel.panic_on_io_nmi=1`

Test these using Magic SysRq and you can enable it `kernel.sysrq=1`.
- `echo h > /proc/sysrq-trigger` to dump help to dmesg
- `echo c > /proc/sysrq-trigger` to hand a system

```sh
echo 1 > /proc/sys/vm/panic_on_oom
echo "kernel.sysrq = 1" >> /etc/sysctl.d/99-sysctl.conf
sysctl --system
echo h > /proc/sysrq-trigger
dmesg | tail -1
```

To analyze kernel crash dumps:
- Install kernel-debuginfo packages that match the kernel that was dumped
	- Find the version `strings vmcore | head`
- Install the crash package
- Use `crash` with two arguments: the name of the debug kernel file, and the name of the crash file
	- `crash /usr/lib/debug/lib/modules/$(uname -r)/vmlinux/var/crash/<ID>/vmcore`
- From within the crash environment, use different commands
	- `files <PID>` will show files that were open for specific processes
	- `ps` shows a list of all processes that were running
	- `fuser <PATHNAME>` shows which processes were open on a specific path

```
Verify the /etc/default/grub has `crashkernel=auto`, configured with system-config-kdump.

Make the grub config `grub2-mkconfig -o /boot/grub2/grub.cfg`

Ensure the kdump configs `/etc/kdump.conf` 

Ensure the service is started `systemctl status kdump`

echo c > /proc/sysrq-trigger
```