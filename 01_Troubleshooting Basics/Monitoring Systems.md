Open source systems:
- Nagios
- Zabbix
- Performance Co Pilot
- Cockpit
- Landscape

Cockpit service:

```sh
dnf install cockpit cockpit-storaged
systemctl enable --now cockpit.socket
```

## Performance Co Pilot

```sh
dnf install pcp pcp-system-tools -y
systemctl enable --now pmcd
```

Basic commands:

```sh
pmstat
pmatop
ls /var/log/pcp/pmlogger # enable pmlogger service
pminfo
```

Reading metrics:

```sh
pmval -s 5 proc.nprocs # the metric name is taken from pminfo
pmval -T 1minute kernel.percpu.cpu.idle
pmval -a /var/log/pcp/pmlogger/trouble01.troubles/<date_file>.0 kernel.all.load -S '@Tue Mar 10 20:00:00 2025' -T '@Tue Mar 12 20:00:00 2025'
```

Installing PCP docs:

```sh
dnf install pcp-doc -y
mandb
```

Gather kernel load:

```sh
pmval -T 5minute kernel.all.load
```