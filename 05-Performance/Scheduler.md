Two types of processes:
- normal processes (can be configured with `nice`)
- real-time processes

Changing the real-time processes:

```sh
chrt --help
```

Running a dummy command with round robin assigned:

```sh
chrt -r 50 dd if=/dev/zero of=/dev/null
```

CPU tunables are in `/proc/sys/kernel`.

Things to start with for performance troubleshooting:
1. Disks
2. Memory
3. Network
4. Schedulers

