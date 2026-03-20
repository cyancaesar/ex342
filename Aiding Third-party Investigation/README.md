This little section covers these topics:

- Create kernel crashdumps
- Compile and execute SystemTap modules

# Create Kernel Crashdump

Enable kdump:

```sh
systemctl enable --now kdump.service
```

- Config file is located at `/etc/kdump.conf`.
- Default dump directory `/var/crash`

# SystemTap Modules

SystemTap setup:

Enable BaseOS debug repo:

```ini
# /etc/yum.repos.d/redhat-rhui.repo

[rhel-8-baseos-rhui-debug-rpms]
enabled=1
```

Install SystemTap:

```sh
dnf install -y systemtap kernel-debuginfo
```

Default SystemTap modules:

```sh
/usr/share/systemtap/tapset
```

User-created modules:

```sh
# if systemtap directory doesn't exist, then create it
/lib/modules/$(uname -r)/systemtap
```

`stap` (SystemTap command for working with modules):
- `-p`: stop at defined pass
- `-m`: define module name

`staprun` (run modules loaded to kernel).

Create a SystemTap modules:

```sh
stap -p 4 -v -m ping ping.stp
```

This will create a SystemTap module `ping.ko` after the pass 4 and name the module with the name "ping".

Move the module to `/lib/modules/$(uname -r)/systemtap`

Run the module with `staprun ping`

To enable other users to run the SystemTap module, add the wanted user to `stapuser` group `usermod -aG stapuser <user>.

