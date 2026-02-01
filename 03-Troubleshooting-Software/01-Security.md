Linux important items:
- Users
- Processes
- Network ports
- Files

In the middle of these items there are SELinux or any MAC.

```
(pam)
Users --------------- Processes (firewall)
|                             |
|                             |
|          SELinux            |
|                             |
|                             |
Files ------------------- Ports (firewall)
(permission/attributes)
```

Capabilities exists also which is acts like permissions like chown.

### Backdoors

- Linux has no viruses, Linux has root kits.
- Root kits and other backdoors can be installed through unreliable RPM packages.
- `rpm -qp --scripts package.rpm` after downloading the RPM and before installing it.

```sh
yum install -y epel-release;
# Download using yumdownloader
yumdownloader nginx;
rpm -qp --scripts nginx-1.20.1-10.el7.x86_64.rpm;
```

### Permissions

Permissions recap:

|             | File                | Dir                               |
| ----------- | ------------------- | --------------------------------- |
| read (4)    | open                | ls                                |
| write (2)   | modify              | create/delete                     |
| execute (1) | run                 | cd                                |
| suid (4)    | run as owner!       |                                   |
| sgid (2)    | run as group owner! | inherit the directory group owner |
| sticky (1)  |                     | only delete if you are the owner  |
To take care of permission you need ownership management with `chown` or group owners with `chgrp`.

And permissions with `chmod`:
- `chmod +x script01`
- `chmod 1750 file01`

And access control list ACL:
- `getfacl`
- `setfacl`

