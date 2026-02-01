Logging services:
- syslog
- rsyslog
- systemd-journald *(not persisted by default)*

Rsyslog can be configured with a remote logging.

- Facility
- Priority
- Destinations `/var/log`


## rsyslog

Uncomment from `/etc/rsyslog.conf` to enable rsyslog:

```
# Provides TCP syslog reception
# for parameters see http://www.rsyslog.com/doc/imtcp.html
module(load="imtcp") # needs to be done just once
input(type="imtcp" port="514")
```

Restart systemd:
```sh
systemctl restart rsyslog
```

Add a firewall rule:

```sh
firewall-cmd --permanent --add-port=514/tcp
firewall-cmd --reload
```

Add a forwarding rule on the target host:

```sh
vim /etc/rsyslog.conf

# add this at the end
*.* @@172.16.1.101:514

# test with logger
logger hello, i brought you trouble!
```