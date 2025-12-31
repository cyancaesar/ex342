- `journalctl`
- `systemctl status`
- `rsyslog`

journalctl commands:

```sh
journalctl -ef
journalctl _SYSTEMD_UNIT=sshd.service # -u sshd
journalctl -p emerg..err
journalctl -xb
journalctl --since "<DATETIME FORMAT>" --until "<DATETIME FORMAT>"
journalctl -o verbose
```

Make journald persistent:

```sh
# If Storage=auto
mkdir -p /var/log/journal
chown root:systemd-journal /var/log/journal
chmod 2755 /var/log/journal
killall -USR1 systemd-journald
```