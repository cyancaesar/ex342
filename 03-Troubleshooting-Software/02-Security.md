## SELinux

Change the sshd port `/etc/ssh/sshd_config` then restart the sshd.

```sh
grep AVC /var/log/audit/audit.log
man semanage-port
semanage port -a -t ssh_port_t -p tcp 2022
firewall-cmd --add-port=2022/tcp
firewall-cmd --add-port=2022/tcp --permanent
```

Common SELinux problems:
- Non-standard locations are used by services
	- `semanage fcontext` to apply the appropriate context label
	- `restorecon` to apply the new context to the filesystem
- Switching from disabled to enforcing mode
	- In disabled mode, contexts are not set
	- When switching to enforcing, `/.autorelabel` is created
- Wrong booleans
- Non-standard network ports

SELinux logging:
- SELinux messages are written to the auditlog
- `ausearch -m avc -ts recent` shows messages logged in the last 10 minutes

**sealert**:
- It uses `sedispatch` plugin for auditd
	- When auditd receives an AVC messages, it is passed to `sedispatch`, which uses dbus to forward the message to `setroubleshootd`.

SELinux rules:
- `seinfo` and `sesearch` helps in troubleshooting SELinux
	- `seinfo -thttpd_sys_content_t` shows aliases for a context type
	- `seinfo --portcon=80 --tcp` shows which rules are associated to a specific port
	- `sesearch --allow -b httpd_can_connect_ldap` shows all rules associated to a boolean