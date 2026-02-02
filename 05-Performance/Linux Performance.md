Things affect performance:
- RAM, or memory because Linux uses virtual memory
- I/O channel, filesystem and disk
- Networking
- CPU, the scheduler

Kernel tunable in `/proc/sys` using `sysctl`.

Main start for looking for performance is to use `top`.

View the tunables:

```sh
sysctl -a
```

